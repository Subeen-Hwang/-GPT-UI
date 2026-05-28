# Cheese Tabby GPT

ChatGPT 스타일 UI를 클론한 웹 앱입니다. 시작 화면의 3D 마리오 ? 블록을 눌러 채팅을 시작할 수 있습니다.

## 주요 기능

- **시작 화면**: CSS 3D로 구현한 마리오 스타일 ? 블록
  - 노란색 입체 큐브, 네 모서리 리벳, 픽셀 폰트 물음표
  - 가볍게 위아래로 튀는 바운스 애니메이션
- **채팅 화면**: GPT와 유사한 사이드바 + 메시지 + 입력창 레이아웃
  - 빈 화면에 빨간색 픽셀 느낌표 표시
  - 메시지 전송 시 데모 응답 (실제 AI API 미연결)
- **새 채팅**: 사이드바 버튼으로 시작 화면으로 복귀

## 기술 스택

- [Vite](https://vitejs.dev/) 6
- Vanilla JavaScript (HTML / CSS / JS)
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) (Google Fonts)
- [Inter](https://fonts.google.com/specimen/Inter) (Google Fonts)

## 시작하기

### 요구 사항

- Node.js 18 이상

### 설치

```bash
npm install
```

### 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:5173](http://localhost:5173) 을 엽니다.

### 빌드

```bash
npm run build
```

### 빌드 결과 미리보기

```bash
npm run preview
```

## 프로젝트 구조

```
├── index.html          # HTML 진입점
├── src/
│   ├── main.js         # 화면 렌더링 및 채팅 로직
│   └── styles.css      # 3D 블록, 애니메이션, GPT UI 스타일
├── assets/
│   └── icons/          # 아이콘 에셋
├── package.json
└── README.md
```

## 사용 방법

1. 시작 화면에서 **? 블록**을 클릭합니다.
2. 채팅 화면에서 메시지를 입력하고 전송합니다.
3. **새 채팅** 버튼을 누르면 시작 화면으로 돌아갑니다.

## 참고

- 현재는 UI 데모 버전이며, 실제 GPT API는 연결되어 있지 않습니다.
- AI 응답을 연동하려면 `src/main.js`의 `form.addEventListener('submit', ...)` 부분에 API 호출 로직을 추가하면 됩니다.
