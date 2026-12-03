# Inkling 2 Mini on llama.cpp — deployment findings

Notes from getting `unsloth/Inkling-2-Mini-GGUF` to serve on the two RTX 3060s
(2 × 12 GB) through LLMKube.

Environment: LLMKube `v0.10.18`, image
`ghcr.io/ggml-org/llama.cpp:server-cuda12-b12855`, driver 580.178.04,
Talos, model cache PVC `llmkube-model-cache` (100 Gi, longhorn).

## TL;DR — the config that actually loaded and served

```text
--model        /models/<hash>/Inkling-2-Mini-UD-Q4_K_XL.gguf
--n-gpu-layers 99
--split-mode   layer
--tensor-split 0.255,0.745
--ctx-size     65536
--flash-attn   on
--cache-type-k q8_0
--cache-type-v q8_0
--spec-type    draft-dspark
-md            /models/<hash>/dspark-Inkling-2-Mini-Q8_0.gguf
--spec-draft-n-max 2
--n-gpu-layers-draft 99
--fit          off
-b             2048
--metrics --jinja --alias inkling2-mini
```

No `--mmproj`. Resulting VRAM: ~9.6 GiB on GPU0, ~11.9 GiB on GPU1
(~21.5 GiB of the 24 GiB total). `/health` returns `{"status":"ok"}`.

Repo note: `inkling2-mini-isvc.yaml` currently uses `--tensor-split 0.50,0.50`.
That value is what prevented load (see "Tensor split" below); the proven value
is `0.255,0.745`.

## Findings

### 1. Source must be a repo or `/resolve/` URL

`source: https://huggingface.co/.../blob/main/...gguf` makes the downloader
fetch the HTML blob page, not the GGUF. Use either:

- `source: hf://unsloth/Inkling-2-Mini-GGUF` (what the repo uses), or
- `source: .../resolve/main/<file>.gguf`

`hf://` is runtime-resolved: the controller only validates the repo, the
`model-downloader` init container fetches at pod start. Changing the source
changes the staging hash (`/models/<hash>/`) and forces a re-download
(~18.8 GB for target + drafter + projector).

### 2. Staging rules

- `spec.files[0]` is the primary model; extra files (drafter) are staged
  alongside it.
- `spec.mmproj` is a separate field and is appended to the staged set.
- `kubectl -n llmkube-system get model inkling2-mini -o jsonpath='{.status.stagedFiles}'`
  must list primary + `dspark-...gguf`.

### 3. Speculative decoding is DSpark, not MTP

Inkling 2 has no MTP head; `--spec-type draft-mtp` never produced tokens from
the drafter. Correct mapping:

```yaml
speculativeDecoding:
  type: draft-dspark
  draftModel: dspark-Inkling-2-Mini-Q8_0.gguf
  nDraftMax: 2
```

`draftModel` (a file from `Model.spec.files`) and `draftModelRef` (a separate
`Model` CR) are mutually exclusive; either works, the companion file avoids a
second resource and a second cache entry. The operator emits `--spec-type` and
`-md`; it does **not** emit `--n-gpu-layers-draft`, so keep that in
`extraArgs` (set to `99`).

### 4. Sampling defaults are part of the recipe

Unsloth's defaults (`--temp 1.0 --top-p 1.0 --top-k 0 --min-p 0.0`) are what
the model was tuned for. The original `0.9 / 0.95 / 20` values diverged.

### 5. `--fit off`

llama.cpp `--fit` (default `on` in this build) rewrites "unset" arguments to
fit memory. For a fixed deployment that is exactly the wrong behaviour: it
changes the plan instead of failing loudly. Keep `--fit off` in `extraArgs`.

### 6. Layer split only — tensor split is unsupported

`--split-mode tensor` fails immediately:

```text
llama_model_load: error loading model: LLAMA_SPLIT_MODE_TENSOR not implemented for architecture 'inkling2_loop'
```

