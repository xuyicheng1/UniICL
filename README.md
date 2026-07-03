<div align="center">
  <h1>UniICL: Systematizing Unified Multimodal In-context Learning through a Capability-Oriented Taxonomy</h1>
</div>

<p align="center">
  <strong><a href="https://github.com/xuyicheng-zju">Yicheng Xu</a><sup>1</sup></strong> &middot;
  <strong><a href="https://github.com/zhangzjn">Jiangning Zhang</a><sup>1,*,&dagger;</sup></strong> &middot;
  <strong><a href="https://github.com/xzc-zju">Zhucun Xue</a><sup>1</sup></strong> &middot;
  <strong><a href="https://github.com/sjtuplayer">Teng Hu</a><sup>2</sup></strong> &middot;
  <strong><a href="https://scholar.google.com/citations?hl=en&user=y68DLo4AAAAJ">Ran Yi</a><sup>2</sup></strong> &middot;
  <strong><a href="https://scholar.google.com/citations?view_op=search_authors&mauthors=Xiaobin%20Hu%20National%20University%20of%20Singapore">Xiaobin Hu</a><sup>3</sup></strong> &middot;
  <strong><a href="https://scholar.google.com/citations?hl=en&user=qYcgBbEAAAAJ">Yong Liu</a><sup>1,&dagger;</sup></strong> &middot;
  <strong><a href="https://scholar.google.com/citations?hl=en&user=RwlJNLcAAAAJ">Dacheng Tao</a><sup>4</sup></strong>
</p>

<p align="center">
  <strong><sup>1</sup>Zhejiang University</strong> &nbsp;&nbsp;
  <strong><sup>2</sup>Shanghai Jiao Tong University</strong> &nbsp;&nbsp;
  <strong><sup>3</sup>National University of Singapore</strong> &nbsp;&nbsp;
  <strong><sup>4</sup>Nanyang Technological University</strong>
</p>

<p align="center">
  <sup>*</sup>Equal contribution &nbsp;&nbsp;
  <sup>&dagger;</sup>Corresponding authors
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2603.24690">
    <img src="https://img.shields.io/badge/arXiv-2603.24690-b31b1b?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv">
  </a>
  <a href="https://huggingface.co/xuyicheng-zju/UniICL">
    <img src="https://img.shields.io/badge/Model-UniICL-ffcc4d?style=for-the-badge&logo=huggingface&logoColor=black" alt="Model">
  </a>
  <a href="https://huggingface.co/datasets/xuyicheng-zju/UniICL-760K">
    <img src="https://img.shields.io/badge/Dataset-UniICL--760K-ffcc4d?style=for-the-badge&logo=huggingface&logoColor=black" alt="Dataset">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Apache--2.0-2f80ed?style=for-the-badge" alt="License">
  </a>
</p>

<table align="center">
  <tr>
    <td align="center" bgcolor="#f6f8fa"><a href="#overview"><b>Overview</b></a></td>
    <td align="center" bgcolor="#f6f8fa"><a href="#installation"><b>Install</b></a></td>
    <td align="center" bgcolor="#f6f8fa"><a href="#download-models-and-data"><b>Download</b></a></td>
    <td align="center" bgcolor="#f6f8fa"><a href="#training"><b>Train</b></a></td>
    <td align="center" bgcolor="#f6f8fa"><a href="#uniicl-bench-evaluation"><b>Evaluate</b></a></td>
    <td align="center" bgcolor="#f6f8fa"><a href="#results"><b>Results</b></a></td>
    <td align="center" bgcolor="#f6f8fa"><a href="#acknowledgement"><b>Acknowledgement</b></a></td>
  </tr>
</table>

<p align="center">
  <img src="assets/teaser.png" width="1000px" alt="UniICL teaser">
</p>

UniICL is a unified multimodal in-context learning framework for both visual
understanding and generation. The release includes the UniICL model code,
UniICL-760K data utilities, UniICL&#8209;Bench evaluation scripts, and links to the
public model and dataset assets.

<a id="highlights"></a>

## 💡 Highlights

