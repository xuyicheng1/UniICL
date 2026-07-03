# UniICL Code

This directory contains the public model, training, and inference code for UniICL.

## Components

| Path | Contents |
| --- | --- |
| `data/` | Dataset builders, configs, and public dataset registry. |
| `modeling/` | Unified BAGEL-style backbone, visual encoders, VAE, and tokenizer/model utilities. |
| `models/capm.py` | Context-Adaptive Prototype Modulator (CAPM). |
| `train/` | Distributed training entrypoint and FSDP checkpoint utilities. |
| `inferencer.py` | Interleaved understanding and generation inference core. |
| `scripts/train_uniicl.sh` | Unified ICL training without CAPM. |
| `scripts/train_uniicl_capm.sh` | Unified ICL training with CAPM enabled. |
| `scripts/run_uniicl_inference.py` | Minimal single-sample inference entrypoint. |
| `scripts/prepare_uniicl_checkpoint.sh` | Copy tokenizer, config, and autoencoder assets into a finetuned checkpoint directory. |

## Expected Layout

The open-source release assumes this root structure:

```text
UniICL/
  UniICL-Bench/
  UniICL-760K/
  UniICL/
  local_paths.py
```

Before conversion, training, or evaluation, edit `../local_paths.py`:

```python
UNIICL_BASE_MODEL = "/path/to/base-model"
UNIICL_FINETUNED_MODEL = "/path/to/finetuned-checkpoint"
UNIICL_TARGET_CHECKPOINT = "/path/to/finetuned-checkpoint"
```

`UNIICL_BASE_MODEL` should point to the released base model assets. `UNIICL_FINETUNED_MODEL` is used by evaluation and inference. `UNIICL_TARGET_CHECKPOINT` is the directory prepared for evaluation after training.

## Training

First convert the UniICL-760K public train annotations:

```bash
cd ../UniICL-760K
bash convert_unified.sh
```

Train the unified ICL model without CAPM:

```bash
cd ../UniICL
NPROC_PER_NODE=8 TOTAL_STEPS=10000 bash scripts/train_uniicl.sh
```

Train with CAPM enabled:

```bash
cd ../UniICL
NPROC_PER_NODE=8 TOTAL_STEPS=10000 bash scripts/train_uniicl_capm.sh
```

Useful environment overrides:

```bash
UNICL_DATASET_CONFIG=/path/to/config.yaml
UNICL_RESULTS_DIR=/path/to/run_outputs
UNICL_CHECKPOINT_DIR=/path/to/run_outputs/checkpoints
UNICL_RESUME_FROM=/path/to/checkpoint
WANDB_OFFLINE=True
```

## Checkpoint Preparation

After training, copy tokenizer, config, and autoencoder assets from the base model into the evaluation checkpoint directory:

```bash
cd ../UniICL
bash scripts/prepare_uniicl_checkpoint.sh
```

`prepare_uniicl_checkpoint.sh` uses `UNIICL_BASE_MODEL` and `UNIICL_TARGET_CHECKPOINT` from `../local_paths.py`.

A CAPM checkpoint should contain:

```text
checkpoint/
  ema.safetensors or model.safetensors
  capm_config.json
  vocab.json
  merges.txt
  tokenizer.json
  tokenizer_config.json
  llm_config.json
  vit_config.json
  ae.safetensors
```

For compatibility with older internal checkpoints, the loader also accepts `prism_config.json` and automatically remaps legacy `prism.*` checkpoint keys to the public `capm.*` module names.

## Inference

Understanding example:

```bash
python scripts/run_uniicl_inference.py \
  --model-path /path/to/checkpoint \
  --image /path/to/example.jpg \
  --prompt "Answer the question about this image." \
  --understanding-output
```

Generation example:

```bash
python scripts/run_uniicl_inference.py \
  --model-path /path/to/checkpoint \
  --prompt "Generate an image of a lighthouse at dusk." \
  --output-image generated.png
```

Use `--no-capm` to disable CAPM at inference time for ablations.
