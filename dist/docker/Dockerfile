# This Dockerfile expects a pre-built Linux binary at: bin/linux-amd64/kiteworks-mcp
# Build the binary first using: make linux-amd64

# Using Google's distroless static nonroot image
# This is a minimal image with no shell, package manager, or unnecessary binaries
# More secure than Alpine as it reduces attack surface significantly
FROM gcr.io/distroless/static-debian13:nonroot

# OCI labels - required for GHCR to link the package to the repository
# and allow visibility/access management from GitHub
LABEL org.opencontainers.image.source="https://github.com/kiteworks/mcp"
LABEL org.opencontainers.image.description="Kiteworks MCP Server"
LABEL org.opencontainers.image.licenses="Apache-2.0"

# Set working directory
WORKDIR /app

# Copy pre-built binary from bin/linux-amd64/
# The distroless nonroot user is 65532:65532
COPY --chown=65532:65532 bin/linux-amd64/kiteworks-mcp ./kiteworks-mcp

# Expose HTTP port
EXPOSE 8080

# Note: HEALTHCHECK removed as distroless has no wget/curl
# Health checks are defined in docker-compose.yml instead

# Default command
# Using array syntax required for distroless (no shell available)
ENTRYPOINT ["/app/kiteworks-mcp"]
CMD ["serve"]