`llm_arch_supports_sm_tensor()` returns false for `INKLING2`/`INKLING2_LOOP`.
Support exists only in upstream PR #32751 ("model: enable inkling2 tensor
split"), still open. Use `--split-mode layer` (the operator default).

### 7. Tensor split math — why `0.50,0.50` OOMs and `0.255,0.745` works

The model is `inkling2_loop` with 24 physical layers, `loop.count = 3`,
`loop.start = 6`, `loop.end = 18`. That expands to:

```text
n_layer_all = 24 + (3 - 1) * (18 - 6) = 48 slots
```

Only the first 24 slots own weight tensors; slots 24–47 are the repeated
loop layers with no extra weights. But `dev_layer[]` is assigned over all 48
slots, and the ratio is compared as `slot / act_gpu_layers` (≈ `slot / 49`):

- `0.50,0.50` → split point at slot ~24 → **all 24 physical layers land on
  GPU0**, which then requests a single ~15.9 GiB CUDA buffer and dies:
  `allocating 15863.05 MiB on device 0: cudaMalloc failed: out of memory`.
- `0.255,0.745` → split point at slot 13 → physical layers 0–12 on GPU0,
  13–23 on GPU1, output layer (vocab 201k) on GPU1. Loads and serves.

Rule of thumb: on 2 devices the first ratio must stay **below `24/49 ≈ 0.49`**
or GPU1 gets no real weights. 0.255 is empirically good (~13/11 physical-layer
split plus the output layer on GPU1).

`--n-gpu-layers 60` vs `99` makes no difference: `act_gpu_layers` is clamped
to `n_layer_all + 1 = 49`, so both offload everything.

### 8. First compute-buffer allocation still fails, then recovers

With 65536 context the first graph reservation can exceed free VRAM, e.g.:

```text
ggml_gallocr_reserve_n_impl: failed to allocate CUDA0 buffer of size 15336073856
graph_reserve: failed to allocate compute buffers
sched_reserve: compute buffer allocation failed, retrying without pipeline parallelism
srv server_on_li: listening on http://...
```

That retry is internal and benign — the server comes up. Do not "fix" it by
lowering `--n-gpu-layers`; lowering `-b`/`--ctx-size` is the lever if it
becomes fatal.

Related warning in the same load:

```text
resolve_fused_ops: layer 24 is assigned to device CUDA1 but Flash Attention is assigned to device CUDA0 (usually due to missing support)
resolve_fused_ops: Flash Attention not supported, set to disabled
```

`flashAttention: true` is therefore effectively off for this model/device
layout. It does not prevent serving.

### 9. mmproj costs VRAM that isn't there

`mmproj-F16.gguf` is ~0.64 GB and is loaded in addition to the 17.6 GB target
and 0.5 GB drafter. On 24 GB total it competed with the compute buffers and
was disabled (`# mmproj: mmproj-F16.gguf`). If vision is needed, keep the
projector off the GPU (`--no-mmproj-offload`, i.e. `--mmproj-device none`) or
drop `--ctx-size` instead.

### 10. The operator duplicates `--n-gpu-layers` / `--tensor-split`

Deployment args contain the operator's own defaults first, then `extraArgs`:

```text
--n-gpu-layers 99 --split-mode layer --tensor-split 1,1  ... --n-gpu-layers 60 --tensor-split 0.50,0.50
```

llama.cpp warns `DEPRECATED: argument '--tensor-split' specified multiple
times ... (only last value will be used)` and uses the `extraArgs` value.
Harmless, but don't try to remove the duplication by deleting the `extraArgs`
entries — those are the ones that win.

### 11. GPU scheduling trap: time-slicing, not exclusive GPUs

The nvidia-device-plugin config advertises **8 replicas per physical GPU**
(`sharing.timeSlicing.replicas: 8`), so the node reports `nvidia.com/gpu: 16`
for 2 cards. Consequences:

