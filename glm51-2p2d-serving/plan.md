# Execution Plan: GLM-5.1 2P2D Serving

## Phase 1: Image Build (Optional, ~45 min)

### Step 1: Build Container Image
- Dockerfile: multi-stage build on `nvidia/cuda:13.0.2-cudnn-devel-ubuntu22.04`
- Components: SGLang 0.5.10, nixl 1.0.1 (xqun3 fork), UCCL-EP, EFA 1.47, UCX 1.18.0
- Push to ECR: `<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/sglang-nixl:<tag>`
- Skip if image already exists in ECR

## Phase 2: Model Distribution (~5 min)

### Step 2: Download Model to All GPU Nodes
- Deploy indexed Job (completions=4, parallelism=4) with topology spread
- Each pod downloads from S3 using s5cmd (256 workers, ~8-10 GB/s)
- Model stored at `/data/models/GLM-5.1-FP8` on local NVMe
- Sentinel file prevents re-download on retry

## Phase 3: Deploy Serving Stack (~5 min + 15 min warmup)

### Step 3: Deploy All Components
Apply manifests in order:
1. Namespace (`glm51-test`)
2. Prefill ConfigMap (launcher.sh with S3 cache restore + DeepEP normal mode)
3. Decode ConfigMap (launcher.sh with S3 cache restore + DeepEP low_latency + EAGLE)
4. Prefill StatefulSet (2 replicas, PP=2, TP=8, anti-affinity)
5. Decode StatefulSet (2 replicas, TP=16, DP=16, anti-affinity)
6. DeepGEMM cache sidecar (syncs to S3 every 5 min)
7. PD Router (sglang_router mini-lb mode)
8. Services (headless for StatefulSet, ClusterIP for external access)

### Startup Timeline
```
T+0:     Pods scheduled, containers pulling image (if not cached)
T+1min:  Containers start, S3 cache restore begins
T+2min:  Cache restored (or JIT begins if no cache)
T+5min:  Model loaded into GPU memory
T+7min:  (warm) Server ready / T+20min: (cold) JIT complete, server ready
```

## Phase 4: Validation (~2 min)

### Step 4: Health Check + Smoke Test
- Verify all pods Running
- Check `/health` endpoint on prefill and decode services
- Send test inference request through router
- Verify DeepGEMM cache sidecar is syncing

## Estimated Total Time
- With existing image + S3 cache: ~12 minutes
- With image build + cold JIT: ~65 minutes

## Important Notes
- Pod anti-affinity ensures prefill pods on different nodes (same for decode)
- terminationGracePeriodSeconds=120 for Spot interrupt handling
- DeepGEMM sidecar uses `--size-only` for efficient S3 sync
- nixl uses EFA LIBFABRIC backend (not UCX) for KV transfer
- UCCL uses separate EFA devices from nixl (device split in launcher)
