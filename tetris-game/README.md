# React Tetris Game

React로 만든 간단한 테트리스 게임입니다.

## 기능

- 7가지 테트로미노 블록 (I, J, L, O, S, T, Z)
- 블록 회전
- 라인 클리어
- 점수 및 레벨 시스템
- 키보드 조작

## 조작법

- **←** : 왼쪽으로 이동
- **→** : 오른쪽으로 이동
- **↓** : 빠르게 내리기
- **↑** : 블록 회전

## 설치 및 실행

### 패키지 설치
```bash
npm install
```

### 개발 서버 실행
```bash
npm run dev
```

### 빌드
```bash
npm run build
```

## 기술 스택

- React 18
- Vite
- JavaScript (ES6+)
- CSS3

## 프로젝트 구조

```
tetris-game/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Cell.jsx
│   │   ├── Display.jsx
│   │   ├── Stage.jsx
│   │   ├── StartButton.jsx
│   │   └── Tetris.jsx
│   ├── hooks/
│   │   ├── useGameStatus.js
│   │   ├── useInterval.js
│   │   ├── usePlayer.js
│   │   └── useStage.js
│   ├── gameHelpers.js
│   ├── tetrominos.js
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── package.json
├── vite.config.js
└── README.md
```

## 라이선스

MIT
