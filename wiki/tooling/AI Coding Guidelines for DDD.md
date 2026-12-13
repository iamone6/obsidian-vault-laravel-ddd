---
title: AI Coding Guidelines for DDD
category: tooling
tags: [ai-coding, claude-code, guidelines, agent-skills, deptrac, martin-joo, ddd]
related: [[Laravel Boost]], [[Static Analysis]], [[Directory Structure]], [[Action Pattern]], [[Design Philosophy]], [[CI-CD Pipeline]]
---

# AI Coding Guidelines for DDD

Martin Joo 스타일 DDD 원칙을 AI 코딩 에이전트(Claude Code 등)가 코드를 짤 때 실제로 따르게 만드는 방법 — "항상 읽는 짧은 규칙 + 필요할 때 꺼내는 상세 스킬 + 기계적 강제"의 3층 구조.

## 핵심 개념

에이전트에게 원칙을 "알려주는 것"과 "지키게 하는 것"은 다르다. LLM은 가이드라인을 대체로 따르지만 가끔 놓치므로, 검증 가능한 규칙은 정적 분석으로 내려야 한다.

| 층 | 위치 | 로드 시점 | 담을 내용 |
|---|---|---|---|
| **1. 가이드라인** | `CLAUDE.md` / `AGENTS.md`, 또는 Boost의 `.ai/guidelines/*.md` | 매 세션 항상 | 모든 작업에 적용되는 구조 규칙 (100줄 이내) |
| **2. 스킬** | `.claude/skills/`, 또는 Boost의 `.ai/skills/{name}/SKILL.md` | 관련 작업 시에만 | 패턴별 상세 규칙과 코드 예제 |
| **3. 강제** | Deptrac / Larastan — 에이전트 훅 + CI | 파일 수정마다 / PR마다 | 레이어 참조 규칙 위반 시 실패 |

1·2층은 **부탁**, 3층은 **강제**다. 어느 층에 둘지는 [[Laravel Boost]]의 기준을 따른다: "이 규칙이 모든 작업에 적용되나?" → YES면 가이드라인, NO면 스킬.

## Laravel 구현

### 1층 — 가이드라인 (Martin Joo 2단 구조 기준)

[[Directory Structure]]의 Martin Joo 2단 구조를 전제로 한 예시. 프로젝트가 BC별 4레이어 구조라면 폴더 규칙만 바꾼다.

```markdown
<!-- .ai/guidelines/architecture.md (Boost) 또는 CLAUDE.md -->
## 아키텍처 (Martin Joo 스타일 DDD)

### 폴더
- 비즈니스 코드는 `Domain/{Feature}/` 아래에만 둔다. Http/Controllers는 Domain에 두지 않는다.
- 환경 의존 코드(Controller, Console Command, Job)는 `app/`에 둔다.
- 하위 폴더: Models, Actions, Services, DataTransferObjects, ViewModels, Builders, Collections, ValueObjects
- 여러 Feature가 공유하는 VO는 `Domain/Shared/ValueObjects/`.

### 클래스 역할
- Controller/Command/Job은 얇게: 입력 → Action 호출 → 응답. 로직 금지.
- 유스케이스 하나 = Action 하나. 호출 방식은 `static execute()`로 통일한다.
- 저장·이벤트 디스패치를 하면 Actions/, 순수 계산만 하면 Services/.
- 레이어 간 데이터는 배열이 아니라 DTO(laravel-data)로 전달한다.
- 화면별 조회 데이터는 ViewModel로. Controller에서 쿼리를 조립하지 않는다.
- 모델 쿼리 스코프는 Custom Query Builder, 컬렉션 집계는 Custom Collection에.

### 이름
- 클래스·메서드명은 비즈니스 용어로. `processData()`, `handleRecord()` 같은 기술 용어 금지.
```

가이드라인에 들어갈 규칙의 출처:

| 규칙 | 근거 페이지 |
|---|---|
| Domain/ vs app/ 분리, 하위 폴더 구성 | [[Directory Structure]] |
| 얇은 Controller/Command/Job, Action 스타일 통일 | [[Action Pattern]] |
| Actions vs Services 판단 기준 | [[Domain Service]] |
| DTO로 데이터 전달 | [[DTO]], [[Laravel Data]] |
| ViewModel, Query Builder, Custom Collection | [[ViewModel]], [[Custom Query Builder]], [[Custom Collection]] |
| 비즈니스 용어 네이밍 | [[Design Philosophy]], [[Ubiquitous Language]] |

### 2층 — 스킬 (패턴별 상세)

패턴마다 스킬 하나씩: `ddd-dto`, `ddd-viewmodel`, `ddd-value-object`, `ddd-query-builder` 등. 이 위키의 각 패턴 페이지가 그대로 스킬의 원재료가 된다.