<table>
  <tr>
    <td width="25%" valign="top">
      <img src="https://img.shields.io/badge/Taxonomy-6%20capabilities-1f6feb?style=flat-square" alt="Taxonomy"><br>
      Capability-oriented organization of multimodal ICL into perception, imitation, conception, deduction, analogy, and discernment.
    </td>
    <td width="25%" valign="top">
      <img src="https://img.shields.io/badge/Data-760K%20episodes-2da44e?style=flat-square" alt="Dataset"><br>
      A large-scale training suite with curated demonstration contexts for both understanding and generation tasks.
    </td>
    <td width="25%" valign="top">
      <img src="https://img.shields.io/badge/Benchmark-15%20subtasks-f97316?style=flat-square" alt="Benchmark"><br>
      UniICL&#8209;Bench evaluates clean shot scaling and stability under context replacement, reordering, and noisy demonstrations.
    </td>
    <td width="25%" valign="top">
      <img src="https://img.shields.io/badge/CAPM-Context%20adaptive-7c3aed?style=flat-square" alt="CAPM"><br>
      Context-Adaptive Prototype Modulator extracts demonstration prototypes and injects task-aware modulation into the backbone.
    </td>
  </tr>
</table>

<a id="release-components"></a>

## 📦 Release

| Component | Contents |
| --- | --- |
| `UniICL/` | Model implementation, CAPM module, training code, and minimal inference entrypoint. |
| `UniICL-760K/` | Dataset documentation, conversion scripts, and Hugging Face packaging utilities. |
| <code>UniICL&#8209;Bench/</code> | Benchmark annotations, task evaluators, scorer wrappers, and the shared evaluation entrypoint. |

Large annotations, image assets, and model weights are hosted on Hugging Face.

<a id="overview"></a>

## 🧭 Overview

### 🏗️ Data Pipeline and Demonstration Assembly

<table>
  <tr>
    <td colspan="2" align="center">
      <img src="assets/pipeline.svg" width="1000px" alt="UniICL data curation pipeline">
      <br><em>UniICL-760K is built through dense annotation, generative synthesis, quality filtering, and task-aligned demonstration assembly.</em>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/feature_assembly.png" alt="Feature-Based demonstration assembly">
      <br><em>Feature-Based assembly retrieves relevant and diverse demonstrations in multimodal embedding space.</em>
    </td>
    <td width="50%" align="center">
      <img src="assets/intent_assembly.png" alt="Intent-Based demonstration assembly">
      <br><em>Intent-Based assembly matches structured task constraints against fine-grained annotations.</em>
    </td>
  </tr>
</table>

### 📊 Dataset Statistics

<p align="center">
  <img src="assets/dataset_statistics.png" width="1000px" alt="UniICL-760K statistics">
</p>

<p align="center"><em>UniICL-760K covers 15 subtasks organized by a capability-oriented taxonomy.</em></p>

### 🗂️ Dataset and Benchmark Composition

Assembly uses `Feat.` for Feature-Based retrieval and `Intent` for Intent-Based matching. `Chain-of-Editing` is benchmark-only and excluded from training.

