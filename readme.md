# CCTV Vehicle Detection with LESPS
*Weakly-Supervised Multi-Class Segmentation Using Point Annotations*

---

## Motivation / แรงบันดาลใจ
- CCTV footage is abundant but **annotation is expensive**
- Full pixel-level masks take too much time
- Goal: **Reduce annotation cost while maintaining high performance**

---

## Problem Statement / ปัญหาที่ต้องแก้
- Full annotation for vehicle segmentation → **high cost, not scalable**
- How to train an accurate detector/segmenter with minimal annotation?

---

## Proposed Idea / แนวคิด
- Use **LESPS** + **point annotations** (centroids)
- Evolve points → **pseudo boxes/masks** automatically
- Train multi-class vehicle detector/segmenter
- Major benefit: **Reduce annotation time 70–90%**

---

## Method / วิธีทำ
1. Collect AIT CCTV footage  
2. Annotate points (vehicle centroids)  
3. Generate pseudo masks/boxes via LESPS  
4. Train segmentation/detection model  
5. Evaluate performance (accuracy, IoU, cost saving)

---

## Expected Results / ผลลัพธ์
- Accurate multi-class vehicle masks from point annotations
- Annotation cost/time drastically reduced
- Practical for traffic monitoring and smart city applications

---

## Timeline / ระยะเวลา 6 สัปดาห์
| Week | Task |
|------|------|
| 1    | Literature review + dataset prep |
| 2    | Point annotation + LESPS implementation |
| 3    | Baseline training + LESPS training |
| 4    | Evaluation + baseline comparison |
| 5    | Optimization + demo (real-time test) |
| 6    | Result summary + report + presentation |

---

## Closing / สรุป
- Key Message: **Reduce annotation cost while keeping high accuracy**
- Contribution: Practical, cost-effective weakly supervised vehicle detection for CCTV
