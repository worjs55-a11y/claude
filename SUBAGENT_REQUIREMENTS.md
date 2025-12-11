# Subagent 사용 요구사항 가이드

Claude Code에서 Subagent를 효과적으로 사용하기 위한 완벽한 가이드

## 📋 목차

1. [Subagent란?](#subagent란)
2. [언제 사용해야 하나?](#언제-사용해야-하나)
3. [사용 가능한 Subagent 유형](#사용-가능한-subagent-유형)
4. [사용 요구사항](#사용-요구사항)
5. [Best Practices](#best-practices)
6. [예제](#예제)
7. [Common Patterns](#common-patterns)
8. [문제 해결](#문제-해결)

---

## Subagent란?

Subagent는 특정 작업을 자율적으로 수행하는 전문화된 하위 프로세스입니다. 메인 세션에서 복잡한 작업을 독립적인 하위 에이전트에게 위임하여 효율적으로 처리할 수 있습니다.

### 주요 특징

- ✅ **자율성**: 독립적으로 작업 수행
- ✅ **전문화**: 특정 작업에 최적화
- ✅ **병렬 처리**: 여러 subagent 동시 실행 가능
- ✅ **컨텍스트 보존**: 작업 컨텍스트 유지
- ✅ **재개 가능**: 이전 작업에서 재시작 가능

---

## 언제 사용해야 하나?

### ✅ Subagent를 사용해야 하는 경우

1. **복잡한 다단계 작업**
   - 여러 파일을 검색하고 분석해야 할 때
   - 코드베이스 전체를 탐색해야 할 때
   - 반복적인 검색/분석이 필요할 때

2. **전문화된 작업**
   - 보안 취약점 분석
   - 코드 아키텍처 설계
   - 코드베이스 탐색 및 이해

3. **시간이 오래 걸리는 작업**
   - 대규모 코드베이스 분석
   - 여러 파일에 걸친 패턴 검색
   - 복잡한 리팩토링 계획 수립

4. **병렬 처리가 필요한 작업**
   - 여러 모듈 동시 분석
   - 다중 보안 취약점 검증
   - 여러 기능 동시 구현 계획

### ❌ Subagent를 사용하지 말아야 하는 경우

1. **단순 작업**
   - 특정 파일 읽기 → Read 도구 사용
   - 특정 클래스 찾기 → Glob 도구 사용
   - 2-3개 파일 내 검색 → Read 도구 사용

2. **명확한 위치를 아는 작업**
   - 정확한 파일 경로를 아는 경우
   - 특정 함수/클래스 정의 찾기

3. **즉각적인 응답이 필요한 작업**
   - 간단한 질문
   - 빠른 코드 수정

---

## 사용 가능한 Subagent 유형

### 1. **general-purpose**

**용도**: 복잡한 질문 연구, 코드 검색, 다단계 작업

**도구 접근**: 모든 도구 (*)

**사용 시기**:
- 키워드나 파일을 찾을 때 첫 시도에서 찾지 못할 가능성이 높은 경우
- 여러 라운드의 검색이 필요한 복잡한 작업
- 코드베이스에 대한 깊은 이해가 필요한 경우

**예제**:
```typescript
await Task({
  subagent_type: "general-purpose",
  description: "Find authentication implementation",
  prompt: "코드베이스에서 인증 관련 구현을 모두 찾아서 분석해줘. JWT, 세션, OAuth 등 모든 인증 메커니즘을 확인하고 보안 취약점도 검토해줘."
});
```

### 2. **Explore**

**용도**: 코드베이스 빠른 탐색

**도구 접근**: 모든 도구

**사용 시기**:
- 파일을 패턴으로 찾을 때 (예: "src/components/**/*.tsx")
- 키워드로 코드 검색 (예: "API endpoints")
- 코드베이스에 대한 질문 (예: "how do API endpoints work?")

**Thoroughness 레벨**:
- `"quick"`: 기본 검색
- `"medium"`: 적당한 탐색
- `"very thorough"`: 포괄적 분석

**예제**:
```typescript
await Task({
  subagent_type: "Explore",
  description: "Explore error handling",
  prompt: "클라이언트에서 발생한 에러가 어디서 처리되는지 찾아줘. Thoroughness: medium"
});
```

### 3. **Plan**

**용도**: 구현 전략 설계

**도구 접근**: 모든 도구

**사용 시기**:
- 태스크의 구현 전략을 계획할 때
- 단계별 구현 계획이 필요할 때
- 아키텍처 트레이드오프 고려가 필요할 때

**반환 내용**:
- 단계별 계획
- 중요 파일 식별
- 아키텍처 고려사항

**예제**:
```typescript
await Task({
  subagent_type: "Plan",
  description: "Plan user authentication feature",
  prompt: "사용자 인증 기능을 구현하기 위한 상세 계획을 수립해줘. JWT 토큰 기반 인증을 사용하고, 리프레시 토큰도 구현해야 해."
});
```

### 4. **claude-code-guide**

**용도**: Claude Code 사용법 및 문서 참조

**도구 접근**: Glob, Grep, Read, WebFetch, WebSearch

**사용 시기**:
- Claude Code 기능에 대한 질문
- Hooks, slash commands, MCP servers 사용법
- Claude Agent SDK 사용법
- Claude API (Anthropic API) 사용법

**중요**: 이미 실행 중인 claude-code-guide 에이전트가 있으면 `resume` 파라미터로 재개

**예제**:
```typescript
await Task({
  subagent_type: "claude-code-guide",
  description: "Learn about MCP servers",
  prompt: "MCP 서버를 어떻게 설정하고 사용하는지 알려줘"
});
```

### 5. **Custom Agents**

프로젝트의 `.claude/agents/` 디렉토리에 정의된 커스텀 에이전트

**예제**:
- `debugger`: 체계적 디버깅
- `security-reviewer`: 보안 검토
- `test-writer`: 테스트 작성

---

## 사용 요구사항

### 1. 필수 파라미터

```typescript
{
  subagent_type: string,  // 에이전트 유형 (필수)
  description: string,     // 짧은 설명 (3-5 단어, 필수)
  prompt: string          // 작업 내용 (필수)
}
```

### 2. 선택 파라미터

```typescript
{
  model?: "sonnet" | "opus" | "haiku",  // 모델 선택
  run_in_background?: boolean,           // 백그라운드 실행
  resume?: string                        // 이전 에이전트 ID로 재개
}
```

### 3. Description 작성 규칙

**Good ✅**:
- "Find authentication logic"
- "Analyze error handling"
- "Plan feature implementation"
- "Search API endpoints"

**Bad ❌**:
- "Find all the authentication logic in the codebase and analyze it thoroughly"
- "Search"
- "Task"

### 4. Prompt 작성 규칙

#### 명확하고 구체적으로
```typescript
// Good ✅
prompt: "코드베이스에서 모든 API 엔드포인트를 찾아서 다음을 분석해줘:
1. 엔드포인트 경로와 HTTP 메서드
2. 인증/권한 체크 여부
3. 입력 검증 방법
4. 에러 핸들링 방식"

// Bad ❌
prompt: "API 관련 코드 찾아줘"
```

#### 기대 결과 명시
```typescript
// Good ✅
prompt: "React 컴포넌트에서 useState 사용 패턴을 찾아서 다음 형식으로 정리해줘:
- 파일 경로:라인 번호
- 상태 변수명과 초기값
- 사용 목적"

// Bad ❌
prompt: "useState 찾아줘"
```

#### 제약사항 포함
```typescript
// Good ✅
prompt: "보안 취약점을 찾되, SQL Injection, XSS, CSRF에 집중해줘.
테스트 파일은 제외하고 실제 프로덕션 코드만 확인해."

// Bad ❌
prompt: "보안 문제 찾아줘"
```

---

## Best Practices

### 1. 적절한 에이전트 선택

```typescript
// 탐색 작업 → Explore
"코드베이스 구조가 어떻게 되어있는지 알려줘"
→ subagent_type: "Explore"

// 복잡한 분석 → general-purpose
"모든 데이터베이스 쿼리를 찾아서 N+1 문제가 있는지 분석해줘"
→ subagent_type: "general-purpose"

// 구현 계획 → Plan
"새로운 결제 시스템을 추가하려고 하는데 구현 계획을 세워줘"
→ subagent_type: "Plan"
```

### 2. 병렬 실행 활용

```typescript
// 여러 subagent를 동시에 실행
// 단일 메시지에 여러 Task 호출 포함

// Bad ❌ - 순차 실행
await Task({ subagent_type: "Explore", prompt: "Find API routes" });
// 응답 대기...
await Task({ subagent_type: "Explore", prompt: "Find database models" });

// Good ✅ - 병렬 실행
// 한 메시지에 두 Task 호출 포함
```

### 3. 백그라운드 실행

```typescript
// 시간이 오래 걸리는 작업은 백그라운드 실행
const agent = await Task({
  subagent_type: "general-purpose",
  description: "Comprehensive security audit",
  prompt: "전체 코드베이스의 보안 취약점을 찾아줘",
  run_in_background: true
});

// 다른 작업 수행...

// 나중에 결과 확인
const result = await AgentOutputTool({
  agentId: agent.id,
  block: true
});
```

### 4. Resume 활용

```typescript
// 첫 실행
const agent1 = await Task({
  subagent_type: "Explore",
  description: "Find authentication code",
  prompt: "인증 관련 코드 찾아줘"
});

// 후속 작업 - 같은 컨텍스트로 재개
const agent2 = await Task({
  subagent_type: "Explore",
  description: "Analyze authentication security",
  prompt: "방금 찾은 인증 코드의 보안 취약점을 분석해줘",
  resume: agent1.id  // 이전 컨텍스트 유지
});
```

### 5. 명확한 작업 구분

```typescript
// 연구(research) vs 구현(implementation) 명시

// 연구 작업
prompt: "React Query 사용 패턴을 조사해줘. 코드는 작성하지 말고 분석만 해줘."

// 구현 작업
prompt: "React Query를 사용해서 API 호출 로직을 작성해줘."
```

---

## 예제

### 예제 1: 코드베이스 탐색

```typescript
// 시나리오: 에러 처리 메커니즘 이해하기

await Task({
  subagent_type: "Explore",
  description: "Explore error handling patterns",
  prompt: `
    이 코드베이스의 에러 처리 메커니즘을 탐색해줘:

    1. 에러 처리 파일들을 찾아줘 (error, exception 키워드)
    2. 사용하는 에러 처리 라이브러리 확인
    3. 커스텀 에러 클래스가 있는지 확인
    4. 글로벌 에러 핸들러 위치 파악

    Thoroughness: medium
  `
});
```

### 예제 2: 보안 취약점 분석

```typescript
// 시나리오: SQL Injection 취약점 찾기

// Step 1: 모든 데이터베이스 쿼리 찾기
const findQueries = await Task({
  subagent_type: "general-purpose",
  description: "Find database queries",
  prompt: `
    데이터베이스 쿼리를 실행하는 모든 코드를 찾아줘:
    - SQL 쿼리 (raw queries)
    - ORM 쿼리 (Prisma, TypeORM, Sequelize 등)
    - 각 쿼리의 위치와 사용자 입력 사용 여부를 기록해줘
  `,
  run_in_background: true
});

// Step 2: 병렬로 입력 검증 로직 확인
const findValidation = await Task({
  subagent_type: "general-purpose",
  description: "Find input validation",
  prompt: `
    사용자 입력 검증 로직을 찾아줘:
    - Validation 라이브러리 사용 (Joi, Yup, Zod 등)
    - 커스텀 validation 함수
    - 어떤 엔드포인트에서 검증하는지
  `,
  run_in_background: true
});

// Step 3: 결과 대기 및 분석
const queriesResult = await AgentOutputTool({ agentId: findQueries.id });
const validationResult = await AgentOutputTool({ agentId: findValidation.id });

// Step 4: SQL Injection 가능성 분석
await Task({
  subagent_type: "general-purpose",
  description: "Analyze SQL injection risks",
  prompt: `
    앞서 찾은 정보를 바탕으로 SQL Injection 취약점을 분석해줘:

    쿼리 정보:
    ${queriesResult}

    검증 정보:
    ${validationResult}

    각 쿼리에 대해:
    1. SQL Injection 가능성 평가 (High/Medium/Low)
    2. 취약한 이유 설명
    3. 수정 방법 제안
  `
});
```

### 예제 3: 기능 구현 계획

```typescript
// 시나리오: 실시간 알림 시스템 추가

await Task({
  subagent_type: "Plan",
  description: "Plan notification system",
  prompt: `
    실시간 알림 시스템 구현 계획을 수립해줘:

    요구사항:
    - WebSocket 기반 실시간 알림
    - 사용자별 알림 필터링
    - 알림 히스토리 저장
    - 읽음/안읽음 상태 관리
    - 모바일 푸시 알림 연동

    고려사항:
    - 기존 인증 시스템과 통합
    - 확장 가능한 아키텍처
    - 성능 최적화

    다음 내용을 포함해줘:
    1. 전체 아키텍처 다이어그램
    2. 단계별 구현 계획
    3. 수정/추가할 파일 목록
    4. 데이터베이스 스키마 변경사항
    5. 테스트 전략
  `
});
```

### 예제 4: 리팩토링 분석

```typescript
// 시나리오: 레거시 코드 리팩토링 계획

// Step 1: 현재 구조 분석
await Task({
  subagent_type: "Explore",
  description: "Analyze legacy code structure",
  prompt: `
    src/legacy 디렉토리의 코드를 분석해줘:

    1. 파일 구조와 의존성 관계
    2. 사용하는 패턴 (MVC, Service Layer 등)
    3. 중복 코드 식별
    4. 복잡도가 높은 함수 찾기

    Thoroughness: very thorough
  `
});

// Step 2: 리팩토링 계획 수립
await Task({
  subagent_type: "Plan",
  description: "Plan refactoring strategy",
  prompt: `
    레거시 코드 리팩토링 계획을 수립해줘:

    목표:
    - 모듈화 및 관심사 분리
    - 테스트 가능한 구조로 변경
    - 타입스크립트 마이그레이션
    - 최신 React 패턴 적용 (Hooks)

    계획에 포함할 내용:
    1. 우선순위별 리팩토링 단계
    2. 각 단계에서 수정할 파일
    3. 기존 기능 유지 검증 방법
    4. 리스크와 완화 전략
  `
});
```

### 예제 5: 다중 에이전트 병렬 실행

```typescript
// 시나리오: 코드 품질 종합 분석
// 여러 측면을 동시에 분석

// 단일 메시지로 여러 Task 실행
// Task 1: 성능 분석
await Task({
  subagent_type: "general-purpose",
  description: "Analyze performance issues",
  prompt: "성능 병목 지점을 찾아줘 (N+1, 메모리 누수, 비효율적 알고리즘)",
  run_in_background: true
});

// Task 2: 보안 분석 (같은 메시지에 포함)
await Task({
  subagent_type: "general-purpose",
  description: "Security audit",
  prompt: "보안 취약점을 찾아줘 (Injection, XSS, CSRF, 권한 검증)",
  run_in_background: true
});

// Task 3: 코드 품질 분석 (같은 메시지에 포함)
await Task({
  subagent_type: "general-purpose",
  description: "Code quality analysis",
  prompt: "코드 품질 이슈를 찾아줘 (복잡도, 중복, 네이밍, 주석)",
  run_in_background: true
});

// Task 4: 테스트 커버리지 분석 (같은 메시지에 포함)
await Task({
  subagent_type: "Explore",
  description: "Analyze test coverage",
  prompt: "테스트가 없거나 부족한 모듈을 찾아줘. Thoroughness: medium",
  run_in_background: true
});
```

---

## Common Patterns

### Pattern 1: 탐색 → 분석 → 실행

```typescript
// 1. 탐색
const explore = await Task({
  subagent_type: "Explore",
  description: "Find target code",
  prompt: "수정할 코드 위치 찾기"
});

// 2. 분석 (explore 컨텍스트 재사용)
const analyze = await Task({
  subagent_type: "general-purpose",
  description: "Analyze impact",
  prompt: "영향 범위 분석",
  resume: explore.id
});

// 3. 실행
// 직접 코드 수정
```

### Pattern 2: 계획 → 검증 → 구현

```typescript
// 1. 계획 수립
const plan = await Task({
  subagent_type: "Plan",
  description: "Create implementation plan",
  prompt: "구현 계획 수립"
});

// 2. 계획 검증 (사용자 승인)
// 사용자에게 계획 제시

// 3. 단계별 구현
// 계획에 따라 순차적으로 구현
```

### Pattern 3: 병렬 조사 → 통합 분석

```typescript
// 여러 측면 동시 조사
// (한 메시지에 모두 포함)

// 1. 프론트엔드 조사
await Task({
  subagent_type: "Explore",
  description: "Frontend analysis",
  prompt: "프론트엔드 구조 분석",
  run_in_background: true
});

// 2. 백엔드 조사
await Task({
  subagent_type: "Explore",
  description: "Backend analysis",
  prompt: "백엔드 API 구조 분석",
  run_in_background: true
});

// 3. 데이터베이스 조사
await Task({
  subagent_type: "Explore",
  description: "Database schema",
  prompt: "데이터베이스 스키마 분석",
  run_in_background: true
});

// 결과 수집 후 통합 분석
```

---

## 문제 해결

### 문제 1: Subagent가 찾지 못함

**증상**: 에이전트가 원하는 정보를 찾지 못함

**해결책**:
```typescript
// Bad ❌
prompt: "인증 코드 찾아줘"

// Good ✅
prompt: `
  인증 관련 코드를 찾아줘. 다음 위치들을 확인해:
  - src/auth 디렉토리
  - middleware 폴더
  - 파일명에 'auth', 'login', 'session' 포함
  - JWT, passport, OAuth 키워드
`
```

### 문제 2: 너무 오래 걸림

**증상**: 에이전트 실행이 너무 오래 걸림

**해결책**:
```typescript
// 1. 범위 좁히기
prompt: "전체 코드베이스" // ❌
prompt: "src/api 디렉토리만" // ✅

// 2. 백그라운드 실행
run_in_background: true

// 3. 가벼운 모델 사용
model: "haiku"  // 빠른 작업용
```

### 문제 3: 중복 작업

**증상**: 같은 정보를 여러 번 조사함

**해결책**:
```typescript
// Resume 사용
const agent1 = await Task({...});
const agent2 = await Task({
  resume: agent1.id  // 이전 컨텍스트 재사용
});
```

### 문제 4: 결과가 불완전함

**증상**: 일부 정보만 반환됨

**해결책**:
```typescript
// Thoroughness 레벨 조정 (Explore 전용)
prompt: "... Thoroughness: very thorough"

// 또는 더 구체적인 지시
prompt: `
  다음을 모두 확인해줘:
  1. ...
  2. ...
  3. ...

  누락 없이 모든 항목을 확인하고 보고해줘.
`
```

### 문제 5: 에이전트가 코드를 작성함

**증상**: 조사만 원했는데 코드를 수정함

**해결책**:
```typescript
prompt: `
  코드를 분석해줘.

  중요: 코드는 작성하거나 수정하지 말고,
  분석 결과만 리포트로 작성해줘.
`
```

---

## 체크리스트

작업 시작 전 확인:

- [ ] 이 작업에 Subagent가 정말 필요한가?
- [ ] 적절한 에이전트 유형을 선택했는가?
- [ ] Description이 명확하고 간결한가? (3-5 단어)
- [ ] Prompt가 구체적이고 상세한가?
- [ ] 기대하는 결과를 명시했는가?
- [ ] 제약사항을 포함했는가?
- [ ] 병렬 실행이 가능한가?
- [ ] 백그라운드 실행이 필요한가?
- [ ] 이전 에이전트를 재개할 수 있는가?

---

## 추가 리소스

### 공식 문서
- Claude Code 공식 문서
- Agent SDK 가이드
- MCP Server 문서

### 커뮤니티
- GitHub Issues
- Discord 채널

### 예제 저장소
- `.claude/agents/` - 커스텀 에이전트 예제
- Example projects

---

## 요약

### 핵심 원칙

1. **적절한 도구 선택**: 단순 작업은 직접 도구 사용, 복잡한 작업은 Subagent
2. **명확한 지시**: 구체적이고 상세한 프롬프트 작성
3. **효율적 실행**: 병렬 처리와 백그라운드 실행 활용
4. **컨텍스트 재사용**: Resume로 이전 작업 이어가기
5. **적절한 모델**: 작업 복잡도에 맞는 모델 선택

### Quick Reference

```typescript
// 빠른 탐색
Task({ subagent_type: "Explore", ... })

// 복잡한 분석
Task({ subagent_type: "general-purpose", ... })

// 구현 계획
Task({ subagent_type: "Plan", ... })

// 사용법 질문
Task({ subagent_type: "claude-code-guide", ... })

// 커스텀 작업
Task({ subagent_type: "debugger", ... })
```

---

**마지막 업데이트**: 2025-12-11
**버전**: 1.0.0