<table>
  <thead>
    <tr>
      <th>Level</th>
      <th>Sub-task</th>
      <th>Image Source</th>
      <th>Mod.</th>
      <th>Assembly</th>
      <th align="right">Train Pool</th>
      <th align="right">Bench Episodes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3" valign="middle"><strong>1. Perception</strong></td>
      <td>Visual Grounding</td>
      <td><a href="https://laion.ai/blog/laion-5b/">LAION-HR</a></td>
      <td>Und.</td>
      <td>Feat.</td>
      <td align="right">66,347</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Attribute Recognition</td>
      <td><a href="https://laion.ai/blog/laion-5b/">LAION-HR</a></td>
      <td>Und.</td>
      <td>Feat.</td>
      <td align="right">64,338</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Image Manipulation</td>
      <td>Synthesis</td>
      <td>Gen.</td>
      <td>Feat.</td>
      <td align="right">59,415</td>
      <td align="right">50</td>
    </tr>
    <tr>
      <td rowspan="3" valign="middle"><strong>2. Imitation</strong></td>
      <td>Style-Aware Caption</td>
      <td><a href="https://laion.ai/blog/laion-5b/">LAION-HR</a></td>
      <td>Und.</td>
      <td>Feat.</td>
      <td align="right">67,225</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Scene Reasoning</td>
      <td><a href="https://laion.ai/blog/laion-5b/">LAION-HR</a></td>
      <td>Und.</td>
      <td>Feat.</td>
      <td align="right">66,074</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Instructional Generation</td>
      <td>Synthesis</td>
      <td>Gen.</td>
      <td>Feat.</td>
      <td align="right">60,990</td>
      <td align="right">50</td>
    </tr>
    <tr>
      <td rowspan="2" valign="middle"><strong>3. Conception</strong></td>
      <td>Fast Concept Mapping</td>
      <td>Synthesis</td>
      <td>Und.</td>
      <td>Intent</td>
      <td align="right">50,000</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Fast Concept Generation</td>
      <td>Synthesis</td>
      <td>Gen.</td>
      <td>Intent</td>
      <td align="right">50,000</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td rowspan="2" valign="middle"><strong>4. Deduction</strong></td>
      <td>World-Aware Planning</td>
      <td><a href="https://huggingface.co/datasets/sii-research/World-Aware-Planning">World-Aware Planning</a></td>
      <td>Und.</td>
      <td>Intent</td>
      <td align="right">29,824</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Chain-of-Editing</td>
      <td>Synthesis</td>
      <td>Gen.</td>
      <td>Intent</td>
      <td align="right">--</td>
      <td align="right">50</td>
    </tr>
    <tr>
      <td rowspan="2" valign="middle"><strong>5. Analogy</strong></td>
      <td>Analogical Inference</td>
      <td><a href="https://laion.ai/blog/laion-5b/">LAION-HR</a></td>
      <td>Und.</td>
      <td>Intent</td>
      <td align="right">51,028</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Analogical Editing</td>
      <td>Synthesis</td>
      <td>Gen.</td>
      <td>Intent</td>
      <td align="right">18,710</td>
      <td align="right">50</td>
    </tr>
    <tr>
      <td rowspan="3" valign="middle"><strong>6. Discernment</strong></td>
      <td>Aesthetic Assessment</td>
      <td><a href="https://arxiv.org/abs/1412.4940">AVA</a></td>
      <td>Und.</td>
      <td>Feat.</td>
      <td align="right">80,481</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Forgery Detection</td>
      <td><a href="https://arxiv.org/abs/2507.02664">AIGI-Holmes</a></td>
      <td>Und.</td>
      <td>Feat.</td>
      <td align="right">40,661</td>
      <td align="right">100</td>
    </tr>
    <tr>
      <td>Visual Refinement</td>
      <td>Synthesis</td>
      <td>Gen.</td>
      <td>Feat.</td>
      <td align="right">27,996</td>
      <td align="right">50</td>
    </tr>
  </tbody>
</table>

### 🧠 CAPM Architecture

<p align="center">
  <img src="assets/capm.png" width="1000px" alt="CAPM architecture">
</p>

<p align="center"><em>CAPM adapts the backbone by extracting contextual prototypes from demonstrations and injecting context-aware modulation into selected layers.</em></p>

<a id="installation"></a>

## ⚙️ Installation

### 1. Install Requirements

    git clone https://github.com/xuyicheng-zju/UniICL.git
    cd UniICL

    conda create -n uniicl python=3.10 -y
    conda activate uniicl

    # Install core dependencies.
    python -m pip install -r requirements.txt

    # Optional acceleration kernels.
    python -m pip install -r requirements-accelerator.txt

If the pinned PyTorch build does not match your CUDA driver, install a matching
PyTorch wheel first and then install the remaining requirements.

<a id="download-models-and-data"></a>

## ⬇️ Download Models and Data

Install the Hugging Face CLI if it is not already available:

    python -m pip install -U huggingface_hub

Download the released UniICL model weights:

    # UniICL model checkpoint
    huggingface-cli download xuyicheng-zju/UniICL --local-dir /path/to/UniICL-checkpoint

