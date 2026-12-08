# CMA-G: Group-Guided Cross-Modal Alignment with Few or No Annotated Pairs

**Code will be released soon.**

## Abstract

Cross-modal alignment (CMA) uses annotated pairs of samples across modalities to align representations, but it can also make use of correspondences between groups of samples even when few or no pairs are provided. In radiology, for example, image headers and report headings can identify both the imaging technique and the anatomy. These records can tell us which images and reports concern chest CT exams, even if individual scan-report matches are not available. The training objectives of CLIP and recent few-pair alignment methods ignore such group correspondences. We introduce CMA|G, which matches representation distributions using sliced Wasserstein distance (SWD) with group information, when available. When unavailable, CMA|G can infer groups and use annotated pairs to guide how groups are formed and matched. On COCO, CMA|G outperforms baselines at every selected-pair budget tested. Our findings show that, when few pairs are available, group information can dramatically improve performance. With the same 10 supplied pairs on Flickr30k, switching from global SWD to grouped SWD on provided groups raises mean bidirectional Recall@5 from 4.54% to 72.53%. On COCO, CMA|G infers groups from 30 selected pairs and outperforms the strongest baseline at that budget by 11.9 points (39.5% vs. 27.6%).

## Overview

![Cross-modal alignment with pairs and groups](assets/figure1.png)

**Figure 1. Cross-modal alignment with pairs and groups.** (a) CMA maps images and reports into a shared space Z where matching samples should be close. (b) In fully paired training (CLIP, BLIP), every sample has an annotated counterpart (blue lines, P). (c) With few or no annotated pairs (rows), we may still know which samples belong to groups (G) and which groups correspond across modalities (C). Our method, CMA|G, can match distributions within corresponding groups or globally. From left to right, group information is not provided, partially provided, or fully provided. Each cell reports the gain achieved by CMA|G on COCO in mean bidirectional Recall@5, in percentage points (pp), over SUE and SOTAlign with |P| = 100 annotated pairs (top row) or over random retrieval with zero annotated pairs (bottom row).
