# lightning-map 기술 아키텍처

## 1. 전체 구성

```
┌──────────────────────────────────────────────┐
│  클라이언트 (PWA: Vite + React + TS)           │
│  - 지도(Leaflet) · 위치수집(Geolocation)        │
│  - 오프라인 큐 · 캐시                            │
└───────────┬───────────────────┬───────────────┘
            │ 고빈도 위치/접속    │ 영속 데이터/파일
            ▼                   ▼
   ┌─────────────────┐   ┌──────────────────────────┐
   │ Realtime DB      │   │ Firestore · Storage      │
   │ live/{event}/{u} │   │ 프로필·팀·경로·미션·사진메타 │
   │ (lat,lng,spd,hdg)│   │ ·채팅                     │
   └─────────────────┘   └────────────┬─────────────┘
                                       │ 트리거
                                       ▼
                              ┌──────────────────┐
                              │ Cloud Functions   │
                              │ 썸네일·미션검증·알림 │
                              └──────────────────┘
```

## 2. 기술 선택 & 근거

### 2.1 프론트엔드: Vite + React + TypeScript (PWA)
- 실시간 상태(다수 마커, 채팅, 미션)를 다루므로 컴포넌트/상태관리 이점이 큰 React 채택.
- Vite로 빠른 개발, 빌드 산출물을 Firebase Hosting에 배포.
- PWA(서비스워커)로 오프라인 캐시·설치 지원 — 산에서의 약신호 대응 필수.
- 상태관리: 가벼운 Zustand 권장(전역 위치/세션 상태). 서버데이터 구독은 Firebase SDK 리스너.

### 2.2 지도: Leaflet + VWorld 타일 (1순위)
- **VWorld**(국토교통부): 국내 지형/등산로 타일 무료 제공 → 한국 산 환경에 최적.
- Leaflet: 가볍고 GeoJSON 폴리라인·마커·서클(지오펜스)·클러스터 플러그인 풍부.
- **대안**
  - *Mapbox GL JS*: 벡터타일·3D 지형·회전, 전세계 커버. 마커 회전(방향표시) 깔끔. 유료 쿼터.
  - *Kakao Maps*: 국내 친숙, 길찾기. 커스텀 GeoJSON·대량 마커는 Leaflet보다 제약.
- 결정 포인트: **국내 등산로 표시 품질**이 중요하면 VWorld, **부드러운 벡터/3D·방향 회전**이 중요하면 Mapbox.

### 2.3 실시간 위치: Realtime Database (RTDB)
- 위치는 "최신값만 의미 있는" 고빈도 휘발성 데이터 → RTDB의 모델/요금에 적합.
- **비용 비교(30명·5초 주기·4시간 기준)**: 약 43,000 writes.
  - Firestore: 문서쓰기 과금(무료 20k/일 초과) → 이벤트마다 수만 write.
  - RTDB: 다운로드 용량 과금 + 동시연결 → 소량 payload라 훨씬 저렴·저지연.
- **접속 상태(presence)**: RTDB `onDisconnect`로 연결 끊김 시 자동 정리(끊김 표시에 활용).

### 2.4 영속 데이터: Firestore
- 구조적 쿼리/규칙/오프라인 지속성이 필요한 데이터(프로필·팀·경로·미션·사진메타·채팅).
- 클라이언트 오프라인 persistence 활성화 → 약신호에서 읽기/쓰기 큐잉.

### 2.5 파일: Cloud Storage  ⚠️ 추가 필요
- 사진·아바타 원본/썸네일 저장. (현재 `firebase.json`에 미설정 → 본 문서 6장 참고해 추가)
- 콘솔에서 Storage 활성화 + `storage.rules` 작성 필요.

### 2.6 서버 로직: Cloud Functions
- 사진 업로드 트리거 → **썸네일 생성**(sharp) → Firestore 메타 기록.
- **미션 완료 검증**: 클라이언트가 제출한 완료 요청을, 해당 시점 RTDB 위치/제출 증빙으로 서버에서 검증(부정 방지) 후 점수 반영.
- (이후) **FCM 푸시 알림**: 미션 등장, 팀 메시지, 안전 알림.

