# Troubleshooting

[[Home](https://github.com/oocumu/teum-planner/wiki/Home)](https://github.com/oocumu/teum-planner/wiki/Home) · [[Getting Started](https://github.com/oocumu/teum-planner/wiki/Getting-Started)](https://github.com/oocumu/teum-planner/wiki/Getting-Started) · [[Development Guide](https://github.com/oocumu/teum-planner/wiki/Development-Guide)](https://github.com/oocumu/teum-planner/wiki/Development-Guide) · **Troubleshooting**

해결되지 않는 문제는 [[Discussions › Q&A](https://github.com/oocumu/teum-planner/discussions)](https://github.com/oocumu/teum-planner/discussions)에 남겨 주세요.

## 설치

**`EBADENGINE` 경고 / `process.loadEnvFile is not a function`**
Node.js 버전이 낮습니다. 20.12 이상으로 올리세요. ([[준비물](https://github.com/oocumu/teum-planner/wiki/Getting-Started#1-%EC%A4%80%EB%B9%84%EB%AC%BC)](https://github.com/oocumu/teum-planner/wiki/Getting-Started#1-준비물))

**`git clone` 시 `Permission denied (publickey)`**
HTTPS 주소로 clone 하거나 `ssh -T git@github.com`으로 SSH 키 등록을 확인하세요.

## 실행

**`EADDRINUSE: address already in use :::3000`**
다른 프로그램이 3000번 포트를 사용 중입니다. `.env`에 `PORT=3001`을 넣거나 기존 프로세스를 종료하세요.

```bash
# macOS / Linux
lsof -i :3000 && kill -9 <PID>
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

**화면 하단에 "규칙 분석"만 표시됨**
`GEMINI_API_KEY`가 비어 있거나 API 호출이 실패한 경우입니다. 키를 넣은 뒤 서버를 재시작하세요. `.env`는 시작할 때만 읽습니다.

**Gemini `429` / `RESOURCE_EXHAUSTED`**
무료 호출 한도 초과입니다. 잠시 후 다시 시도하세요. 그동안은 규칙 기반 파서로 자동 대체됩니다.

**일정이 9시간 어긋남**
모든 시각은 UTC ISO 문자열로 저장하고 화면에서만 `Asia/Seoul`로 변환합니다. 새 코드에서 `new Date(y, m, d)`처럼 로컬 시간대를 쓰지 말고 `fromKst()`를 사용하세요. ([[구조](https://github.com/oocumu/teum-planner/wiki/Development-Guide#1-%EA%B5%AC%EC%A1%B0)](https://github.com/oocumu/teum-planner/wiki/Development-Guide#1-구조))

## CI

**Lint 실패**
`npx eslint . --fix` 후 다시 push 하세요.

**Deploy 단계에서 `Get Pages site failed`**
**Settings › Pages › Source**를 **GitHub Actions**로 바꾸세요.

**워크플로우가 커밋·댓글 작성 시 `403`**
**Settings › Actions › General › Workflow permissions**를 **Read and write**로 바꾸세요.

**`main`에 push 거부**
보호 [브랜치](https://github.com/oocumu/teum-planner/wiki/Development-Guide#3-%EB%B8%8C%EB%9E%9C%EC%B9%98)입니다. 브랜치를 만들어 PR로 올리세요. ([브랜치](https://github.com/oocumu/teum-planner/wiki/Development-Guide#3-브랜치))