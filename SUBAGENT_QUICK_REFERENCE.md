# Subagent 빠른 참조 가이드

## 🎯 언제 무엇을 사용할까?

| 작업 유형 | 사용할 Subagent | 예시 |
|---------|----------------|------|
| 파일/코드 찾기 | `Explore` | "API 엔드포인트 찾기" |
| 코드베이스 이해 | `Explore` | "인증 메커니즘 설명" |
| 복잡한 분석 | `general-purpose` | "보안 취약점 찾기" |
| 다단계 조사 | `general-purpose` | "에러 발생 원인 추적" |
| 구현 계획 | `Plan` | "새 기능 구현 설계" |
| Claude 사용법 | `claude-code-guide` | "MCP 서버 사용법" |
| 커스텀 작업 | `debugger` 등 | "시스템 디버깅" |

## 📝 기본 사용법

### Explore - 빠른 탐색
```typescript
await Task({
  subagent_type: "Explore",
  description: "Find API routes",
  prompt: "모든 API 라우트 파일을 찾아줘. Thoroughness: medium"
});
```

### general-purpose - 복잡한 작업
```typescript
await Task({
  subagent_type: "general-purpose",
  description: "Analyze security vulnerabilities",
  prompt: "SQL Injection과 XSS 취약점을 찾아서 상세히 분석해줘"
});
```

### Plan - 구현 계획
```typescript
await Task({
  subagent_type: "Plan",
  description: "Plan authentication system",
  prompt: "JWT 기반 인증 시스템 구현 계획을 수립해줘"
});
```

## ⚡ 고급 기능

### 백그라운드 실행
```typescript
const agent = await Task({
  subagent_type: "general-purpose",
  description: "Long running analysis",
  prompt: "전체 코드베이스 분석",
  run_in_background: true  // 백그라운드로 실행
});

// 나중에 결과 확인
const result = await AgentOutputTool({
  agentId: agent.id,
  block: true
});
```

### 이전 작업 재개
```typescript
const agent1 = await Task({
  subagent_type: "Explore",
  description: "Find auth code",
  prompt: "인증 코드 찾기"
});

const agent2 = await Task({
  subagent_type: "general-purpose",
  description: "Analyze auth security",
  prompt: "방금 찾은 코드의 보안 분석",
  resume: agent1.id  // 컨텍스트 유지
});
```

### 병렬 실행
```typescript
// 한 메시지에 여러 Task 포함
await Task({
  subagent_type: "Explore",
  description: "Find frontend code",
  prompt: "프론트엔드 컴포넌트 찾기",
  run_in_background: true
});

await Task({
  subagent_type: "Explore",
  description: "Find backend code",
  prompt: "백엔드 API 찾기",
  run_in_background: true
});
```

### 모델 선택
```typescript
await Task({
  subagent_type: "Explore",
  description: "Quick search",
  prompt: "README 파일 찾기",
  model: "haiku"  // 빠른 작업용
});

await Task({
  subagent_type: "general-purpose",
  description: "Complex analysis",
  prompt: "아키텍처 분석 및 개선안 제시",
  model: "opus"  // 복잡한 작업용
});
```

## 🎨 프롬프트 작성 팁

### ✅ Good Examples

```typescript
// 구체적이고 명확
prompt: `
  다음 순서로 인증 시스템을 분석해줘:
  1. 인증 미들웨어 위치 파악
  2. JWT 토큰 생성/검증 로직 확인
  3. 리프레시 토큰 처리 방식 확인
  4. 보안 취약점 식별
`

// 범위 명시
prompt: `
  src/api 디렉토리에서만 찾아줘.
  테스트 파일은 제외.
`

// 기대 결과 명시
prompt: `
  각 API 엔드포인트를 다음 형식으로 정리:
  - 경로: /api/users
  - 메서드: GET, POST
  - 인증 필요: Yes/No
  - 파일 위치: src/api/users.ts:15
`
```

### ❌ Bad Examples

```typescript
// 너무 모호
prompt: "인증 관련 찾아줘"

// 너무 광범위
prompt: "모든 코드 분석해줘"

// 목적 불명확
prompt: "API 코드 보여줘"
```

## 🚫 사용하지 말아야 할 때

| 상황 | 대신 사용할 것 |
|-----|--------------|
| 특정 파일 읽기 | `Read` 도구 |
| 특정 클래스 찾기 | `Glob` 도구 |
| 2-3개 파일 검색 | `Read` 도구 |
| 간단한 질문 | 직접 답변 |
| 즉각적인 수정 | `Edit` 도구 |

## 🔧 문제 해결

### 너무 오래 걸림
```typescript
// Before
prompt: "전체 코드베이스 분석"

// After
prompt: "src/components 디렉토리만 분석"
model: "haiku"
```

### 원하는 결과 못 찾음
```typescript
// Before
prompt: "인증 찾기"

// After
prompt: `
  다음 키워드로 검색:
  - auth, authentication
  - login, session
  - JWT, token
  - passport, OAuth

  다음 위치 확인:
  - src/auth
  - middleware
  - routes
`
```

### 코드를 수정함
```typescript
// Before
prompt: "이 코드 분석해줘"

// After
prompt: "이 코드를 분석해줘. 코드는 수정하지 말고 분석 리포트만 작성해줘."
```

## 📊 Thoroughness 레벨 (Explore 전용)

| 레벨 | 용도 | 예시 |
|-----|------|------|
| `quick` | 빠른 검색 | "README 파일 위치" |
| `medium` | 적당한 탐색 | "API 엔드포인트 찾기" |
| `very thorough` | 포괄적 분석 | "모든 설정 파일 찾기" |

```typescript
prompt: "컴포넌트 파일 찾기. Thoroughness: medium"
```

## 🎯 Common Patterns

### Pattern 1: 탐색 → 분석
```typescript
// 1단계: 찾기
const find = await Task({
  subagent_type: "Explore",
  description: "Find error handlers",
  prompt: "에러 핸들러 찾기"
});

// 2단계: 분석
await Task({
  subagent_type: "general-purpose",
  description: "Analyze error handling",
  prompt: "에러 처리 방식 분석",
  resume: find.id
});
```

### Pattern 2: 계획 → 구현
```typescript
// 1단계: 계획
await Task({
  subagent_type: "Plan",
  description: "Plan new feature",
  prompt: "새 기능 구현 계획"
});

// 2단계: 사용자 승인 후 구현
// 직접 코드 작성
```

### Pattern 3: 병렬 분석
```typescript
// 여러 측면 동시 분석
await Task({
  subagent_type: "general-purpose",
  description: "Security audit",
  prompt: "보안 분석",
  run_in_background: true
});

await Task({
  subagent_type: "general-purpose",
  description: "Performance audit",
  prompt: "성능 분석",
  run_in_background: true
});
```

## 📋 체크리스트

작업 전 확인:

- [ ] Subagent가 정말 필요한가?
- [ ] 올바른 유형을 선택했는가?
- [ ] Description이 3-5 단어인가?
- [ ] Prompt가 구체적인가?
- [ ] 범위를 명시했는가?
- [ ] 기대 결과를 설명했는가?

## 🔗 관련 문서

- 📖 [상세 가이드](./SUBAGENT_REQUIREMENTS.md)
- 🛠️ [Agent SDK 문서](https://docs.anthropic.com)
- 💬 [커뮤니티](https://github.com/anthropics/claude-code)

---

**Tip**: 의심스러우면 `Explore`로 시작! 빠르고 안전합니다.
