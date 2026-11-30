<div align="center">

# MOIT

**MEMORY를 잇다**

장소에 추억을 묻어 두면, 친구가 그곳에 가까워질수록 추억이 단계적으로 드러나는 **위치 기반 타임캡슐**

`SMTHON 해커톤 · 2026.11.21 – 11.22`

</div>

![MOIT 사용 흐름: 추억 묻기 → 근처 알림 받기 → 다가가기 → 추억 다시 만나기](assets/flow.jpg)

> [!NOTE]
> 해커톤이 끝나 배포 환경(Railway, Cloudflare)은 모두 내렸습니다. 각 저장소 README에 로컬 실행 방법이 있습니다.

## 어떤 서비스인가요

- 사진·영상·음성·글로 만든 추억을 **그 일이 있었던 장소**에 묻습니다.
- 친구는 **직접 그곳에 가야만** 추억을 열 수 있습니다. 가까워질수록 안개 → 정확한 위치 → 열기 순으로 드러납니다.
- 추억이 있다는 사실은 근처에 가서야 알게 됩니다. 묻었다는 알림도, 다른 사람의 추억 개수도 보여 주지 않습니다.

## 시연 영상

서울숲을 걸으며 친구의 추억을 400m → 200m → 100m 단계로 찾아가 여는 과정을 58초에 담았습니다.

<a href="https://github.com/MOIT-SMTHON/.github/blob/main/profile/assets/demo.mp4">
  <img src="assets/demo-poster.jpg" alt="MOIT 시연 영상 (58초)" />
</a>

## 가까이 갈수록 드러나는 추억

![거리에 따라 세 단계로 바뀌는 지도 화면](assets/stages.jpg)

| 친구와 캡슐 사이 거리 | 보이는 것 |
|---|---|
| 400m 밖 | 아무것도 보이지 않음 |
| 200 ~ 400m | 흐린 안개 원. "이 근처 어딘가에 있다"는 것만 표시 |
| 100 ~ 200m | 정확한 위치와 묻은 친구 공개 (아직 열 수 없음) |
| 100m 안 | 열기. 잠금이 있으면 질문이나 PIN |

## 주요 화면

### 🔓 그 자리에 가야 열리는 추억

근처 추억 목록에서 고른 캡슐이 100m 안에 들어오면 열 수 있습니다. 잠금이 걸려 있으면 친구만 아는 질문에 답해야 하고, 5번 틀리면 30분 동안 다시 시도할 수 없습니다.

![근처 추억 목록 → 잠금 질문 → 열리는 연출 → 열린 추억](assets/screens-open.jpg)

### ✏️ 지금 이 자리에 추억 묻기

사진 5장, 동영상 1개, 음성 1개와 글을 담을 수 있습니다. 위치는 현재 위치, 지도에 꽂은 핀, 카카오 장소 검색 중에서 고르고, 공개 범위(친구 전체 / 일부 친구 / 나만)와 잠금(질문 / 직접 쓴 질문 / 비밀번호)을 정합니다.

![묻을 위치 선택 → 사진과 글 → 잠금 설정](assets/screens-bury.jpg)

### 🏠 나의 기억 홈

지도 위에 홈 패널을 올려 두어, 지도를 보면서 바로 추억을 묻고 추억을 묻은 날을 달력으로 확인할 수 있습니다.

![로그인 → 지도와 홈 패널 → 추억 달력](assets/screens-home.jpg)

### 👥 친구와 함께 쌓는 기억

서로 팔로우하면 친구가 되고, 친구의 추억만 발견할 수 있습니다. 프로필에서 내가 묻은 추억과 내가 연 추억을 나눠 보고, 자주 쓰는 친구는 묶음으로 만들어 공개 대상으로 한 번에 고를 수 있습니다.

![내 프로필 → 내가 연 추억 → 알림 → 친구와 친구 묶음](assets/screens-social.jpg)

### 💌 다시 꺼내 보는 추억

한 번 연 추억은 거리와 상관없이 언제든 다시 볼 수 있습니다. 친구 프로필에서는 그 친구에게 받은 추억만 모아 보여 줍니다.

![생일 축하 추억 → 단골 카페 추억 → 친구 프로필](assets/screens-memory.jpg)

## 저장소

| 저장소 | 역할 | 스택 |
|---|---|---|
| [server](https://github.com/MOIT-SMTHON/server) | Spring Boot API, 거리 단계 판정, 잠금, 미디어 서명 URL | Java 21 · Spring Boot 4.2 · PostgreSQL 17 |
| [web](https://github.com/MOIT-SMTHON/web) | PWA, 카카오맵 지도 화면 (iPhone·Android 공용 화면) | React 19 · Vite 8 · TypeScript |
| [app](https://github.com/MOIT-SMTHON/app) | 안드로이드 앱 (웹뷰 + 백그라운드 지오펜스 알림) | React Native · Expo |

## 아키텍처

![MOIT 시스템 아키텍처](assets/architecture.jpg)

- 화면은 웹 하나로 만들고, 안드로이드 앱은 그 웹을 웹뷰로 띄워 **고정밀 위치·나침반·백그라운드 지오펜스**만 네이티브로 처리합니다.
- 미디어는 서버를 거치지 않고, 서버가 발급한 **서명 URL로 R2에 직접** 올리고 봅니다.

## 기술적으로 고민한 부분

| 고민 | 해결 | 자세히 |
|---|---|---|
| 프론트를 조작해 단계를 건너뛰지 못하게 | 클라이언트는 좌표만 보내고 거리·단계는 서버가 하버사인으로 계산 | [server](https://github.com/MOIT-SMTHON/server#1-거리-판정은-서버가-기준) |
| GPS 튐 때문에 도착하고도 못 여는 문제 | 열기 거리 `100m + min(GPS 오차, 30m)`, 조회와 열기가 같은 함수 사용 | [server](https://github.com/MOIT-SMTHON/server#2-gps-오차-보정-단-상한-있음) |
| 안개 원으로 실제 위치를 역추적하는 문제 | 원 중심을 50~150m 어긋나게 묻을 때 한 번만 정해 고정, 좌표는 응답에서 제외 | [server](https://github.com/MOIT-SMTHON/server#3-안개-단계에서-정확한-위치-숨기기) |
| 반경 검색 성능 | 위경도 사각형으로 인덱스를 타고, 남은 후보만 정확히 계산 | [server](https://github.com/MOIT-SMTHON/server#4-인덱스를-타는-반경-검색) |
| 추억이 많아져도 지도가 어지럽지 않게 | 목표 추억 하나의 원만 그리고, 나머지는 단계·거리순 목록으로 | [web](https://github.com/MOIT-SMTHON/web#기술적으로-고민한-부분) |
| 앱이 꺼져 있어도 근처 알림 | OS 지오펜스에 맡겨 배터리 절약, 100개 한도는 "다시 받기" 원으로 해결 | [app](https://github.com/MOIT-SMTHON/app#앱이-꺼져-있어도-오는-알림-지오펜스) |

## 기술 스택

| 영역 | 사용 |
|---|---|
| Backend | Java 21, Spring Boot 4.2, Spring Security (JWT), JPA, PostgreSQL 17, Flyway |
| Frontend | React 19, TypeScript, Vite 8, PWA, 카카오맵 JS SDK |
| Mobile | React Native, Expo, react-native-webview |
| Infra | Docker, Railway, Cloudflare Workers, Cloudflare R2, Web Push (VAPID) |