```markdown
<!-- .ai/skills/ddd-dto/SKILL.md -->
---
name: ddd-dto
description: DTO, DataTransferObject, laravel-data, Request→Action 데이터 전달 코드를 작성하거나 수정할 때 사용.
---
# DTO 작성 규칙
- Spatie\LaravelData\Data를 상속한다. FormRequest 대신 Attribute 검증을 쓴다.
- DTO는 ID를 가질 수 있다. ID가 없고 불변인 값이면 ValueObject로 만든다.
- (코드 예제…)
```

`description`이 모호하면("DTO 관련 스킬") 필요할 때 활성화되지 않는다 — 트리거가 될 작업명과 도메인 용어를 명시한다.

### 3층 — Deptrac으로 강제

[[Static Analysis]]의 deptrac 규칙을 그대로 사용한다.

```yaml
# deptrac.yaml
ruleset:
  Controller:  [Action, ViewModel, Model, DTO, ValueObject]
  Action:      [Event, Model, DTO, Builder, ValueObject]
  Model:       [Builder, Model, DTO, ValueObject]   # Model이 Job/외부 API를 참조하면 실패
  DTO:         [Model]
  ValueObject: [ValueObject]
```

Claude Code의 `PostToolUse` 훅에 연결하면, 에이전트가 파일을 수정할 때마다 위반이 즉시 피드백된다. 훅이 exit code 2로 끝나면 stderr가 에이전트에게 전달되어 스스로 수정한다.

```json
// .claude/settings.json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "./vendor/bin/deptrac analyse --no-progress >&2 || exit 2"
      }]
    }]
  }
}
```

같은 검사를 [[CI-CD Pipeline]]에도 넣어 이중으로 막는다 — 훅은 에이전트 작업 중 빠른 피드백, CI는 사람이 쓴 코드까지 포함한 최종 관문이다. 프로젝트가 커서 매 수정마다 전체 분석이 느리다면 훅은 Larastan 대신 deptrac만, 또는 `Stop` 훅(턴 종료 시 1회)으로 옮긴다.

### 운영 — "싹부터 자르기"

[[Laravel Boost]]의 Jeffrey Way 워크플로를 그대로 적용한다: 에이전트가 규칙을 어기면 코드만 고치지 말고 **가이드라인에 한 줄을 추가해 패턴을 막는다.** 3층으로 잡을 수 있는 위반이라면 deptrac 규칙으로 내리는 것이 더 확실하다.

```
에이전트 실수 → 수정 → 검증 가능한가?
                        ├─ YES → deptrac/larastan 규칙 추가 (3층)
                        └─ NO  → 가이드라인 한 줄 추가 (1층), 길어지면 스킬로 (2층)
```

## 주의사항 / 안티패턴

- **책 전체를 CLAUDE.md에 붓기**: 컨텍스트만 비대해지고 핵심 규칙이 묻힌다. 100줄이 넘으면 스킬로 분리한다.
- **"패턴을 위한 패턴" 지시**: "모든 곳에 VO/Repository를 써라"는 [[Design Philosophy]]가 경고하는 안티패턴이다. 프로젝트가 선택한 DDD 깊이를 명시한다 — LCA API처럼 Repository·VO를 의도적으로 생략했다면 **생략했다는 사실 자체를 가이드라인에 적어야** 에이전트가 멋대로 추가하지 않는다.
- **선택지를 열어두기**: Action 호출 방식(정적/인스턴스/invokable)처럼 "정답 없는" 선택은 하나로 고정해 적는다. 열어두면 에이전트가 파일마다 스타일을 바꿔 원칙 2(일관성)를 깬다.
- **Boost 자동 생성 파일에 팀 규칙 쓰기**: `CLAUDE.md`/`AGENTS.md`는 `boost:install`이 재생성한다. 팀 규칙은 `.ai/guidelines/`에 쓰고 커밋한다.
- **구조 규칙을 가이드라인에만 두기**: 언젠가 깨진다. 검증 가능한 규칙은 반드시 3층으로 내린다.

## 참고

- [[Laravel Boost]] — Guidelines/Skills/MCP 3기둥, `.ai/` 커밋 규칙, "싹부터 자르기" 워크플로
- [[Static Analysis]] — deptrac 레이어 규칙과 Larastan 레벨 선택
- [[Directory Structure]] — 가이드라인이 전제하는 폴더 구조와 구조 선택 기준
- [[Action Pattern]] — Action 스타일 통일, 얇은 Command/Job
- [[Design Philosophy]] — 언어 우선, 패턴은 가이드라인
- [[CI-CD Pipeline]] — 같은 검사를 파이프라인에 통합
- 출처: 위키 기존 페이지 종합(Martin Joo 『Domain-Driven Design with Laravel』, Static Analysis And CI/CD Pipelines, Laravel Boost 문서). **Claude Code 훅(`PostToolUse`/`Stop`, exit code 2) 설정은 원본 소스 없이 Claude Code 동작 지식을 바탕으로 추가한 내용**이므로 공식 문서(code.claude.com/docs)로 확인 권장.
