<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<p><a href="https://github.com/oocumu/teum-planner/wiki/Home">Home</a> · <strong>Getting Started</strong> · <a href="https://github.com/oocumu/teum-planner/wiki/Development-Guide">Development Guide</a> · <a href="https://github.com/oocumu/teum-planner/wiki/Troubleshooting">Troubleshooting</a></p>
<h2>1. 준비물</h2>

도구 | 버전
-- | --
Git | 2.40 이상
Node.js | 20.12 이상 (node -v로 확인)
Gemini API 키 | 선택. Google AI Studio에서 발급


<h2>2. 설치</h2>
<pre><code class="language-bash">git clone https://github.com/oocumu/teum-planner.git
cd teum-planner
npm install
</code></pre>
<h2>3. 환경 변수 (선택)</h2>
<pre><code class="language-bash">cp .env.example .env
</code></pre>
<p><code>.env</code>의 <code>GEMINI_API_KEY</code>에 키를 넣으면 AI 분석을 사용합니다. 비워 두면 규칙 기반 파서로 동작합니다. <code>.env</code>는 커밋되지 않습니다.</p>
<h2>4. 실행</h2>
<pre><code class="language-bash">npm start
</code></pre>
<p>http://localhost:3000 에 접속해 아래 문장을 입력하고 <strong>정리하기</strong>를 누릅니다.</p>
<pre><code>내일 3시 팀플 회의, 금요일까지 OSS 과제 2시간, 운동 좀 해야 함
</code></pre>
<p>일정 카드 3개가 날짜별로 나오면 정상입니다.</p>
<h2>5. 빌드</h2>
<pre><code class="language-bash">npm run build
npm run verify
</code></pre>
<p><code>dist/</code>에 GitHub Pages에 올릴 정적 파일이 생성됩니다.</p>
<h2>다음 단계</h2>
<ul>
<li>코드 수정과 기여 규칙: <a href="https://github.com/oocumu/teum-planner/wiki/Development-Guide">Development Guide</a></li>
<li>설치·실행 오류: <a href="https://github.com/oocumu/teum-planner/wiki/Troubleshooting">Troubleshooting</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Getting Started

[[Home](https://github.com/oocumu/teum-planner/wiki/Home)](https://github.com/oocumu/teum-planner/wiki/Home) · **Getting Started** · [[Development Guide](https://github.com/oocumu/teum-planner/wiki/Development-Guide)](https://github.com/oocumu/teum-planner/wiki/Development-Guide) · [[Troubleshooting](https://github.com/oocumu/teum-planner/wiki/Troubleshooting)](https://github.com/oocumu/teum-planner/wiki/Troubleshooting)

## 1. 준비물

| 도구 | 버전 |
|---|---|
| Git | 2.40 이상 |
| Node.js | 20.12 이상 (`node -v`로 확인) |
| Gemini API 키 | 선택. [[Google AI Studio](https://aistudio.google.com/)](https://aistudio.google.com/)에서 발급 |

## 2. 설치

```bash
git clone https://github.com/oocumu/teum-planner.git
cd teum-planner
npm install
```

## 3. 환경 변수 (선택)

```bash
cp .env.example .env
```

`.env`의 `GEMINI_API_KEY`에 키를 넣으면 AI 분석을 사용합니다. 비워 두면 규칙 기반 파서로 동작합니다. `.env`는 커밋되지 않습니다.

## 4. 실행

```bash
npm start
```

http://localhost:3000 에 접속해 아래 문장을 입력하고 **정리하기**를 누릅니다.

```
내일 3시 팀플 회의, 금요일까지 OSS 과제 2시간, 운동 좀 해야 함
```

일정 카드 3개가 날짜별로 나오면 정상입니다.

## 5. 빌드

```bash
npm run build
npm run verify
```

`dist/`에 GitHub Pages에 올릴 정적 파일이 생성됩니다.

## 다음 단계

- 코드 수정과 기여 규칙: [[Development Guide](https://github.com/oocumu/teum-planner/wiki/Development-Guide)](https://github.com/oocumu/teum-planner/wiki/Development-Guide)
- 설치·실행 오류: [[Troubleshooting](https://github.com/oocumu/teum-planner/wiki/Troubleshooting)](https://github.com/oocumu/teum-planner/wiki/Troubleshooting)