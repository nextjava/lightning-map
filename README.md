# ⚡ lightning-map

등산 이벤트용 **실시간 위치 공유 + 미션 + 사진/채팅** 웹앱.

최대 30명이 한 산을 여러 팀·여러 경로로 나누어 등산할 때, 모든 참여자의 실시간 위치/속도/방향을
지도에서 함께 보고, 경로를 따라가며 보물상자·미션을 수행하고, 사진과 채팅을 공유하는 서비스입니다.

## 핵심 기능
- 🗺️ **실시간 지도**: 참여자 현재 위치 · 이동 속도 · 진행 방향 표시
- 🧭 **팀 & 경로**: 팀별로 서로 다른 등산 경로를 지도에 표시
- 📸 **사진 공유**: 촬영 위치 기반으로 지도/갤러리에 사진 표시
- 🎁 **미션 & 보물상자**: 특정 위치 도착 시 미션 발견·수행, 팀 점수 집계
- 💬 **채팅**: 전체/팀 채팅
- 🙂 **프로필**: 참여자 썸네일(아바타) 설정

## 기술 스택 (요약)
| 영역 | 선택 | 비고 |
|------|------|------|
| 프론트엔드 | Vite + React + TypeScript | PWA(오프라인 대응) |
| 지도 | Leaflet + VWorld 타일 | 대안: Mapbox GL / Kakao Maps |
| 실시간 위치 | Firebase **Realtime Database** | 고빈도 위치/접속상태 |
| 영속 데이터 | Cloud **Firestore** | 프로필·팀·경로·미션·사진메타·채팅 |
| 파일 | Cloud **Storage** | 사진·아바타 (+썸네일) |
| 서버 로직 | Cloud **Functions** | 썸네일 생성·미션 검증·알림 |
| 인증 | Firebase **Auth** | 익명 + 이벤트 코드, 선택적 소셜 |

## 문서
- [기획서 (PRD)](docs/PRD.md) — 기능 요구사항·사용자 흐름·범위
- [기술 아키텍처](docs/ARCHITECTURE.md) — 스택·데이터 모델·실시간 설계·보안
- [개발 로드맵](docs/ROADMAP.md) — 단계별 마일스톤

## 개발
```bash
# 의존성 (functions)
cd functions && npm install

# 에뮬레이터 실행 (Java 필요)
firebase emulators:start

# 배포
firebase deploy
```

연결된 Firebase 프로젝트: `lightning-map-4e731`
