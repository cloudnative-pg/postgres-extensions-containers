ARG BASE=ghcr.io/cloudnative-pg/postgresql:18-minimal-trixie
FROM $BASE AS builder

ARG PG_MAJOR
ARG EXT_VERSION
ARG POSTGIS_MAJOR

USER 0

RUN set -eux && \
	# Initial system libraries
	ldconfig -p | awk '{print $NF}' | grep '^/' | sort | uniq > /tmp/base-image-libs.out && \
	# Install PostGIS
	apt-get update && \
	apt-get install -y --no-install-recommends \
		"postgresql-${PG_MAJOR}-postgis-${POSTGIS_MAJOR}=${EXT_VERSION}" \
		"postgresql-${PG_MAJOR}-postgis-${POSTGIS_MAJOR}-scripts=${EXT_VERSION}"

# Strip the "$libdir/" prefix from LOAD and CREATE FUNCTION ... AS statements
# in the extension and contrib scripts: with imageVolume-mounted extensions
# there is no $libdir to expand, and PostgreSQL 18+ fails to resolve it during
# CREATE/ALTER EXTENSION otherwise.
# dynamic_library_path already resolves the bare module name.
# Only strip right after an opening quote, so the pattern can't accidentally
# touch unrelated text.
RUN sed -i "s/'\$libdir\//'/g" \
	/usr/share/postgresql/${PG_MAJOR}/extension/postgis*.sql \
	/usr/share/postgresql/${PG_MAJOR}/contrib/postgis*/*.sql

# Shared helpers (scripts/ in the repository root, provided by docker-bake.hcl):
# `ship` copies files into /payload with the final image layout and records
# where each one came from; `make-dpkg-metadata` uses that record to write the
# package metadata and licenses read by SBOM and vulnerability scanners.
COPY --from=scripts --chmod=0755 ship make-dpkg-metadata /usr/local/bin/

# Assemble the final image content in /payload
RUN set -eux && \
	# Libraries
	ship /usr/lib/postgresql/${PG_MAJOR}/lib/postgis*            lib/ && \
	ship /usr/lib/postgresql/${PG_MAJOR}/lib/bitcode/            lib/bitcode/ && \
	# Share
	ship /usr/share/postgresql/${PG_MAJOR}/extension/postgis*    share/extension/ && \
	ship /usr/share/postgresql/${PG_MAJOR}/contrib/postgis*      share/contrib/ && \
	ship /usr/share/gdal/                                        share/gdal/ && \
	ship /usr/share/proj/                                        share/proj/ && \
	# System libs: the PostGIS dependencies that aren't part of the base image
	ldd /usr/lib/postgresql/${PG_MAJOR}/lib/postgis*.so \
		| awk '{print $3}' | grep '^/' | sort | uniq > /tmp/all-deps.out && \
	comm -13 /tmp/base-image-libs.out /tmp/all-deps.out > /tmp/libraries.out && \
	while read -r lib; do \
		resolved=$(readlink -f "$lib"); \
		dir=$(dirname "$lib"); \
		base=$(basename "$lib"); \
		# Copy the real file
		ship "$resolved" system/; \
		# Reconstruct all its symlinks
		for file in "$dir"/"${base%.so*}.so"*; do \
			[ -e "$file" ] || continue; \
			# If it's a symlink and it resolves to the same real file, we reconstruct it
			if [ -L "$file" ] && [ "$(readlink -f "$file")" = "$resolved" ]; then \
				ln -sf "$(basename "$resolved")" "/payload/system/$(basename "$file")"; \
			fi; \
		done; \
	done < /tmp/libraries.out && \
	# Package metadata and licenses for every package owning a shipped file
	make-dpkg-metadata


FROM scratch

COPY --from=builder /payload/ /

USER 65532:65532
