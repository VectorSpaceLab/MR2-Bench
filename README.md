<h1 align="center">MR²-Bench: Going Beyond Matching to Reasoning in Multimodal Retrieval</h1>
<p align="center">
    <a href="https://www.arxiv.org/pdf/2509.26378">
        <img alt="Build" src="http://img.shields.io/badge/cs.CV-arXiv%3A2509.26378-B31B1B.svg">
    </a>
    <a href="https://huggingface.co/datasets/JUNJIE99/MR2-Bench">
        <img alt="Build" src="https://img.shields.io/badge/🤗 Dataset-MR² Bench-yellow">
    </a>
    <a href="https://github.com/VectorSpaceLab/MR2-Bench">
        <img alt="Build" src="https://img.shields.io/badge/Github-Code-blue">
    </a>
</p>
<p align="center">
    <a href="https://www.baai.ac.cn/">
        <img alt="Build" src="https://img.shields.io/badge/BAAI-red">
    </a>
</p>

This repo contains the annotation data and evaluation code for the paper "[MR²-Bench: Going Beyond Matching to Reasoning in Multimodal Retrieval](https://www.arxiv.org/pdf/2509.26378)".

## 🔔 News:
- 🥳 10/10/2025: We have released the MR²-Bench [Benchmark](https://huggingface.co/datasets/JUNJIE99/MR2-Bench), [Paper](https://www.arxiv.org/pdf/2509.26378), and [Code](https://github.com/VectorSpaceLab/MR2-Bench)! 🔥

## License
Our dataset is under the CC-BY-NC-SA-4.0 license.

⚠️ If you need to access and use our dataset, you must understand and agree: **This dataset is for research purposes only and cannot be used for any commercial or other purposes. The user assumes all effects arising from any other use and dissemination.**

We do not own the copyright of the source materials (images, text) used in this benchmark, which are derived from public datasets or online platforms like Stack Exchange. For the data used, we respect and acknowledge any copyrights of the original authors.

If the original authors of the related works still believe that their content should be removed, please contact mr2benchmark@gmail.com or directly raise an issue.

## Introduction
[cite_start]We introduce **MR²-Bench**, the first benchmark designed to evaluate **reasoning-intensive multimodal retrieval**[cite: 8]. [cite_start]Existing benchmarks primarily test surface-level semantic matching, failing to assess the deeper reasoning required for complex real-world scenarios[cite: 7, 29]. [cite_start]MR²-Bench addresses this gap by providing tasks that require logical, spatial, and causal inference[cite: 9].

[cite_start]The benchmark includes **1,309 curated queries** across **12 sub-tasks** and **3 meta-tasks**[cite: 12, 73]. [cite_start]It features diverse data types, including natural images, diagrams, charts, and visual puzzles, moving beyond the typical natural images found in other benchmarks[cite: 10, 39]. [cite_start]Our evaluation of state-of-the-art models reveals a significant performance drop on MR²-Bench compared to existing benchmarks (e.g., a top model drops from 77.78% on MMEB to 9.91% on MR²-Bench in Recall@1) [cite: 13, 49][cite_start], highlighting the need for more advanced reasoning-intensive retrievers[cite: 14]. [cite_start]We anticipate that MR²-Bench will guide the community in developing more capable and robust multimodal retrieval systems[cite: 57].

![Statistical Overview of our MR²-Bench. It shows visual examples from the three meta-tasks: Multimodal Knowledge Retrieval, Visual Illustration Search, and Visual Relation Reasoning.](./figs/overview.png)

## 🏆 Mini-Leaderboard
This table shows the average nDCG@10 scores across all 12 sub-tasks. [cite_start]For full results, please refer to our paper[cite: 233].

| Model | Type | Avg. nDCG@10 |
| --- | --- | --- |
| Full Mark | - | 100 |
| **_Multimodal Embedding Models_** | | |
| Seed-1.6 | Multimodal | [cite_start]30.68 [cite: 221] |
| MM-Embed | Multimodal | [cite_start]30.23 [cite: 221] |
| VLM2Vec | Multimodal | [cite_start]23.72 [cite: 221] |
| GME | Multimodal | [cite_start]21.59 [cite: 221] |
| CLIP | Multimodal | [cite_start]18.59 [cite: 221] |
| **_Text Embedding Models (+Captions)_** | | |
| ReasonIR + Captions | Textual (Reasoning) | [cite_start]25.72 [cite: 220] |
| BGE-Reasoner + Captions | Textual (Reasoning) | [cite_start]25.35 [cite: 220] |
| Diver-Embed + Captions | Textual (Reasoning) | [cite_start]23.59 [cite: 220] |
| Qwen3 + Captions | Textual | [cite_start]20.17 [cite: 220] |
| BGE-M3 + Captions | Textual | [cite_start]18.71 [cite: 220] |


## MR²-Bench Benchmark
> Before you access our dataset, we kindly ask you to thoroughly read and understand the license outlined above. If you cannot agree to these terms, we request that you refrain from downloading our data.

The annotation file is readily accessible at our [GitHub repository](https://github.com/VectorSpaceLab/MR2-Bench). For the full dataset including images, you can access it via this [<u>🤗 HF Link</u>](https://huggingface.co/datasets/JUNJIE99/MR2-Bench).

[cite_start]MR²-Bench encompasses three meta-tasks designed to test different facets of reasoning in multimodal retrieval[cite: 41]:
1.  [cite_start]**Multimodal Knowledge Retrieval**: Requires retrieving documents where the relevance is established by reasoning over concepts that bridge the query and the document, often relying on essential visual information[cite: 92, 94].
2.  [cite_start]**Visual Illustration Search**: Involves finding an image (like a chart or visual proof) that intuitively explains or solves a problem posed in a domain-specific textual query[cite: 102, 103].
3.  [cite_start]**Visual Relation Reasoning**: Assesses vision-centric reasoning capabilities through tasks like spatial reasoning, visual puzzles, and analogies, where intent is conveyed through visual structures rather than language[cite: 202, 203].

Examples of the tasks are displayed below.

![Task Examples of our MR²-Bench.](./figs/task_example.png)

## Evaluation
[cite_start]Please refer to our [GitHub repository](https://github.com/VectorSpaceLab/MR2-Bench) for evaluation code and instructions[cite: 15].

## Hosting and Maintenance
The annotation files will be permanently retained.

If source materials (images or text) are requested to be removed by copyright holders, we will take them down from our public dataset. We will still keep the relevant annotation files and actively seek more reliable and risk-free data sources to replace them to ensure the long-term validity of the benchmark.

## Citation
If you find this repository useful, please consider giving a star ⭐ and citation:
