<h1 align="center">MMA-MTU: Benchmarking Multi-Task Micro-Action Understanding</h1>

<p align="center"><strong>ICLR 2027</strong></p>

<p align="center">
  <a href="https://lpynow.github.io/MMA-MTU/"><strong>Project Page</strong></a>
  &nbsp; | &nbsp;
  <a href="https://lpynow.github.io/MMA-MTU/MA_Grounding_Benchmark_ICLR_2027_Rebuttal_Version.pdf"><strong>Paper</strong></a>
  &nbsp; | &nbsp;
  <a href="https://openreview.net/forum?id=39GDtYveGE"><strong>OpenReview</strong></a>
  &nbsp; | &nbsp;
  <a href="https://huggingface.co/datasets/lpynow/MMA-MTU"><strong>Hugging Face Dataset</strong></a>
  &nbsp; | &nbsp;
  <a href="https://lpynow.github.io/MMA-MTU/#results"><strong>Interactive Results</strong></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> &middot;
  <a href="#dataset">Dataset</a> &middot;
  <a href="#benchmark-tasks">Tasks</a> &middot;
  <a href="#benchmark-results">Results</a> &middot;
  <a href="#citation">Citation</a>
</p>

## Overview

MMA-MTU benchmarks how multimodal large language models understand brief, low-amplitude movements in untrimmed videos. It builds on **MMA-82-Det** and uses shared videos and temporal annotations across recognition, temporal reasoning, grounding, detection, and description.

Paired queries refer to the same events using either the annotated action label or a description of the visible movement. Descriptions are annotated with guidance from frame differences, optical flow, body skeletons, and relative trajectories.

<p align="center">
  <img src="https://lpynow.github.io/MMA-MTU/figures/mma-mtu-overview.png" width="92%" alt="Overview of the five MMA-MTU tasks and the motion-evidence-guided annotation pipeline">
</p>

## Dataset

MMA-MTU covers **11,180 untrimmed videos**, **39,758 annotated action instances**, and **122,845 question-answer pairs** across **82 micro-action categories**. The four video domains are laboratory interviews, psychiatric interviews, street interviews, and television programs.

| Cross-subject split | Videos | Question-answer pairs |
|:--|--:|--:|
| Train | 7,839 | 86,501 |
| Validation | 2,127 | 22,681 |
| Test | 1,214 | 13,663 |
| **Total** | **11,180** | **122,845** |

Across all splits, **34,876** queries use descriptions in place of action labels. The test split contains **3,920** of these label-free queries. The dataset repository is on [Hugging Face](https://huggingface.co/datasets/lpynow/MMA-MTU).

<p align="center">
  <img src="https://lpynow.github.io/MMA-MTU/figures/mma-mtu-statistics.png" width="92%" alt="MMA-MTU test-set distribution by task and query type, with question and answer statistics">
</p>

## Benchmark Tasks

| Task | Subtasks | Model output |
|:--|:--|:--|
| Recognition | Video-level, category-constrained | One fine-grained action choice |
| Temporal Reasoning | Order, overlap-aware | A yes-or-no answer about the relationship between events |
| Grounding | Full-video, time-constrained, co-occurrence | Start and end times for every matching interval |
| Detection | Full-video, constrained | Action labels and timestamps for all matching events |
| Description | Full-video, time-constrained, category-constrained | Action labels, timestamps, and descriptions of how the movements unfold |

Recognition and temporal reasoning use accuracy. Grounding is evaluated with temporal F1, R@1, and mIoU@1. Detection uses event F1 and mAP. Description uses CLIPScore, BLEU-4, CIDEr-D, BLEURT, EMScore, label accuracy, and temporal IoU.

## Benchmark Results

The paper evaluates **36 models** in a shared zero-shot setting. Each row below reports the best result for one representative metric in Table 2.

| Task | Metric | Model | Score |
|:--|:--|:--|--:|
| Recognition | Accuracy | DeepSeek v4.1-Flash | 38.82 |
| Temporal Reasoning | Accuracy | Qwen3.8-Max | 66.62 |
| Grounding | Average R@1 | GLM-5.3-Flash | 26.65 |
| Detection | Average mAP | GPT 5.6 Luna | 5.44 |
| Description | CLIPScore | Qwen3.8-Max | 78.58 |

The [Benchmark Explorer](https://lpynow.github.io/MMA-MTU/#results) includes all 21 overall metrics, results for all 12 subtasks, comparisons of label and label-free queries, and supervised fine-tuning results for Qwen3.5-4B and Qwen3-VL-2B-Instruct. Each view includes the exact scores and links to its source table.

## Citation

BibTeX for the [OpenReview submission](https://openreview.net/forum?id=39GDtYveGE).

```bibtex
@inproceedings{anonymous2026mmamtu,
  title={{MMA}-{MTU}: Benchmarking Multi-Task Micro-Action Understanding},
  author={Anonymous},
  booktitle={Submitted to The Fifteenth International Conference on Learning Representations},
  year={2026},
  url={https://openreview.net/forum?id=39GDtYveGE},
  note={under review}
}
```

## Acknowledgments

The benchmark builds on temporal action annotations from the [MMA-82 project](https://lpynow.github.io/MMA-82-AIM/).
