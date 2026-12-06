# Build Your Application Image: Student Starter

An incomplete image recipe. Implement the contract without copying the mentor startup path.

Read `docs/image-contract.md`, `package.json`, the lockfile and relevant source first. Dockerfile build uses only supplied files and a running Docker engine; no host Node/npm install is required.

## Reproduce

```bash
docker build -t campus-events:v1 .
docker run -d --name campus-student -p 127.0.0.1:8083:3000 campus-events:v1
curl --noproxy '*' -i http://127.0.0.1:8083/health
```

Complete Dockerfile first. Use the contract, not the preview script from the demonstration. The final dot is the repository-root build context.

Read state and logs before changing code. Keep host port and request URL consistent. If the name already exists, inspect your previous exercise object before removing it. Do not stop other processes or containers.

## Cleanup

```bash
docker stop campus-student
docker rm campus-student
```

Use dummy data only. `.dockerignore` excludes local environment values and installed host dependencies from the build context. Do not use real secrets during this practice.
