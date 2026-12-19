# Optimize

The purpose of this task is to explore **Docker** image optimization techniques, focusing on image size, build performance, caching and security, by improving an existing `Dockerfile`.

## Initial State

Before making any changes, two measurements are performed:

- The initial build time, without using the build cache (`--no-cache`).
- The code-only rebuild time, after modifying a single line in `index.js`.

### Baseline Measurements

| Metric | Baseline (`node:20`) |
|:-------|---------------------:|
| Initial Build | 28.37 s |
| Code-Only Rebuild | 3.87 s |
| Image Disk Usage | 1.58 GB |
| Image Content Size | 392 MB |

### Observations

1. The initial build takes approximately **28 seconds**, with most of that time spent downloading and extracting the base image (`node:20`).
2. The code-only rebuild takes approximately **4 seconds**, but unnecessarily re-executes `npm install`.
3. The Dockerfile copies the entire build context before installing dependencies. Consequently, any change to the application source invalidates the cache for subsequent instructions.
4. The resulting image has a content size of approximately **392 MB**, leaving room for optimization.

## Optimization Process

This section details every step made to optimize the image build and size.

### 1. Lightweight Base Image

Replacing `node:20` with `node:20-slim`.

This significantly reduces the size of the base image while retaining the Node.js runtime and avoiding the additional compatibility considerations associated with Alpine Linux.

### 2. Docker Layer Caching

Reordering the Dockerfile instructions to separate dependency installation from application source code:

- Copy `package.json` first.
- Install dependencies.
- Copy the remaining application files.

This allows Docker to reuse the dependency installation layer when only application source files change.

### 3. Build Context Optimization

Adding a `.dockerignore` file to exclude unnecessary files from the build context:

- `README.md`
- `node_modules`

This prevents unnecessary files from being transferred to the Docker build process or copied into the image.

### 4. Non-Root User

Adding the following instruction:

```dockerfile
USER node
```

The official Node.js image already provides a dedicated `node` user. Running the application with this user instead of `root` follows the principle of least privilege and reduces the potential impact of a compromised application.

## Final Results

### Measurements

| Metric | Baseline (`node:20`) | Optimized (`node:20-slim`) |
|:-------|---------------------:|---------------------------:|
| Initial Build | 28.37 s | 3.31 s |
| Code-Only Rebuild | 3.87 s | 1.33 s |
| Image Disk Usage | 1.58 GB | 328 MB |
| Image Content Size | 392 MB | 73.7 MB |

*The optimized initial build was measured with the base image already downloaded. The baseline initial build used `--no-cache` and included downloading and extracting its base image.*

### Improvements

| Metric | Reduction |
|:-------|----------:|
| Image Disk Usage | ~ 79.2% |
| Image Content Size | ~ 81.2% |
| Code-Only Rebuild Time | ~ 65.6% |

The optimization process significantly reduced the Docker image size and improved rebuild performance. The most impactful changes were:

- Using a lightweight base image.
- Reordering Dockerfile instructions to take advantage of layer caching.
- Running the application as a non-root user.

The `.dockerignore` file also helps maintain a clean and efficient build context. The resulting image is considerably smaller, faster to rebuild after source code changes, and follows better security practices.