### 2.7 인증: Firebase Auth (게스트 + Google)
- **두 입장 경로를 동등하게 지원**한다(자세한 흐름 10장).
  - **게스트**: `signInAnonymously()` — 진입 마찰 0, 즉시 참여.
  - **Google**: `GoogleAuthProvider` — 재참여·다기기·기록 연속성.
- 게스트는 언제든 Google로 **계정 연결(업그레이드)** 가능 → uid·데이터 보존.
- 이벤트 초대 코드는 인증과 별개로 **이벤트 스코프**를 결정.

## 3. 데이터 모델

### 3.1 Realtime Database (라이브)
```
live/
  {eventId}/
    {uid}: {
      lat: number, lng: number,
      speed: number,      // m/s (또는 km/h 변환)
      heading: number,    // 0~360 deg
      accuracy: number,   // m
      battery: number,    // 0~1 (선택)
      ts: number          // epoch ms (serverTimestamp)
    }
presence/
  {eventId}/
    {uid}: { online: boolean, lastSeen: number }   // onDisconnect로 갱신
```

### 3.2 Firestore (영속)
```
users/{uid}
  displayName, photoURL(thumbnail), createdAt

events/{eventId}
  name, mountain, date, status(draft|live|ended),
  bounds{ne,sw}, joinCode, organizerUid, createdAt

events/{eventId}/members/{uid}
  displayName, photoURL, teamId, role(organizer|member), joinedAt

events/{eventId}/teams/{teamId}
  name, color, routeId, leaderUid, score

events/{eventId}/routes/{routeId}
  name, color, assignedTeamId,
  path: GeoJSON LineString            // [[lng,lat], ...]

events/{eventId}/missions/{missionId}
  type(arrive|photo|code), title, description,
  location: GeoPoint, radius(m), points,
  active(bool), order

events/{eventId}/completions/{completionId}
  missionId, uid, teamId, completedAt,
  proofPhotoId?, verified(bool)

events/{eventId}/photos/{photoId}
  uid, storagePath, thumbPath,
  location: GeoPoint?, caption, takenAt, createdAt

events/{eventId}/chat/{channelId}/messages/{messageId}
  uid, text, type(text|photo|location), createdAt
  // channelId = "all" 또는 teamId
```

### 3.3 Cloud Storage
```
events/{eventId}/photos/{uid}/{photoId}.jpg        // 원본
events/{eventId}/photos/{uid}/{photoId}_thumb.jpg  // 함수 생성 썸네일
avatars/{uid}.jpg                                  // 프로필 썸네일
```

## 4. 실시간 위치 처리

### 4.1 수집
- `navigator.geolocation.watchPosition({enableHighAccuracy:true})`.
- 디바이스가 주는 `coords.speed`/`coords.heading` 우선 사용.
- 없으면 직전 좌표와 비교해 **haversine 거리/시간 → 속도**, **방위(bearing) → 방향** 계산.

### 4.2 전송 스로틀링 (배터리/비용)
- 최소 주기(예 3s) + 최소 이동거리(예 10m) 조건 충족 시에만 write.
- 정지 상태(속도≈0)면 주기를 늘림(예 15~30s 하트비트).
- 오프라인이면 마지막 값만 보관, 재연결 시 1회 전송(과거값 폭주 방지).

### 4.3 표시
- 구독: `live/{eventId}` (또는 본/팀 필터). 마커는 부드럽게 보간 이동.
- 마커 = 아바타 + 방향 화살표(heading 회전) + 속도 라벨.
- `ts`가 N초 이상 오래되면 "끊김"(회색) 처리.
- 다수 마커는 클러스터링, "따라가기"는 지도 카메라가 대상 추적.

### 4.4 위치 권한 & 보안 컨텍스트 (웹 특성)
- **HTTPS 필수**: Geolocation은 secure context에서만 동작. Firebase Hosting은 HTTPS,
  로컬 개발은 `localhost`만 예외. 즉 사설 IP(`192.168.x`)로 폰 테스트 시 위치 권한이
  막히므로, 에뮬레이터 외부 접속 테스트는 ngrok 등 HTTPS 터널 사용.