- The scheduler will happily place two 2-GPU inference pods on the same two
  physical cards; they cannot both fit.
- `nvidia-smi` inside the device-plugin pod can show ~21 GiB allocated with
  "No running processes found": the plugin's PID namespace can't see the
  llama-server process. Run `nvidia-smi` inside the consuming pod instead, and
  trust `kubectl get pods` / per-pod `nvidia.com/gpu` limits for attribution.
- A manually created test pod (`inkling-full-test`, no owner) was the source
  of the "leaked" VRAM while Qwen was crash-looping. Delete test pods when
  done, and keep `replicas: 0` / `suspend: true` to park a service.

### 12. Log noise that is safe to ignore

Every container log starts with:

```text
ERROR: init 250 result=11warn: LLAMA_ARG_PORT environment variable is set, but will be overwritten by command line argument --port
```

`init 250 result=11` comes from the image entrypoint, not from llama.cpp, and
appears on successful starts too.

## Manual test pod (what was used to prove the config)

Apply against the cached staging dir, `securityContext` matching the operator
(uid/gid 1000), then delete it afterwards.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: inkling-manual-test
  namespace: llmkube-system
spec:
  restartPolicy: Never
  runtimeClassName: nvidia
  nodeName: k8s-control-1
  securityContext:
    runAsUser: 1000
    fsGroup: 1000
  containers:
    - name: llama
      image: ghcr.io/ggml-org/llama.cpp:server-cuda12-b12855
      args:
        - --model
        - /models/21937df84f00e567/Inkling-2-Mini-UD-Q4_K_XL.gguf
        - --port
        - "8094"
        - --host
        - 127.0.0.1
        - --alias
        - inkling2-mini
        - --n-gpu-layers
        - "99"
        - --split-mode
        - layer
        - --tensor-split
        - "0.255,0.745"
        - --ctx-size
        - "65536"
        - --flash-attn
        - "on"
        - --cache-type-k
        - q8_0
        - --cache-type-v
        - q8_0
        - --spec-type
        - draft-dspark
        - -md
        - /models/21937df84f00e567/dspark-Inkling-2-Mini-Q8_0.gguf
        - --spec-draft-n-max
        - "2"
        - --n-gpu-layers-draft
        - "99"
        - --fit
        - "off"
        - -b
        - "2048"
        - --metrics
        - --jinja
      volumeMounts:
        - name: cache
          mountPath: /models
          readOnly: true
      resources:
        limits:
          nvidia.com/gpu: 2
  volumes:
    - name: cache
      persistentVolumeClaim:
        claimName: llmkube-model-cache
        readOnly: true
```

Check it before touching the CRs:

```sh
POD=inkling-manual-test
kubectl -n llmkube-system logs "$POD" | grep -E "listening|model buffer size|error|failed"
kubectl -n llmkube-system exec "$POD" -- curl -s -m 3 http://127.0.0.1:8094/health
kubectl -n llmkube-system exec "$POD" -- nvidia-smi 2>/dev/null || true
kubectl -n llmkube-system delete pod "$POD"
```

## Verify the operator-managed service

```sh
# staged files: primary, drafter
kubectl -n llmkube-system get model inkling2-mini -o jsonpath='{.status.stagedFiles}{"\n"}'

# rendered args: extraArgs must win, -md and --spec-type present
kubectl -n llmkube-system get deploy inkling2-mini \
  -o jsonpath='{.spec.template.spec.containers[?(@.name=="llama-server")].args}{"\n"}'

# load/health
kubectl -n llmkube-system logs deploy/inkling2-mini -c llama-server | grep -E "listening|error|failed|model buffer size"
kubectl -n llmkube-system exec deploy/inkling2-mini -c llama-server -- curl -s http://127.0.0.1:8080/health
```

`replicas: 0` stops the deployment without deleting the Model/cache; `1` starts
it again (expect a long first start while the drafter/target are fetched if the
staging hash changed).
