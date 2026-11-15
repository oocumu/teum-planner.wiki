<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Development Guide</h1>
<p><a href="https://github.com/oocumu/teum-planner/wiki/Home">Home</a> · <a href="https://github.com/oocumu/teum-planner/wiki/Getting-Started">Getting Started</a> · <strong>Development Guide</strong> · <a href="https://github.com/oocumu/teum-planner/wiki/Troubleshooting">Troubleshooting</a></p>
<p>로컬 실행은 <a href="https://github.com/oocumu/teum-planner/wiki/Getting-Started">Getting Started</a>를 먼저 진행하세요.</p>
<h2>1. 구조</h2>
<pre><code>src/
  parser.js      자유 문장 → 일정 항목 (날짜, 시각, 소요 시간, 마감, 우선순위)
  scheduler.js   고정 일정을 피해 할 일을 빈 시간에 배치
  ai.js          Gemini API 호출, 실패 시 parser.js로 대체
  server.js      정적 파일 제공, POST /api/plan
public/          화면 (서버가 없으면 브라우저에서 parser·scheduler 직접 실행)
test/            node:test 테스트
scripts/         build.js, verify-dist.js
docs/adr/        기술 결정 기록
.github/         워크플로우, Composite Action, 템플릿
</code></pre>
<h2>2. 명령어</h2>

명령 | 설명
-- | --
npm run dev | 변경 감지 자동 재시작
npm run lint | ESLint
npm test | 테스트
npm run build | dist/ 생성
npm run verify | 빌드 결과 검증


<p>Deploy는 <code>main</code> push이면서 <code>src/</code>, <code>public/</code>, <code>scripts/</code>, <code>package.json</code>이 바뀐 경우에만 실행됩니다.</p>
<p><code>GEMINI_API_KEY</code>는 저장소 <strong>Settings › Secrets and variables › Actions</strong>에 등록하면 테스트에서 실제 API 호출을 검증합니다. 없으면 해당 테스트는 건너뜁니다.</p>
<h2>7. ADR</h2>
<p>되돌리기 어려운 기술 결정은 <code>docs/adr/template.md</code>를 복사해 <code>NNNN-제목.md</code>로 기록합니다. 결정을 바꿀 때는 새 ADR을 쓰고 기존 ADR 상태를 <code>Superseded by ADR-NNNN</code>으로 바꿉니다.</p>
<h2>관련 문서</h2>
<ul>
<li><a href="https://github.com/oocumu/teum-planner/wiki/Getting-Started">Getting Started</a></li>
<li><a href="https://github.com/oocumu/teum-planner/wiki/Troubleshooting">Troubleshooting</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Development Guide

[[Home](https://github.com/oocumu/teum-planner/wiki/Home)](https://github.com/oocumu/teum-planner/wiki/Home) · [[Getting Started](https://github.com/oocumu/teum-planner/wiki/Getting-Started)](https://github.com/oocumu/teum-planner/wiki/Getting-Started) · **Development Guide** · [[Troubleshooting](https://github.com/oocumu/teum-planner/wiki/Troubleshooting)](https://github.com/oocumu/teum-planner/wiki/Troubleshooting)

로컬 실행은 [[Getting Started](https://github.com/oocumu/teum-planner/wiki/Getting-Started)](https://github.com/oocumu/teum-planner/wiki/Getting-Started)를 먼저 진행하세요.

## 1. 구조

```
src/
  parser.js      자유 문장 → 일정 항목 (날짜, 시각, 소요 시간, 마감, 우선순위)
  scheduler.js   고정 일정을 피해 할 일을 빈 시간에 배치
  ai.js          Gemini API 호출, 실패 시 parser.js로 대체
  server.js      정적 파일 제공, POST /api/plan
public/          화면 (서버가 없으면 브라우저에서 parser·scheduler 직접 실행)
test/            node:test 테스트
scripts/         build.js, verify-dist.js
docs/adr/        기술 결정 기록
.github/         워크플로우, Composite Action, 템플릿
```

## 2. 명령어

| 명령 | 설명 |
|---|---|
| `npm run dev` | 변경 감지 자동 재시작 |
| `npm run lint` | ESLint |
| `npm test` | 테스트 |
| `npm run build` | `dist/` 생성 |
| `npm run verify` | 빌드 결과 검증 |

## 3. 브랜치

`main`은 보호 브랜치이며 PR로만 병합합니다.

| 접두사 | 용도 | 예 |
|---|---|---|
| `feat/` | 기능 | `feat/12-auto-schedule` |
| `fix/` | 버그 | `fix/27-timezone` |
| `docs/` | 문서 | `docs/wiki-guide` |
| `ci/` | 워크플로우 | `ci/cache` |

## 4. 커밋 (Conventional Commits)

```
feat(scheduler): 마감 전 빈 시간에 할 일 배치

Closes #12
```

type: `feat` `fix` `docs` `test` `refactor` `ci` `chore`

## 5. 작업 흐름

1. Issue 생성 (설계 변경이면 Discussions › RFC에 먼저 제안)
2. 브랜치 생성 → 구현 → `npm run lint && npm test`
3. PR 생성, 템플릿 체크리스트 작성, `Closes #번호`
4. CI 통과 후 Squash merge

## 6. CI

| 워크플로우 | 실행 조건 | 내용 |
|---|---|---|
| `ci.yml` | push, PR | 변경 감지 → Lint → Build → Test(Matrix) → Deploy |
| `reusable-test.yml` | 다른 워크플로우에서 호출 | OS·Node 버전 Matrix 테스트 |
| `cache-benchmark.yml` | 수동 실행 | 캐시 전후 설치 시간 측정, 리포트 자동 커밋 |
| `auto-response.yml` | Issue/Discussion 생성 | 안내 댓글, 라벨 |
| `sla-tracker.yml` | 6시간마다 | 48시간 미응답 Issue에 `sla-breached` |
| `weekly-summary.yml` | 매주 월 09:00 KST | 지난주 활동 요약 Issue 생성 |

Deploy는 `main` push이면서 `src/`, `public/`, `scripts/`, `package.json`이 바뀐 경우에만 실행됩니다.

`GEMINI_API_KEY`는 저장소 **Settings › Secrets and variables › Actions**에 등록하면 테스트에서 실제 API 호출을 검증합니다. 없으면 해당 테스트는 건너뜁니다.

## 7. ADR

되돌리기 어려운 기술 결정은 `docs/adr/template.md`를 복사해 `NNNN-제목.md`로 기록합니다. 결정을 바꿀 때는 새 ADR을 쓰고 기존 ADR 상태를 `Superseded by ADR-NNNN`으로 바꿉니다.

## 관련 문서

- [[Getting Started](https://github.com/oocumu/teum-planner/wiki/Getting-Started)](https://github.com/oocumu/teum-planner/wiki/Getting-Started)
- [[Troubleshooting](https://github.com/oocumu/teum-planner/wiki/Troubleshooting)](https://github.com/oocumu/teum-planner/wiki/Troubleshooting)