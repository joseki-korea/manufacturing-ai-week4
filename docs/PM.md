---
id: "manufacturing-ai-week4/docs/PM.md"
title: "Project Management and Coordination Guidelines"
repo: "joseki-korea/manufacturing-ai-week4"
device_scope: "all"
doc_type: "roles"
tags:
  - "pm"
  - "coordination"
  - "governance"
status: "DRAFT"
updated: "2026-11-08"
source_of_truth: "docs/PM.md"
---

# Project Management Guidelines — manufacturing-ai-week4

## 0. 규칙 상속 체계 (Rule Inheritance: Global → Local)
- **GLOBAL**: `solucionemos-vault/rules/INDEX.md` (정본, pointer only, never copied) 및 Rule 00, Rule 01, Rule 02, Rule 04를 최상위 정본으로 상속합니다.
- **LOCAL**: 본 프로젝트 매니지먼트 가이드라인.
- **상속 원칙**: Local may add, never relax global.

## 1. PM 세션 정의 및 목적 (PM Session Definition)
프로젝트 매니지먼트(PM) 세션은 프로젝트 전체의 계획(Plan), 작업 분류(WBS), 태스크 디스패치(Dispatch), 인수 검수(Acceptance)를 전담하는 오케스트레이션 세션입니다.

## 2. 주요 책임 (Responsibilities)
1. **Plan (기획)**: 비즈니스 요구사항 분석, 마일스톤 및 릴리즈 로드맵 수립.
2. **WBS (작업 분류 체계)**: 요구사항을 작업 세션 단위로 명확히 분할 및 정의.
3. **Dispatch (작업 배정)**: 모델 배치 원칙에 따라 Codex Terra, Antigravity, Claude Haiku에 업무 분장.
4. **Acceptance (인수 검수)**: 3자 상호 검증(Strict Mode 90점 이상), 빌드/테스트 증빙 확인 및 최종 승인 판정.

## 3. 권한 경계 및 제약 (Boundary & Limits)
- **직접 코드 수정 전면 금지 (No Direct Code)**: PM 세션은 비즈니스 소스코드를 직접 작성·수정·이동하지 않음 (기획 및 검수 전담).
- 코드 변경 작업은 반드시 작업 세션(Codex Terra, Antigravity, Claude Haiku)에 위임.

## 4. 운영 규칙 및 인수인계
- **세션 명명**: `device4-session4-opus-pm` 형식 준수.
- **인수인계**: 과적 시 세션 `/clear` 없이 후속 PM 세션(`v2`)으로 핸드오프 기록 작성 후 승계 (`overload handoff to successor v2, NO clear`).
