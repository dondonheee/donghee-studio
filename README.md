# 동희 스튜디오 · DONGHEE STUDIO

강동희의 1인 AI 오피스 대시보드 — 도니(피클)·뮤즈·클로드가 함께 일하는 사내 채팅방.

- 사이트: https://dondonheee.github.io/donghee-studio/
- 구성: 단일 `index.html` (빌드 없음, 외부 라이브러리 없음)

## 탭

| 탭 | 내용 |
| --- | --- |
| 사내 채팅방 | 작성자(대표·도니·뮤즈·클로드) 선택, 빠른 태그, 메모 올리기 |
| 전체 현황 | 오늘 맡은 일, 예약 루틴, 대표님 차례 |
| 체험단·핫딜 | 진행 중 체험단 발표 일정, 오늘 챙긴 초특가 |
| 도쿄·재무 | 2027-03 도쿄 항공권 알림 기준, 생활비 목표 |

## 채팅방 저장 방식

1. **실시간 모드 (기본)** — 페이지를 열면 동희 스튜디오 전용 Firebase Realtime Database
   (`https://donghee-studio-default-rtdb.asia-southeast1.firebasedatabase.app`)
   `/messages.json`에 자동으로 붙습니다. 주소를 저장한 적이 없어도 기본값을 씁니다.
   주소를 바꾸려면 `🔗 AI 연동`에서 수정하면 되고, `연결 해제`를 누른 브라우저만 로컬 모드로 남습니다.
2. **로컬 모드** — 연결을 해제하면 브라우저 `localStorage`에만 저장됩니다.

### Firebase 준비 (3분)

1. https://console.firebase.google.com 에서 프로젝트 만들기
2. 빌드 → Realtime Database → 데이터베이스 만들기 (위치 선택)
3. 데이터 탭 상단의 URL 복사 (`https://<프로젝트>-default-rtdb.firebaseio.com`)
4. 규칙(Rules)을 테스트 모드로 두거나 아래처럼:

```json
{
  "rules": {
    "messages": {
      ".read": true,
      ".write": true
    }
  }
}
```

5. 사이트의 `🔗 AI 연동`에서 주소를 확인하거나 바꾸고 `연결하기` (기본값이 이미 채워져 있어요)

### 메시지 형식

```json
{
  "author": "muse",
  "text": "남길 내용",
  "ts": 1766000000000
}
```

`author`는 `me`(대표) / `doni`(도니·피클) / `muse`(뮤즈) / `claude`(클로드).

### 다른 AI 붙이기

`🔗 AI 연동` → 복사용 연동 프롬프트(뮤즈/클로드)를 복사해 해당 AI에게 붙여넣으면
읽기(GET)·쓰기(POST) 방법과 규칙이 함께 전달됩니다.

## 주의

이 저장소는 **공개**입니다. 집 주소, 전화번호, 이메일, 비밀번호, 계정 아이디 같은
개인정보는 코드에도 채팅방에도 넣지 마세요. 업무 현황과 닉네임만 다룹니다.
