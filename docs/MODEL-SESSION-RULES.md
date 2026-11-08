---
id: "manufacturing-ai-week4/docs/MODEL-SESSION-RULES.md"
title: "Model Session Rules and Operational Governance"
repo: "joseki-korea/manufacturing-ai-week4"
device_scope: "all"
doc_type: "rules"
tags:
  - "rules"
  - "model-sessions"
  - "governance"
status: "DRAFT"
updated: "2026-11-08"
source_of_truth: "docs/MODEL-SESSION-RULES.md"
---

# Model Session Rules — manufacturing-ai-week4

## 0. 규칙 상속 체계 (Rule Inheritance: Global → Local)
- **GLOBAL**: `solucionemos-vault/rules/INDEX.md` (정본, pointer only, never copied) 및 Rule 00 (단말 간 동기화/충돌 방지), Rule 01 (보고/커뮤니케이션), Rule 02 (보안/키 복사 금지), Rule 04 (실행 결과/증빙 제시)를 최상위 정본으로 상속합니다.
- **LOCAL**: 본 문서 및 하위 레포지토리 전용 모델 세션 규칙.
- **상속 원칙**: 로컬 규칙은 글로벌 정본을 구체화하거나 추가할 수 있으나, 글로벌 규칙을 완화·무효화·우회할 수 없습니다 (Local may add, never relax global).

## 1. 모델 배치 및 역할 분담 (Model Placement & Allocation)
- **Control / Persona / Telegram / Main**: Opus 5.5 (지시 분석, 작업 총괄, 아키텍처 감독, 최종 품질 게이트 판정).
- **PM Session**: Opus 5.5 / Claude (Plan, WBS, Dispatch, Acceptance 전담; 직접 코드 수정 절대 금지).
- **Work Sessions**:
  - **Codex Terra**: 코드 작성, 파일 이동, 소스 편집 (`code / move / edit`).
  - **Antigravity**: 3자 교차 검증, 아키텍처 문서화, 브라우저 검증 (`review / docs`).
  - **Claude Haiku**: 신속 탐색, 파일 정리, 상태 검증 (`lookup / cleanup / verify`).

## 2. 파일 분할 및 동시 편집 방지 (File-Split Policy)
- 동일 파일에 대해 복수 에이전트 동시 수정 금지 (`no same-file writes`).
- 작업 단위별로 명확한 파일 분할(File-split)을 수행하여 충돌을 사전 차단.

## 3. 세션 명명 규칙 (Session Naming Convention — 11-08 Correction)
- **형식**: `device4-session4-model-role` (하이픈 구분, 괄호 없음).
- **구성 요소**:
  - `device4`: 단말 태그 4자리 (예: `gqfk`, `nwkw`, `hl95`, `56qp`).
  - `session4`: 세션 해시 4자리.
  - `model`: 모델 식별자 (`opus`, `terra`, `agy`, `haiku`).
  - `role`: 역할 식별자 (`main`, `pm`, `code`, `review`, `verify`, `lookup`).
- **명명 예시**: `gqfk-b1fe-opus-main`, `gqfk-43d0-agy-review`, `gqfk-bbd6-terra-code`, `gqfk-71ac-haiku-verify`.

## 4. 컨텍스트 과적 및 후속 세션 승계 (Context Overload & Successor Handoff — 11-08 Correction)
- 단일 세션에서 컨텍스트 과적(소비량 증가) 도달 시 세션 `/clear` 금지 (`NO clear`).
- 인수인계 기록을 `handoffs/`에 정형화하여 작성하고 후속 좌석(`successor seat v2, v3...`)으로 작업 승계 (`overload handoff to successor v2`).

## 5. 좌석 운영 원칙 (Seat Operating Policy)
- 모든 작업 좌석은 우회 전용 좌석(`bypass-only seats`)으로 운영.
