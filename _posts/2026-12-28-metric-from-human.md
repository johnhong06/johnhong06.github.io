---
title: "Metric from Human: Zero-shot Monocular Metric Depth Estimation via Test-time Adaptation (NeurIPS 2024)"
date: 2026-12-28 20:00:00 +0900
categories: [논문리뷰]
tags: [monocular depth estimation, metric depth, test-time adaptation, human mesh recovery]
math: true
description: "사진에 사람을 그려 넣고, 그 사람의 몸 크기를 기준으로 사용하여 relative depth를 metric depth로 바꾼다. Metric depth 정답은 한 장도 쓰지 않는다."
media_subpath: /assets/img/posts/metric-from-human/
---

**NeurIPS 2024.** [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/bd19ca8039547b339a6a37bd4df24405-Abstract-Conference.html) [Github](https://github.com/Skaldak/MfH)<br>
Yizhou Zhao, Hengwei Bian, Kaihua Chen, Pengliang Ji, Liao Qu, Shao-yu Lin, Weichen Yu, Haoran Li, Hao Chen, Jun Shen, Bhiksha Raj, Min Xu<br>
Carnegie Mellon University \| University of Wollongong<br>
NeurIPS 2024

핵심 한 줄: **사진에 사람을 그려 넣고, 그 사람의 몸 크기를 기준으로 사용하여 relative depth를 metric depth로 바꾼다.** Metric depth 정답은 한 장도 쓰지 않는다.

![Motivation and overview of Metric from Human](fig1.webp)
_출처: 원 논문 Figure 1_

Relative depth 모델은 처음 보는 사진에서도 잘 되는데, metric depth 모델은 학습 때 못 본 장면에서 크게 무너진다. 저자들은 그 원인으로 **scale에 대한 일반화가 어렵다는 점**에 주목한다. scale을 라벨 데이터로 학습하는 대신, 생성 모델이 사진에 그려 넣은 사람을 기준으로 구한다. 사진마다 scale $$s$$와 translation $$t$$ 두 값만 새로 맞추는 test-time adaptation이며, zero-shot으로 NYUv2 δ1 83.2, KITTI δ1 81.2를 얻고 ETH3D에서는 metric depth로 학습한 모델들보다 네 지표 모두 좋다.

---

## Introduction

Monocular depth estimation은 두 갈래로 나뉜다.

- **MRDE** (relative depth): scale을 빼고 앞뒤 관계만 예측한다. 카메라가 다른 데이터를 섞어 학습할 수 있어 일반화가 좋지만, 실제 몇 m인지는 모른다.
- **MMDE** (metric depth): m 단위 depth를 예측한다. 비슷한 AbsRel을 내는 데 MRDE보다 훨씬 많은 학습 데이터가 필요하고, 처음 보는 장면에 약하다.

MMDE는 MRDE에 metric scale 복원을 더한 것으로 볼 수 있다. 저자들은 둘 중 scale 복원이 어려운 쪽이라고 보고 두 가지로 확인한다.

![MMDE models under metric and relative settings](table6.webp){: w="620" }
_출처: 원 논문 Table 6_

**① Scale만 맞춰 주면 다 잘한다.** 같은 MMDE 모델의 예측을 정답에 맞춰 scale과 translation만 보정하면 (아래쪽 MRDE 행) 측정한 여섯 모델이 모두 좋아진다. 상대 깊이는 이미 맞고 scale이 틀렸다는 뜻이다.

![Metric accuracy versus similarity to training samples](fig3.webp){: w="320" }
_출처: 원 논문 Figure 3_

**② 학습 때 본 장면과 비슷할수록 잘 맞힌다.** ZoeDepth의 δ1과, 테스트 이미지가 학습 이미지와 얼마나 닮았는지 (DINOv2 cosine similarity)를 비교하면 함께 올라간다. 다만 SUN RGB-D (보라색)는 닮은 정도가 높은데도 δ1이 낮아 예외도 있다.

\[문제점1\]<br>
MMDE 모델은 &lt;이미지, metric depth&gt; 쌍으로 학습하면서 **"이런 장면은 이 정도 크기"라는 대응을 외운다**. 저자들은 이를 scene dependency라 부른다. 그래서 새로운 장면에서는 그 domain의 데이터로 다시 fine-tuning해야 할 수 있다.

\[해결책1\]<br>
**장면과 상관없이 크기를 아는 물체를 기준으로 쓴다.** 사람은 탁자, 나무, 자동차보다 크기 차이가 작아 기준으로 삼기 좋고, 사진에서 사람의 3D mesh를 m 단위로 복원하는 human mesh recovery (HMR) 모델도 이미 있다.

\[문제점2\]<br>
모든 사진에 사람이 있는 것은 아니다.

\[해결책2\]<br>
**사람을 그려 넣는다.** Generative painting 모델은 주변 배경에 맞는 크기로 물체를 그리므로, 그 안에 scale 감각이 들어 있다고 본다. 그려진 사람을 재면 이 scale 정보를 꺼낼 수 있다.

Contribution은 다음과 같다.

- MMDE의 일반화를 막는 원인이 scene dependency임을 짚고, 장면에 의존하지 않는 metric scale prior를 generative painting 모델에서 얻을 수 있음을 보인다.
- 사람을 기준으로 MRDE를 MMDE로 연결하는 test-time adaptation 방법 **Metric from Human (MfH)**을 제안한다.
- Metric depth annotation 없이 zero-shot MMDE에서 좋은 성능과 일반화를 보인다.

---

## Metric from Human

![Framework of Metric from Human](fig4.webp)
_출처: 원 논문 Figure 4_

입력은 이미지 $$\mathbf{I}$$와 camera intrinsic $$\mathbf{K}$$이다. 그리기 → 측정하기 → 맞추기 순서로 진행한다.

1. 그리기: 사진에 사람을 그려 넣은 이미지를 $$N$$장 만든다 (Stable Diffusion v2).
2. 측정하기: 그려진 사람의 3D mesh를 m 단위로 복원해, 사람 자리의 pseudo metric GT를 만든다 (HMR 2.0).
3. 맞추기: relative depth (Depth Anything)가 이 GT와 맞도록 metric head의 $$s$$, $$t$$를 구한다.

세 모델은 모두 frozen이고, **학습되는 것은 metric head뿐이다**. 이 과정을 사진 한 장마다 새로 한다.

### 1. 그리기: Generating Humans

$$
\hat{\mathbf{I}}_n = \text{paint}(\mathbf{I} \mid \mathbf{P}_n), \qquad n = 1, 2, \dots, N
$$

$$\mathbf{P}_n$$은 text prompt ("a man" 또는 "a woman")와 사람을 그릴 자리인 mask prompt이다. Mask는 높이가 이미지 전체이고 폭과 위치는 무작위인 사각형이다. 비교 실험에서는 $$N=32$$장, ablation에서는 4장을 그린다.

### 2. 측정하기: Pseudo Metric GT

HMR 2.0은 사람마다 자세와 체형을 예측해 SMPL mesh를 만든다. **SMPL은 체형이 m 단위로 정의된 인체 모델이라, 복원된 mesh도 m 단위이다.** 이 mesh를 $$\mathbf{K}$$로 이미지에 투영하면 사람 자리의 depth를 m 단위로 얻는다.

$$
\mathbf{D}_n^* = \min_k \left[ \text{erode}(\mathbf{M}_{nk} \cap \mathbf{S}_{nk}) \odot \mathbf{D}_{nk} \right]
$$

$$\mathbf{M}_{nk}$$은 $$n$$번째 이미지 속 $$k$$번째 사람의 segmentation mask, $$\mathbf{S}_{nk}$$와 $$\mathbf{D}_{nk}$$는 mesh를 투영한 실루엣과 depth이다.

쉽게 말해, segmentation과 mesh가 둘 다 사람이라고 한 자리만 남기고 경계는 조금 깎아 낸다. 사람이 겹치면 더 가까운 쪽의 depth를 쓴다.

### 3. 맞추기: Relative → Metric

**① 그림끼리 맞추기** ($$s_n, t_n$$). 같은 배경이라도 사람을 그려 넣으면 relative depth 예측이 조금 달라진다. 그래서 그림마다 $$s_n$$, $$t_n$$을 두어, 사람을 그리지 않은 영역이 원본의 relative depth $$\mathbf{D}^{\text{rel}}$$과 같아지게 맞춘다. Linear regression으로 한 번에 풀린다.

$$
\bar{\mathbf{D}}_n^{\text{rel}} = s_n \cdot \hat{\mathbf{D}}_n^{\text{rel}} + t_n, \qquad \mathcal{L}_{\text{MSE}} = \lVert (1 - \mathbf{P}_n^{\text{mask}}) \odot (\bar{\mathbf{D}}_n^{\text{rel}} - \mathbf{D}^{\text{rel}}) \rVert_2
$$

**② 실제 크기에 맞추기** ($$s, t$$). 모든 그림이 함께 쓰는 $$s$$, $$t$$ 하나씩으로 metric depth를 만들고, 사람 자리의 pseudo GT와 비교한다.

$$
\hat{\mathbf{D}}_n^{\text{m}} = s \cdot \bar{\mathbf{D}}_n^{\text{rel}} + t
$$

$$
\mathcal{L}_{\text{SI}_{\log}} = \frac{1}{HW}\sum_i \epsilon_i^2 - \frac{\lambda}{(HW)^2}\left(\sum_i \epsilon_i\right)^2, \qquad \epsilon = \log \hat{\mathbf{D}}_n^{\text{m}} - \log \mathbf{D}_n^*
$$

첫 항이 m 단위 GT와의 차이를 pixel마다 그대로 벌하므로, $$s$$와 $$t$$가 실제 크기를 배운다.

**③ 원본에 적용.** 구한 $$s$$, $$t$$를 원본의 relative depth에 적용하면 사진 전체의 metric depth가 나온다. **사람 자리에서 잰 크기가 relative depth를 타고 배경까지 퍼지는 셈이다.** Depth Anything은 depth의 역수인 disparity를 출력하므로, 실제로는 disparity에서 맞춘 뒤 역수를 취한다.

relative depth는 눈금에 숫자가 없는 자이다. 0~1이라는 숫자에 알맞은 상수를 찾아 곱하고 더해 주는 것!

![Aligning point clouds to human meshes](fig6.webp)
_출처: 원 논문 Figure 6_

3D로 보면 위 그림과 같다. 그려진 사람의 point cloud가 m 단위 mesh에 겹치도록 장면 전체를 depth 방향으로 늘린다.

---

## Results

- 자세한 실험 설정은 논문 참고

### 1. NYUv2, KITTI

Metric depth 정답을 얼마나 쓰는지 (many / few / one / zero-shot)에 따라 비교한다.

![Comparison on NYUv2 and KITTI](table1.webp){: w="590" }
_출처: 원 논문 Table 1_

**Metric depth 정답을 적게 쓰거나 안 쓴 모델 중에서 가장 좋지만, 많이 학습한 모델에는 못 미친다.**

- 결국 일반 이미지로도 스케일을 맞출 수 있음을 보인 것이다.

### 2. Zero-shot evaluation

DIODE Indoor, iBims-1, ETH3D에서 many-shot 모델과 비교한다.

![Comparison with many-shot methods](table2.webp)
_출처: 원 논문 Table 2_

**실내외가 섞인 ETH3D에서는 네 지표 모두 1위이고, 나머지 둘에서는 δ1 기준으로 중간 정도이다.** 다른 모델은 학습한 in-domain 영역에서만 특화된 모습을 확인할 수 있다.

- ETH3D δ1은 MfH 47.1, UniDepth-C 43.3, UniDepth-V 27.2이다. UniDepth-V는 DIODE Indoor에서 79.8로 1위지만 iBims-1에서는 23.4로 떨어진다.
- 저자들은 같은 Depth Anything을 쓸 때 test-time adaptation이 domain별 fine-tuning보다 대체로 낫다고 말한다. 다만 **iBims-1에서는 NYUv2로 fine-tuning한 Depth Anything-N이 네 지표 모두 앞선다** (δ1 71.3 vs 67.7).

### 3. Ablation: MRDE 모델과 맞추는 대상

MRDE 모델을 바꾸고, $$s$$, $$t$$를 그려진 사람 (painted)에 맞출 때와 실제 정답 (true)에 맞출 때를 비교한다. True는 이 방법이 낼 수 있는 상한에 가깝다.

![Ablation on MRDE models and optimization targets](table3.webp){: w="410" }
_출처: 원 논문 Table 3_

**Depth Anything을 disparity에서 맞출 때 가장 좋고, 상한까지는 아직 차이가 크다.**

- Depth Anything의 δ1은 true disparity 97.9, painted disparity 66.8이다 ($$N=4$$). $$s$$, $$t$$ 두 값만으로도 충분히 맞출 수 있으니, 남은 오차는 주로 그려진 사람으로 크기를 재는 데서 나온다 (개인 해석).

### 4. Ablation: 어떤 값을 맞추는가

![Ablation on optimization parameters](table4.webp){: w="390" }
_출처: 원 논문 Table 4_

**Scale** $$s$$**가 가장 중요하고, 그림끼리 맞추는** $$s_n, t_n$$**도 필요하다.**

- Painted disparity 기준 δ1은 모두 맞출 때 66.8, $$s_n, t_n$$을 빼면 58.6, $$t$$를 빼면 29.6, $$s$$를 빼면 0.30이다.

### 5. Ablation: 그리는 장수

![Ablation on the number of painted images](fig5.webp){: w="520" }
_출처: 원 논문 Figure 5_

**많이 그릴수록 정확하고 안정적이지만, 시간도 장수에 비례해 늘어난다.**

- NYUv2 δ1은 4장에서 66.8, 32장에서 83.2이다. 32장이면 A100에서 사진 한 장에 약 5분이 걸린다 (그래프에서 읽은 값).

### 6. 실패 사례

왼쪽부터 원본, 사람을 그린 이미지, 복원한 mesh, 사람 mask, pseudo GT이다.

![Failure cases of pseudo ground truth generation](fig10a.webp){: w="560" }
_출처: 원 논문 Figure 10 (실패 사례 부분)_

**그림이나 mesh가 틀리면 기준 자체가 틀린다.**

- 위에서부터 사람이 아닌 물체에 사람 모습이 섞인 경우, 장면에 맞지 않는 크기로 사람을 그린 경우, 복원한 mesh가 서로 파고든 경우이다. 저자들은 여러 장을 그리면 이런 outlier의 영향이 줄어든다고 설명한다.

---

## Conclusion

본 논문은 metric depth annotation 없이 처음 보는 사진의 metric depth를 구하는 MfH를 제안했다.

(1) Metric depth가 일반화되지 않는 원인은 scale을 학습 장면에 기대어 맞히는 **scene dependency**이다.

(2) 사람을 그려 넣고 재면, **장면에 의존하지 않는 scale**을 얻을 수 있다.

(3) 일반화가 좋은 relative depth에 이 scale을 붙이면 zero-shot metric depth가 된다.

저자들이 밝힌 한계는 두 가지이다.

- **사람이 있을 수 있는 장면이어야 한다.** Close-up 사진처럼 사람을 그리기 어려운 장면에는 맞지 않아, 사람이 아닌 물체도 기준으로 쓰는 것이 다음 과제이다.
- **Relative depth가 실제 depth와 scale, translation만 다르다고 가정한다.** Relative depth 자체가 틀린 부분은 $$s$$, $$t$$로 고칠 수 없다.