- **권한 요청 타이밍**: 페이지 로드 즉시 요청하지 않는다. "왜 위치가 필요한지" 설명 화면
  → 사용자가 [위치 공유 시작] 누른 직후 `getCurrentPosition` 호출(사용자 제스처 컨텍스트).
  거부율을 낮추고 브라우저의 "차단" 학습을 방지.
- **권한 상태 추적**: `navigator.permissions.query({name:'geolocation'})` 로 granted/denied/prompt
  구분. `denied`면 마커를 "위치 꺼짐"으로 표시하고, 브라우저별 재허용 방법 안내(설정 딥링크 불가하므로 가이드 모달).
- **포그라운드 제약**: 웹은 백그라운드 위치 추적이 사실상 불가. 화면이 꺼지거나 탭이
  백그라운드면 `watchPosition`이 멈춤 → **Screen Wake Lock API**로 화면 유지,
  "앱을 켜둔 채로 등산" 안내. iOS Safari는 제약이 더 크므로 한계 명시 + 주기적 하트비트로 보완.
- **권한 거부/철회 대응**: 언제든 거부될 수 있다고 가정. 위치 없이도 지도/채팅/사진 열람은
  가능하게 graceful degradation. 재시도 버튼 제공.
- **정확도 처리**: `accuracy`가 큰(부정확) 표본은 무시하거나 신뢰도 낮음 표시.

### 4.5 실시간 전송 신뢰성
- **연결 상태 표시**: RTDB `.info/connected` 구독으로 온라인/오프라인 배지 노출.
- **자동 재연결**: RTDB SDK가 지수 백오프로 자동 재연결 — 끊김 동안 쌓인 마지막 위치만
  재전송(과거 표본 폭주 금지, 4.2의 스로틀과 결합).
- **오프라인 큐**: 위치는 "최신값 1개"만 유지(덮어쓰기). 사진·채팅은 Firestore 오프라인
  지속성 + 전송 대기열로 재연결 시 순차 동기화.
- **presence 정합성**: `onDisconnect()`로 끊김 시 `presence/{event}/{uid}.online=false`,
  `live` 노드의 stale 표시는 `ts` 기준으로 클라이언트가 판단(시계 차 보정 위해 serverTimestamp 사용).
- **백프레셔/배터리**: 이동거리·시간 조건부 전송, 정지 시 주기 확대, 고정밀 GPS는 필요 구간에서만.

## 5. 미션 / 지오펜스 흐름
1. 클라이언트가 현재 위치와 미션 위치 거리 계산 → 반경 진입 감지.
2. 미션 카드 노출 → 사용자가 수행(도착/사진/코드 입력).
3. 완료 요청을 **Cloud Function(callable)** 으로 전송.
4. 함수가 RTDB의 해당 사용자 최신 위치(또는 제출 증빙)로 반경 내 여부 재검증.
5. 통과 시 `completions` 기록 + 팀 `score` 트랜잭션 증가 → 리더보드 실시간 갱신.