Download UniICL-760K annotations and image archives:

    # UniICL-760K annotations and image archives
    huggingface-cli download xuyicheng-zju/UniICL-760K --repo-type dataset --local-dir /path/to/UniICL-760K

After download, place or unpack the dataset so that the runtime layout is:

```text
UniICL-760K/
  Aesthetic-Assessment/
  Analogical-Editing/
  ...
  images/
    AIGI-Holmes/
    AVA/
    World-Aware Planning/
    LAION-HR/
    T2I/
    I2I/
    degraded/
    Concept/
    Chain-of-Editing/
```

The dataset README contains the full file layout and release counts:
[`UniICL-760K/README.md`](UniICL-760K/README.md).

<a id="configure-local-paths"></a>

## 🛠️ Configure Local Paths

Edit [`local_paths.py`](local_paths.py) before training or evaluation:

```python
UNIICL_BASE_MODEL = "/path/to/base-or-released-uniicl"
UNIICL_FINETUNED_MODEL = "/path/to/finetuned-uniicl"
UNIICL_TARGET_CHECKPOINT = "/path/to/evaluation-checkpoint"

HPSV3_CHECKPOINT = "/path/to/HPSv3.safetensors"
QALIGN_MODEL = "/path/to/qalign-or-hf-id"
JUDGE_MODEL = "your-judge-model-name"
JUDGE_API_BASE = "http://127.0.0.1:8000/v1"
```

`UNIICL_760K_ROOT`, `UNIICL_BENCH_ROOT`, and `UNIICL_ROOT` are inferred from the
repository layout by default. Keep them unchanged unless you move directories.

<a id="prepare-uniicl-760k-for-training"></a>

## 🧰 Prepare UniICL-760K for Training

Convert the downloaded annotations into the JSONL and Parquet artifacts consumed
by the training dataloaders:

    # convert all released training tasks
    cd UniICL-760K
    bash convert_unified.sh

Convert a subset of tasks during debugging:

    # convert selected tasks during debugging
    bash convert_unified.sh --tasks visual_grounding,scene_reasoning,instructional_generation

The conversion writes deterministic artifacts next to the released annotations:

- understanding tasks: `*_uniicl.jsonl`
- generation tasks: `parquet_*` directories

<a id="training"></a>

## 🚀 Training

The training scripts read model and dataset locations from `local_paths.py`.
The default configuration is [`UniICL/data/configs/unified_icl.yaml`](UniICL/data/configs/unified_icl.yaml).

Train the unified ICL model without CAPM:

    # standard UniICL training
    cd UniICL
    NPROC_PER_NODE=8 TOTAL_STEPS=20000 bash scripts/train_uniicl.sh

Train with CAPM enabled:

    # CAPM-enabled training
    cd UniICL
    NPROC_PER_NODE=8 TOTAL_STEPS=10000 bash scripts/train_uniicl_capm.sh

Useful environment overrides:

    UNICL_DATASET_CONFIG=/path/to/config.yaml
    UNICL_RESULTS_DIR=/path/to/run_outputs
    UNICL_CHECKPOINT_DIR=/path/to/run_outputs/checkpoints
    UNICL_RESUME_FROM=/path/to/checkpoint
    WANDB_OFFLINE=True

After training, copy tokenizer, config, and autoencoder assets from the base
model into the evaluation checkpoint directory:

    cd UniICL
    bash scripts/prepare_uniicl_checkpoint.sh

`prepare_uniicl_checkpoint.sh` uses `UNIICL_BASE_MODEL` and
`UNIICL_TARGET_CHECKPOINT` from `local_paths.py`.

<a id="inference"></a>

## 🔍 Inference

Understanding example:

    python UniICL/scripts/run_uniicl_inference.py \
      --model-path /path/to/finetuned-uniicl \
      --image /path/to/example.jpg \
      --prompt "Answer the question about this image." \
      --understanding-output

Generation example:

    python UniICL/scripts/run_uniicl_inference.py \
      --model-path /path/to/finetuned-uniicl \
      --prompt "Generate an image of a lighthouse at dusk." \
      --output-image generated.png

Use `--no-capm` to disable CAPM at inference time for ablations.

<a id="uniicl-bench-evaluation"></a>

