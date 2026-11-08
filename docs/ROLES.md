---
id: "manufacturing-ai-week4/docs/ROLES.md"
title: "Operational Roles and Multi-Agent Responsibilities"
repo: "joseki-korea/manufacturing-ai-week4"
device_scope: "all"
doc_type: "roles"
tags:
  - "roles"
  - "multi-agent"
  - "governance"
status: "DRAFT"
updated: "2026-11-08"
source_of_truth: "docs/ROLES.md"
---

# Operational Roles — manufacturing-ai-week4

본 문서는 `manufacturing-ai-week4` 프로젝트를 수행하는 멀티에이전트 협업 체계의 역할과 모델 배치를 정의합니다 (11-08 CEO 개정 규칙 반영).

## 0. 규칙 상속 체계 (Rule Inheritance: Global → Local)
- **GLOBAL**: `solucionemos-vault/rules/INDEX.md` (Rule 00, Rule 01, Rule 02, Rule 04, pointer only, never copied).
- **LOCAL**: 본 레포지토리 운영 역할 정의.
- **상속 원칙**: Local may add, never relax global.

## 1. 컨트롤 및 총괄 관제 (Control / Persona / Telegram / Main — Opus 5.5)
- **전담 주체**: Opus 5.5 (Lead Orchestrator).
- **역할 범위**: 지시 분석, 상위 거버넌스 감사, 텔레그램 창구 수발신, 최종 종합 판정 (Control / Monitoring ONLY).
- 비즈니스 코드 직접 구현 및 수정 작업은 일절 수행하지 않음 (지시 및 검토 전담).

## 2. 프로젝트 관리 (PM Session — Opus 5.5 / Claude)
- **전담 임무**: 프로젝트 계획(Plan), 작업 분류(WBS), 태스크 디스패치(Dispatch), 인수 검수(Acceptance).
- **제약**: 직접 소스코드 작성/수정/이동 절대 금지 (`No Direct Code`). 상세 가이드라인: 👉 **[docs/PM.md](PM.md)**

## 3. 작업 세션 (Work Sessions — Role-Split)
작업 세션은 역할 분담 및 파일 분할(`file-split`, no same-file writes) 원칙에 따라 전문 모델이 전담합니다:
- **Codex Terra**: 코드 작성, 파일 이동, 소스 편집 (`code / move / edit`).
- **Antigravity (AGY)**: 3자 교차 검증, 아키텍처 문서화, 브라우저 자동화 검증 (`review / docs`).
- **Claude Haiku**: 신속 탐색, 파일 정리, 린트/상태 검증 (`lookup / cleanup / verify`).
- **운영 원칙**: 우회 전용 좌석(`bypass-only seats`)으로 운영되며, 3자 상호 검증 90점 이상 통과 필수.

## 4. 세션 명명 규칙 및 컨텍스트 인수인계 (Session Naming & Handoff Policy)
- **세션 명명**: `device4-session4-model-role` (하이픈 구분, 괄호 없음).
  - 예시: `gqfk-b1fe-terra-main`, `gqfk-43d0-agy-review`, `gqfk-bbd6-terra-code`, `gqfk-71ac-haiku-verify`.
- **컨텍스트 과적 방지**: 컨텍스트 40% 과적 도달 시 세션 `/clear` 절대 금지 (`NO clear`). 후속 좌석(`successor seat v2, v3...`)으로 인수인계 기록 작성 후 승계 (`overload handoff to successor v2`).