## 6. 필요한 설정 변경 (Storage 추가)
`firebase.json`에 storage 추가:
```json
"storage": { "rules": "storage.rules" }
```
`storage.rules` (초안):
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /events/{eventId}/photos/{uid}/{file} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == uid
                   && request.resource.size < 10 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    match /avatars/{uid} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == uid;
    }
  }
}
```
> 콘솔에서 **Storage 활성화**와 **Firestore 데이터베이스 생성(리전 선택, asia-northeast3 서울 권장)** 도 필요.

## 7. 보안 규칙 원칙
- 모든 데이터는 **이벤트 스코프** + 로그인 필수.
- 위치(RTDB): 본인 경로만 write, 같은 이벤트 참여자만 read.
- 미션 정의: 클라이언트 read-only, 생성/수정은 주최자 또는 Functions.
- 완료/점수: 클라이언트 직접 쓰기 금지 → **Functions 경유**(부정 방지).
- 채팅: 본인 메시지만 write, 같은 이벤트/팀만 read.
- 이벤트 종료 시 RTDB `live/{eventId}` 정리(개인정보).

## 8. 비용/스케일 메모
- 30명 규모는 모든 서비스 무료~저비용 구간. 병목 없음.
- 주의 지점: 사진 용량(Storage/대역폭), 위치 write 빈도(스로틀로 제어).
- 더 큰 규모로 확장 시: RTDB 샤딩, 위치 batching, CDN 캐시 검토.

## 9. 기술적 리스크 & 대응
| 리스크 | 대응 |
|--------|------|
| 산 속 약/무신호 | 오프라인 큐, 타일 캐시, 마지막 위치 표시 |
| GPS 부정확/배터리 | 정확도 필터, 적응형 업데이트 주기 |
| 백그라운드 위치 제한(웹) | 화면 켜둠 안내, PWA wake-lock, 한계 명시 |
| 미션 위치 조작 | 서버 검증, 정확도/속도 이상치 필터 |
| 위치 프라이버시 | 이벤트 한정 공유, 종료 후 삭제, 동의 고지 |

## 10. 인증 & 계정 전환 (게스트 ↔ Google)

### 10.1 입장 화면
- 두 버튼: **[게스트로 시작]** / **[Google로 로그인]**.
- 어느 쪽이든 로그인 후 이벤트 초대 코드 입력 → 닉네임·썸네일 설정 → 참여.
- 로그인 지속성: `browserLocalPersistence`(기본) — 재방문 시 자동 로그인.

### 10.2 게스트(익명)
- `signInAnonymously()` → 임시 uid 발급. 이벤트 내 모든 기능 사용 가능.
- **한계**: 브라우저 데이터 삭제·다른 기기·시크릿 모드면 동일 신원 복구 불가.
  → 입장 시 "기록을 지키려면 Google 연결을 권장" 안내.
- 익명 계정은 일정 기간 미사용 시 정리 대상이 될 수 있음(데이터 영속성 보장 약함).

### 10.3 Google 로그인
- 모바일/PWA에서는 팝업이 막히는 경우가 많아 **`signInWithRedirect` 우선**(데스크톱은 팝업 가능).
- 콘솔에서 Google 제공자 활성화 + 승인된 도메인(Hosting 도메인) 등록 필요.
- 장점: 다기기·재참여 시 동일 신원, 과거 이벤트 기록 연속.

### 10.4 게스트 → Google 업그레이드 (핵심)
게스트가 활동 중 데이터를 잃지 않고 영구 계정으로 전환:
```ts
// 익명 세션 유지 상태에서
const cred = GoogleAuthProvider.credential(idToken); // 또는 linkWithPopup/Redirect
await linkWithCredential(auth.currentUser, cred);    // uid 보존, 데이터 그대로
```
- **충돌 처리**: 해당 Google 계정이 이미 존재하면 `auth/credential-already-in-use` 발생.
  → 정책 결정 필요(아래 오픈이슈). 기본안: "기존 계정으로 로그인" 안내 후,
  현재 게스트가 만든 이벤트 데이터는 **Function으로 기존 uid에 이관**(merge) 또는 폐기.

### 10.5 데이터 모델 영향
- `users/{uid}`, `members/{uid}`, `live/{uid}`, `photos.uid`, `chat.uid`, `completions.uid`
  모두 **uid 기준**. 업그레이드 시 uid가 보존되면 추가 마이그레이션 불필요(linkWithCredential의 이점).
- uid가 바뀌는 시나리오(계정 충돌로 다른 uid로 로그인)에서만 **이관 Function** 필요.
- `members`에 `isAnonymous`(bool) 플래그를 두어 UI에서 "게스트" 배지/업그레이드 유도 표시.

### 10.6 보안 규칙 영향
- 익명/Google 모두 `request.auth != null`이며 uid로 동일하게 권한 판정 → 규칙 분기 불필요.
- 단, "민감 작업(이벤트 생성/주최자 권한)"은 게스트 제한 여부를 정책으로 결정 가능
  (예: 이벤트 생성은 Google 계정만 허용).

### 10.7 오픈 이슈
- 게스트의 이벤트 **생성** 허용 여부(참여만 허용 vs 생성도 허용).
- 계정 충돌 시 데이터 **이관 vs 폐기** 정책.
- 추가 제공자(Kakao/Apple) 필요 여부 — 국내 사용자면 Kakao 수요 가능(OIDC 커스텀 연동).
