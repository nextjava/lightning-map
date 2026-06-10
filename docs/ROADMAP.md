# lightning-map 개발 로드맵

각 단계는 "동작하는 결과물"을 남기는 것을 목표로 한다(증분 개발). 단계별로 배포·검증 가능.

## Phase 0 — 기반 (완료)
- [x] GitHub 저장소 연동 (`nextjava/lightning-map`)
- [x] Firebase 프로젝트 연결 (`lightning-map-4e731`)
- [x] Hosting/Firestore/Functions 스캐폴드, 에뮬레이터 검증

## Phase 1 — 프로젝트 셋업 & 지도
- [ ] Vite + React + TS + PWA 초기화, Hosting 빌드 연동(`public` → `dist`)
- [ ] Firebase SDK 초기화(웹앱 등록, config)
- [ ] **Cloud Storage 활성화** + `storage.rules` 추가 (ARCHITECTURE 6장)
- [ ] **Firestore DB 생성** (리전 asia-northeast3 서울)
- [ ] 지도 렌더링(Leaflet + VWorld 타일), 현재 위치 표시
- [ ] 입장 화면: **게스트(익명) / Google 로그인** 분기 + 지속성
- [ ] 게스트 → Google **계정 연결(업그레이드)** 흐름 + 충돌 처리
- [ ] 닉네임/썸네일 설정, "게스트" 배지/업그레이드 유도
- [ ] 이벤트 데이터 모델 & 초대 코드 입장

## Phase 2 — 실시간 위치 (핵심)
- [ ] **위치 권한 UX**: 설명 화면 → 제스처 기반 요청, 권한상태(granted/denied) 처리, 재허용 가이드
- [ ] **Wake Lock** + 포그라운드 안내(백그라운드 위치 불가 대응)
- [ ] Geolocation `watchPosition` + 속도/방향 계산 유틸
- [ ] RTDB `live/{eventId}/{uid}` write(스로틀링) + presence(onDisconnect)
- [ ] **연결 상태 배지**(.info/connected) + 자동 재연결 + 끊김 시 최신값만 재전송
- [ ] 참여자 마커(아바타+방향+속도), 부드러운 보간 이동
- [ ] 본인/팀/전체 보기 토글, 따라가기, "끊김" 표시
- [ ] 마커 클러스터링

## Phase 3 — 팀 & 경로
- [ ] 팀 생성/색상/배정 (주최자 화면)
- [ ] 경로 GeoJSON 저장·지도 표시(팀 색상)
- [ ] 경로 입력: GPX/GeoJSON 업로드 또는 지도에서 그리기
- [ ] (선택) 경로 이탈 감지

## Phase 4 — 사진 공유
- [ ] Storage 업로드(촬영/선택) + 진행률
- [ ] Function: 업로드 트리거 → 썸네일 생성(sharp) → Firestore 메타
- [ ] 촬영 위치(EXIF/현재위치) 기반 지도 핀 + 갤러리 뷰

## Phase 5 — 미션 & 보물상자
- [ ] 미션/보물 배치 화면(위치·반경·내용·점수)
- [ ] 지오펜스 진입 감지 → 미션 카드
- [ ] 완료 처리(도착/사진/코드) → callable Function 서버 검증
- [ ] 팀 점수 트랜잭션 + 실시간 리더보드

## Phase 6 — 채팅
- [ ] 전체/팀 채팅 채널, 실시간 수신 + 히스토리
- [ ] (선택) 위치/사진 공유 메시지

## Phase 7 — 마감 다듬기
- [ ] 프로필 썸네일 변경, 아바타 일관 적용
- [ ] 오프라인 큐 강화(위치/사진/채팅 재전송), 타일 캐시
- [ ] (선택) FCM 푸시 알림
- [ ] 이벤트 종료 플로우 + 라이브 데이터 정리(개인정보)

## Phase 8 — 안정화 & 배포
- [ ] Firestore/Storage/RTDB 보안 규칙 정비 + 규칙 테스트
- [ ] 부하/현장 테스트(약신호·다인원 시나리오)
- [ ] 에러 모니터링, 사용 가이드
- [ ] 프로덕션 배포

---

## 다음에 바로 시작하기 좋은 작업
1. **Phase 1 셋업**: Vite+React 초기화 + 지도 한 장 띄우기 (가장 가시적인 첫 결과물)
2. 또는 **콘솔 선행작업**: Firestore DB 생성 + Storage 활성화 + 웹앱 등록(SDK config 확보)

> 우선순위/일정은 이벤트 목표일에 맞춰 조정. 핵심 가치는 Phase 2(실시간 위치)이므로
> Phase 1~2를 먼저 완성해 "지도 위에서 서로 보이는" 경험을 빠르게 확보하길 권장.
