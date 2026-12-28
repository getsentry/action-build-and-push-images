# Changelog

## Unreleased

- Stop recompressing published layers to gzip. Base image layers keep their compression, such as zstd for Docker Hardened Images, so pulling those images needs Docker 23.0 or later. Self-hosted requires Docker 23.0 since 26.12.1 (getsentry/self-hosted#4664).
- Skip QEMU setup when every requested platform matches the runner's native architecture. This avoids pulling and caching the binfmt image for native builds.
- Add `cache_from` and `cache_to` inputs so callers can change or disable the BuildKit cache.
- Authenticate Docker to Google Artifact Registry with a short-lived WIF access token instead of writing a credentials file and running `gcloud auth configure-docker`.
