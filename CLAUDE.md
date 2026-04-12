# 토스콕 (Toss Kok)

## 프로젝트 개요
스쿨콕 시리즈 신작. MediaPipe Hands 양손 인식 기반 **비시바시 스타일** 배구 토스 게임.
왼쪽에서 날아오는 공을 양손으로 토스 → 공격수 NPC가 스파이크 → 득점/실점.
**구구콕·배구콕과 차별점: 오락실 게임쇼 톤 (과장된 연출 + 용쌤 보이스 + 물리엔진).**

## 브랜드
- **소속**: 스쿨콕 시리즈
- **이름**: 토스콕
- **운영**: 무궁무진클래스 · 용쌤
- **URL**: schoolkok.kr/toss-kok (예정)
- **태그라인**: "손으로 콕, 토스가 쑥!"

## 🕹️ 디자인 철학: 비시바시 스타일 (필수!)
이 게임은 구구콕·배구콕과 달리 **오락실 게임쇼 톤**으로 간다.
"단순한 학습 게임"이 아니라 **"과장된 미니게임"**이 목표.

### 필수 연출 요소 (생략 금지)
1. **카메라 셰이크**: 모든 임팩트(스파이크/실패/콤보)에 적용
2. **슬로우모션**: Perfect 판정 시 0.3초 timeScale 0.3 (GSAP 트윈)
3. **화면 플래시**: 판정마다 색상 다른 풀스크린 플래시
4. **NPC 표정 5단계**: 😎(평소) 🔥(Perfect) 😏(Good) 😱(Bad) 💀(연속실패)
5. **의성어 폭격**: 판정마다 화면 중앙 거대 한글 텍스트
   - Perfect: "퍼펙트!!" + 별 파티클 + Confetti
   - Good: "굿~!" + 작은 파티클
   - Bad: "아이고...ㅠ" + 빨간 플래시
6. **점수 폭발**: 콤보 5+ 시 점수가 화면 가득 차게 (GSAP scale 트윈)
7. **실패 연출 풍부하게**: Bad에 더 많은 연출 투자 (망해도 재밌게)
8. **효과음 레이어**: 임팩트음 + 용쌤 보이스 + 환호성 동시 재생

### 금지 사항
- 깔끔하고 정적인 UI ❌
- 조용한 효과음 ❌
- 실패 연출 짧게 끝내기 ❌
- 진지한 톤 ❌

## 🛠 기술 스택

### 핵심
- **구조**: 단일 HTML 파일 (`toss-kok.html`)
- **렌더링**: HTML5 Canvas 2D
- **AI**: MediaPipe Hands (maxNumHands: 2)
- **배포**: 기존 gugudan-rain 저장소 추가, Vercel 자동배포

### 라이브러리 (모두 CDN, 빌드 없음)
```html
<!-- Matter.js: 물리엔진 (공 포물선·충돌·중력) -->
<script src="https://cdn.jsdelivr.net/npm/matter-js@0.20.0/build/matter.min.js"></script>

<!-- GSAP: 트윈 (슬로우모션·셰이크·점수폭발) -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>

<!-- Canvas Confetti: 종이꽃가루 (Perfect 연출) -->
<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js"></script>

<!-- MediaPipe Hands -->
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js"></script>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@700;900&family=Black+Han+Sans&family=Orbitron:wght@700;900&display=swap" rel="stylesheet">
```

## 🎙️ 보이스 시스템 (용쌤 직접 녹음)

### 폴더 구조
```
assets/voice/
├── system/   intro, start, timeover
├── judge/    perfect_01~04, good_01~04, bad_01~04
├── combo/    combo_3, combo_5, combo_10
└── result/   grade_s ~ grade_d
```

### 재생 패턴 (필수)
```javascript
const VOICE_POOL = {
  perfect: ['perfect_01','perfect_02','perfect_03','perfect_04'],
  good:    ['good_01','good_02','good_03','good_04'],
  bad:     ['bad_01','bad_02','bad_03','bad_04'],
};
const voiceCache = {};
function preloadVoices() { /* 모든 mp3 미리 로드 */ }
function playVoice(type) {
  const pool = VOICE_POOL[type];
  const pick = pool[Math.floor(Math.random() * pool.length)];
  const audio = voiceCache[pick].cloneNode();
  audio.volume = 0.9;
  audio.play();
}
```
**같은 보이스 4개 → 랜덤 재생 필수 (안 그러면 10판 만에 귀 아픔).**

## ⚙️ 물리엔진 (Matter.js) 사용 규칙

### 왜 Matter.js?
- 공의 포물선·중력·충돌·바운스를 손으로 계산할 필요 없음
- 양손을 정적 충돌체로 만들어 자동 토스 가능
- 공격수 스파이크도 force 한 번 적용하면 끝

