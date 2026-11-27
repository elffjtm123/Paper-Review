---
id: act
short: "ACT (ALOHA)"
title: "Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware"
year: 2023
venue: "Stanford / Berkeley / Meta · RSS 2023 (arXiv 2304.13705)"
category: "Robot Control"
tags: ["Action Chunking", "CVAE", "Temporal Ensemble", "Bimanual", "ALOHA"]
pdf: "논문/VLA/ACT.pdf"
predecessors: ["vae", "transformer"]
successors: ["openvla-oft", "pi-0"]
---

## 한 줄 요약
2만 달러 이하 양팔 원격조작 장비(ALOHA, 50Hz)와 Action Chunking + CVAE + Temporal Ensembling 정책(ACT)으로, 시연 50개(약 10분)만으로 컵 뚜껑 열기·배터리 끼우기 같은 정밀 양팔 조작을 80~90% 성공시킨 모방학습 논문.

## 핵심 메커니즘
- Action Chunking: 매 스텝 1개가 아니라 다음 k개 행동을 한 번에 예측해 결정 횟수(유효 horizon)를 1/k로 줄이고 누적 오차와 시연의 멈춤 같은 비-마르코프 행동을 완화(k=1에서 1% → k=100에서 44%, 너무 크면 개루프에 가까워져 다시 하락).
- CVAE: 학습 때만 쓰는 인코더가 (관절 위치 + 정답 행동 시퀀스)로 스타일 변수 z를 만들고, 디코더(=정책, ResNet18 + Transformer, 약 80M)가 이미지 4장 + 관절 + z로 k개 행동을 L1 손실로 복원. 테스트 때는 인코더를 버리고 z = 0(사전분포 평균)으로 결정적으로 디코딩.
- Temporal Ensembling: 청크를 k스텝마다 끊어 실행하지 않고 매 스텝 질의해, 같은 시점에 겹친 여러 예측을 w_i = exp(−m·i)(i=0이 가장 오래된 예측)로 가중 평균해 부드럽게 실행. 추가 학습 비용 없이 추론 계산만 늘어남.

## 기존 대비 차이
스텝별 BC(BC-ConvMLP)나 이산 행동 토큰을 쓰는 BeT·RT-1, 검색 기반 VINN이 첫 단계 이후 거의 진전하지 못한 정밀 과제에서, ACT는 연속 행동 청크를 직접 예측해 Slide Ziploc 88%·Slot Battery 96%를 달성. CVAE를 빼면 사람 시연에서 성공률이 35.3% → 2%로 무너지고(스크립트 시연에서는 차이 없음), 원격조작을 5Hz로 낮추면 작업 시간이 62% 늘어 고주파 제어의 필요성도 보임.

## 한계 & 연결
- 과제마다 따로 학습하는 단일 태스크 모방학습이라 언어 지시·다중 작업 일반화가 없고, 저대비·작은 물체(Thread Velcro 20%)나 셔츠 단추 끼우기처럼 더 정밀한 작업은 여전히 실패.
- 연결: Action Chunking은 OpenVLA-OFT(병렬 디코딩 + 청크)와 π0(50스텝 청크를 Flow Matching으로 생성)의 핵심 부품으로 계승. CVAE의 z는 VAE, 정책 구조는 Transformer(인코더-디코더) 위에 있음.
