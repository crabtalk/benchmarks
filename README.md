# CrabTalk Benchmarks

Reproducible benchmarks across CrabTalk products, organized by product.

## `berm/` — Wasmtime AOT vs. V8

Comparing [`berm`](https://github.com/crabtalk/crab/tree/main/berm/berm) (Wasmtime AOT, per-call isolated stores, async host-call suspension) against V8 runtimes (`workerd`, `Deno`, and `Node.js`):

| Suite | What it measures | Writeup |
| --- | --- | --- |
| [`berm/v8-memory`](./berm/v8-memory) | Memory density at 100–1,000 concurrent I/O-waiting calls and post-burst RSS reclamation | [Wasmtime vs. V8 Memory](https://crabtalk.ai/blog/wasmtime-vs-v8-memory) |
| [`berm/v8-noisy-neighbor`](./berm/v8-noisy-neighbor) | OOM blast radius when 1 runaway allocator shares a host with 99 healthy callers | [Noisy-Neighbor OOM Blast Radius](https://crabtalk.ai/blog/wasmtime-vs-v8-noisy-neighbor) |
| [`berm/v8-cold-start`](./berm/v8-cold-start) | Call #1 vs. Call #1,000 warmup curve and 1,000 distinct long-tail services | [Call #1 vs. Call #1,000 Cold Start](https://crabtalk.ai/blog/wasmtime-vs-v8-cold-start) |
| [`berm/v8-aeo-replay`](./berm/v8-aeo-replay) | End-to-end 1,018-site YC agent-readiness audit replay (unmodified `crabtalk/aeo` vs. 1:1 JS port) | [1,018-Site AEO Audit Replay](https://crabtalk.ai/blog/wasmtime-vs-v8-aeo-replay) |

### Running a `berm` benchmark

Each suite is self-contained in Docker and clones [`crabtalk/crab`](https://github.com/crabtalk/crab) at build time (default `CRAB_REF=v0.2.3`):

```sh
docker build -f berm/v8-memory/Dockerfile -t berm-v8-memory .
docker run --rm --ulimit nofile=65536:65536 -v "$PWD/berm/v8-memory/results:/bench/results" berm-v8-memory
```

Override the Crab version with `--build-arg CRAB_REF=main`. See each suite's README for scenario knobs and reference results.