## 🧪 UniICL&#8209;Bench Evaluation

UniICL&#8209;Bench contains 1,250 benchmark episodes across 15 subtasks. The shared
entrypoint is [`UniICL-Bench/run_eval.py`](UniICL-Bench/run_eval.py).

Run one task at a fixed shot count:

    cd UniICL-Bench
    python run_eval.py --model uniicl --task visual_grounding --k-shot 2

Run the full shot sweep for one task:

    cd UniICL-Bench
    python run_eval.py --model uniicl --task visual_grounding --ablation

Run the benchmark task queues in parallel:

    cd UniICL-Bench
    python run_eval.py --model uniicl --parallel --ablation

The parallel mode uses the GPU task map in `run_eval.py`. For smaller machines,
run selected tasks with `--task` instead.

Generation and open-ended evaluation require external scorers or judge services:

- `JUDGE_MODEL` and `JUDGE_API_BASE`: OpenAI-compatible judge endpoint.
- `HPSV3_CHECKPOINT`: HPSv3 checkpoint for instruction-following generation.
- `QALIGN_MODEL`: Q-Align model path or id for visual refinement scoring.

Supported public task keys are listed in
[`UniICL-Bench/README.md`](UniICL-Bench/README.md).

<a id="results"></a>

## 📈 Results

<p align="center">
  <img src="assets/main_results.png" width="1000px" alt="UniICL main benchmark results">
</p>

<p align="center"><em>Main UniICL&#8209;Bench results across capability categories. Z.s., Pk., and Eff. denote zero-shot, peak shot performance, and ICL efficiency.</em></p>

<p align="center">
  <img src="assets/qualitative_results.png" width="1000px" alt="Qualitative generation comparisons">
</p>

<p align="center"><em>Qualitative comparison on generative in-context learning tasks.</em></p>

<a id="license"></a>

## 📄 License

This project is released under the Apache-2.0 license.

<a id="acknowledgement"></a>

## 🤗 Acknowledgement

  * [BAGEL](https://bagel-ai.org/): unified multimodal backbone of UniICL and codebase.
  * [LAION](https://laion.ai/blog/laion-5b/), [AVA](https://arxiv.org/abs/1412.4940), [AIGI-Holmes](https://arxiv.org/abs/2507.02664), and [World-Aware Planning](https://huggingface.co/datasets/sii-research/World-Aware-Planning): data sources used to construct UniICL-760K.
  * [FLUX.1](https://huggingface.co/black-forest-labs/FLUX.1-dev), [FLUX.2](https://huggingface.co/black-forest-labs/FLUX.2-dev), [FLUX.1 Kontext](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev), [Stable Diffusion](https://stability.ai/stable-image), [Qwen-Image](https://github.com/QwenLM/Qwen-Image), [Qwen-Image-Edit](https://huggingface.co/Qwen/Qwen-Image-Edit), [Z-Image](https://github.com/Tongyi-MAI/Z-Image), and related variants: image generation and editing expert models used for synthetic data construction.
  * [RAM++](https://recognize-anything.github.io/), [Rex-Omni](https://arxiv.org/abs/2510.12798), [SAM 2](https://ai.meta.com/sam2/), [Qwen3-VL](https://github.com/QwenLM/Qwen-VL), [GLM-4.5V](https://arxiv.org/abs/2507.01006), [DINOv3](https://ai.meta.com/dinov3/), [HPSv3](https://github.com/MizzenAI/HPSv3), and [Q-Align](https://github.com/Q-Future/Q-Align): models used for dataset construction and benchmark evaluation.

<a id="citation"></a>

## 📚 Citation

If you find UniICL useful for your research, please cite:

```bibtex
@article{xu2026uniicl,
  title={UniICL: Systematizing Unified Multimodal In-context Learning through a Capability-Oriented Taxonomy},
  author={Xu, Yicheng and Zhang, Jiangning and Xue, Zhucun and Hu, Teng and Yi, Ran and Hu, Xiaobin and Liu, Yong and Tao, Dacheng},
  journal={arXiv preprint arXiv:2603.24690},
  year={2026}
}
```
