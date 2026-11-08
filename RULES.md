---
id: "manufacturing-ai-week4/RULES.md"
title: "Repository Global Rules Pointer"
repo: "joseki-korea/manufacturing-ai-week4"
device_scope: "all"
doc_type: "rules"
tags:
  - "rules"
  - "pointer"
status: "DRAFT"
updated: "2026-11-07"
source_of_truth: "docs/RULES.md"
---
# Repository Global Rules — manufacturing-ai-week4

## 0. 규칙 상속 체계 (Rule Inheritance: Global → Local)
- **GLOBAL**: `solucionemos-vault/rules/INDEX.md` (정본, pointer only, never copied) 및 Rule 00/01/02/04를 최상위 정본으로 상속합니다.
- **LOCAL**: 레포 전역 규칙 및 `docs/RULES.md` 상세 수칙.
- **상속 원칙**: Local may add, never relax global.


본 문서는 `manufacturing-ai-week4` 레포지토리 전역에서 준수해야 할 개발 및 세션 운영 규칙 포인터입니다.

## 1. 핵심 전역 규칙 요약
1. **기획 우선 및 설계 검토 통과 원칙**: 사전 승인 없는 임의 파일 이동(`git mv`) 및 파괴적 변경 절대 금지.
2. **세션 위생 및 30% 핸드오프**: 컨텍스트 과적 시 /clear 없이 후속 좌석(v2)으로 handoff 인수인계 (overload handoff to successor v2, NO clear).
3. **비밀정보 보호 (Zero Secret Leaks)**: API 키, 토큰, 환경변수(`.env`) 커밋 전면 차단.
4. **엄격한 3자 검토 게이트**: 변경 사항은 상호 검증 및 테스트 검증(90점 이상) 후 반영.

## 2. 정본 문서 안내
전체 세부 규칙 및 행동 지침은 아래 정본 문서를 참고하십시오:
👉 **[docs/RULES.md](docs/RULES.md)**


## 핸드오프 절차 (멀티에이전트, 2026-11-08)

1. 작업을 다른 세션에 넘길 때 `docs/agents/handoffs/active/`에 `TEMPLATE.md` 양식으로 파일을 만든다. 이름은 `YYYYMMDD-HHMM-<from>-to-<to>-<topic>.md`.
2. 받은 쪽은 파일을 읽고 `ACK: <역할> <시각>` 한 줄만 덧붙인다. 기존 줄은 고치지 않는다(append-only).
3. 끝나면 `archive/`로 옮긴다. 정리는 janitor, 감시는 watchdog 역할이 맡는다.
4. 자세한 규칙: [핸드오프 규칙](docs/agents/handoffs/README.md) · [janitor](docs/agents/ROLE-janitor.md) · [watchdog](docs/agents/ROLE-watchdog.md) · [훅 목록](docs/agents/HOOKS.md)