### 핵심 구조
```javascript
const { Engine, World, Bodies, Body, Composite, Events } = Matter;
const engine = Engine.create();
engine.gravity.y = 1.0;  // 비시바시는 약간 과장된 중력

// 공
const ball = Bodies.circle(x, y, 25, {
  restitution: 0.6,  // 탄성
  friction: 0.01,
  density: 0.005,
});

// 양손 → MediaPipe 좌표 → Matter Body 위치 매 프레임 업데이트
const leftHandBody = Bodies.circle(0, 0, 40, { isStatic: true });
const rightHandBody = Bodies.circle(0, 0, 40, { isStatic: true });

// 충돌 감지로 토스 판정
Events.on(engine, 'collisionStart', (e) => {
  // 공이 양손에 닿으면 토스 품질 판정
});
```

## 🎨 GSAP 트윈 사용 규칙

### 슬로우모션
```javascript
gsap.to(engine.timing, { timeScale: 0.3, duration: 0.1 });
gsap.to(engine.timing, { timeScale: 1.0, duration: 0.4, delay: 0.3 });
```

### 카메라 셰이크
```javascript
function shake(intensity = 10) {
  gsap.to(canvas, {
    x: `+=${intensity}`, y: `+=${intensity}`,
    duration: 0.05, repeat: 5, yoyo: true,
    onComplete: () => gsap.set(canvas, { x: 0, y: 0 })
  });
}
```

### 점수 폭발
```javascript
gsap.fromTo(scoreEl, 
  { scale: 1 }, 
  { scale: 2.5, duration: 0.2, yoyo: true, repeat: 1 }
);
```

## 🎉 Confetti (Perfect 전용)
```javascript
function perfectBurst() {
  confetti({
    particleCount: 150,
    spread: 90,
    origin: { y: 0.5 },
    colors: ['#EC4899', '#8B5CF6', '#00FFF5', '#F59E0B']
  });
}
```

## 🎮 게임 메커니즘

### 핵심 루프
1. 공이 왼쪽 화면 밖에서 Matter.js 물리로 발사 (force 적용)
2. 공이 포물선으로 양손 위치까지 비행 (~1.5초)
3. 공이 양손 충돌체에 닿는 순간 → 양손 X거리/Y균형 계산 → Perfect/Good/Bad
4. 공격수 NPC가 점프 + 스파이크 (Matter Body force)
5. 판정 연출 폭발 (셰이크/슬로우모션/보이스/파티클)
6. 다음 공 발사 (속도 점점 빨라짐)

### 판정 기준
- **Perfect**: 양손 X거리 80~150px, Y차이 <30px, 공이 양손 중점 ±40px
- **Good**: 양손 X거리 60~200px, Y차이 <60px, 공이 양손 중점 ±80px
- **Bad**: 그 외

### 점수
- Perfect: +20 / Good: +10 / Bad: -5
- 콤보 5+ : 다음 득점 2배
- 제한시간 60초

## 디자인 토큰
```css
--bg-dark: #07070F
--court: #F59E0B
--net: #FFFFFF
--ball: #FFFFFF
--perfect: #00FFF5
--good: #10B981
--bad: #EF4444
--brand-pink: #EC4899
--brand-purple: #8B5CF6
```

## 폰트
- 점수/HUD: **Orbitron 900**
- 의성어("퍼펙트!!"): **Black Han Sans** (한글 임팩트)
- 본문: **Noto Sans KR 700**

## v1 완료 기준
- [ ] Matter.js 물리엔진 통합
- [ ] MediaPipe 양손 인식 → Matter Body 동기화
- [ ] 공 포물선 비행 (물리)
- [ ] 토스 판정 (Perfect/Good/Bad)
- [ ] 공격수 NPC + 스파이크 애니메이션
- [ ] 용쌤 보이스 4종×3 풀 재생
- [ ] GSAP 슬로우모션 (Perfect)
- [ ] GSAP 카메라 셰이크 (모든 임팩트)
- [ ] Confetti (Perfect)
- [ ] 의성어 거대 텍스트 (Black Han Sans)
- [ ] NPC 표정 5단계
- [ ] 점수/콤보/시간 HUD
- [ ] 결과 화면 (S/A/B/C/D 등급 + 보이스)
- [ ] 스쿨콕 푸터

## 개발 원칙
- 단일 HTML 파일
- CDN만 사용 (빌드 도구 없음)
- 주석 한국어
- README 생성 금지
- CLAUDE.md 무단 수정 금지
- 외부 이미지 금지 (이모지 + Canvas + Confetti만)

## 푸터
```html
<footer>© 2026 <a href="https://schoolkok.kr">스쿨콕</a> · 용쌤</footer>
```