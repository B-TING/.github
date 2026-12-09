<div align="center">

<img src="../media/brand/bu-ting-service-thumbnail.png" width="430" alt="BU-TING 서비스 대표 이미지">

**혼자 와도, 둘이 와도 재밌는 부산, 부팅 (BU-TING)**

![React Native](https://img.shields.io/badge/React_Native-Mobile-61DAFB?style=flat-square&logo=react&logoColor=111827)
![Next.js](https://img.shields.io/badge/Next.js-Frontend-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-Backend-6DB33F?style=flat-square&logo=spring&logoColor=white)

[Mobile](https://github.com/B-TING/BU-TING-Mobile) · [Frontend](https://github.com/B-TING/bu-ting-web-frontend) · [Backend](https://github.com/B-TING/bu-ting-backend)

</div>

---

## 프로젝트 소개

> 부산을 처음 방문한 사람도, 부산을 잘 아는 사람도 자기 취향에 맞는 여행을 쉽게 만들고 즐길 수 있도록 돕습니다.

**BU-TING은 부산의 관광지·식당·축제·이벤트를 한곳에서 탐색하고, 친구와 함께 여행을 계획하며, 여행의 순간을 기록하는 서비스입니다.**
여행 성향과 일정 정보를 바탕으로 AI 여행 플래너를 이용하고, 동행인을 초대해 일정을 함께 수정할 수 있습니다. 여행 중에는 방문 체크와 후기를 남기고, 다른 여행자의 여행기와 피드를 보며 새로운 부산을 발견합니다.

## 개발 목적

부산 여행 정보와 여행 계획·동행·현장 경험·후기 작성을 하나의 흐름으로 연결해 여행 준비부터 여행 후 기록까지 이어지는 경험을 제공합니다.

- 여행 성향과 목적에 맞는 부산 여행 계획
- 지도·일정·가계부·동행인 초대 통합
- 관광지 방문 인증과 여행 후기 기록
- 부산 관광 데이터와 지도 기반 정보 제공
- 구역별 현장 인증 이벤트를 통한 부산 탐방

## 서비스 기능

| 기능 | 설명 |
| --- | --- |
| AI 여행 플래너 | 여행 정보와 성향을 바탕으로 일정을 생성하거나 직접 작성 |
| 일정·동행 관리 | 지도, 목적지 정보, 가계부를 관리하고 링크·QR로 동행인 초대 |
| 여행기·피드 | 방문 체크, 사진·태그·별점 후기 작성과 다른 여행기 탐색 |
| 현장 인증 이벤트 | 부산 구역별 채팅과 GPS·앱 카메라 미션 인증, 앨범·배지 획득 |
| 부산 관광정보 | 관광지·식당·축제·물품보관소 검색 및 상세 정보 확인 |
| 웹 서비스·이벤트 관리 | 서비스 소개와 관광정보 제공, 운영자의 이벤트 관리 |

## 서비스 화면

### 메인 화면

<img src="../media/screenshots/mobile/home.png" width="240" alt="BU-TING 메인 화면">

### 여행 플래너

| 여행 일정 지도 | 여행기 작성 | 여행기 상세 | 여행 계획 가져오기 |
| :---: | :---: | :---: | :---: |
| <img src="../media/screenshots/mobile/trip-map.png" width="170" alt="여행 일정 지도 화면"> | <img src="../media/screenshots/mobile/travelogue-write.png" width="170" alt="여행기 작성 화면"> | <img src="../media/screenshots/mobile/travelogue-detail.png" width="170" alt="여행기 상세 화면"> | <img src="../media/screenshots/mobile/trip-import.png" width="170" alt="여행 계획 가져오기 화면"> |

### 구역 인증 이벤트

| 구역 채팅 | 구역 이벤트 | 현장 인증 | 이벤트 인증 목록 |
| :---: | :---: | :---: | :---: |
| <img src="../media/screenshots/mobile/zone-chat.png" width="170" alt="구역 채팅방 화면"> | <img src="../media/screenshots/mobile/zone-event.png" width="170" alt="구역 이벤트 화면"> | <img src="../media/screenshots/mobile/onsite-verification.png" width="170" alt="현장 인증 안내 화면"> | <img src="../media/screenshots/mobile/event-album.png" width="170" alt="이벤트 인증 피드 목록 화면"> |

### 여행 정보 제공

| 장소 찾기 | 관광지 상세 | 축제 캘린더 | 물품보관소 정보 |
| :---: | :---: | :---: | :---: |
| <img src="../media/screenshots/mobile/place-search.png" width="170" alt="부산 장소 찾기 화면"> | <img src="../media/screenshots/mobile/place-detail.png" width="170" alt="관광지 상세 화면"> | <img src="../media/screenshots/mobile/festival-calendar.png" width="170" alt="부산 축제 캘린더 화면"> | <img src="../media/screenshots/mobile/luggage-storage.png" width="170" alt="물품보관소 상세 정보 화면"> |

## 저장소

- [BU-TING-Mobile](https://github.com/B-TING/BU-TING-Mobile) - React Native 모바일 앱
- [bu-ting-web-frontend](https://github.com/B-TING/bu-ting-web-frontend) - 웹 프론트엔드
- [bu-ting-backend](https://github.com/B-TING/bu-ting-backend) - 백엔드 API

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Mobile | React Native · TypeScript · Zustand · React Navigation · NativeWind |
| Frontend | Next.js (App Router) · TypeScript · Tailwind CSS · shadcn/ui · TanStack Query · Zustand · next-intl |
| Backend | Java 25 · Spring Boot 4.0.6 · Spring MVC · Spring Security · OAuth2 Client · Spring Data JPA · Hibernate · Flyway · PostgreSQL · STOMP/WebSocket · AWS SDK v2 S3 · Gradle Kotlin DSL |

## 팀원 소개

| GitHub 계정 | 담당 영역 |
| :---: | --- |
| [kchun0513](https://github.com/kchun0513) | Mobile |
| [rhcharles0](https://github.com/rhcharles0) | Backend |
| [GJYeon](https://github.com/GJYeon) | Backend |
| [JuYoung Kim](https://github.com/1juyoung) | Frontend |
| [mendi5603](https://github.com/mendi5603) | Frontend |

---
<div align="center">

**BU-TING — 혼자 와도, 둘이 와도 재밌는 부산**

</div>
