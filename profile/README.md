# 🪥 티스큐어 (TeethCure)

> **“양치를 통해 티스티스별을 구하자!”**  
> 아이에게는 즐거운 모험이, 일상에는 자연스러운 양치 습관이 되도록.

<br/>

<p align="center">
  <img src="https://raw.githubusercontent.com/TeethCure/TeethCure-Game/master/assets/readme/teethcure-mascot.png" width="170" alt="티스큐어 캐릭터" />
</p>

<strong>티스큐어(TeethCure)</strong>는 아이들의 양치 활동에 **카메라 기반 동작 인식과 게이미피케이션**을 결합한 **어린이 양치 도우미 서비스**입니다.

아이는 화면 속 가이드를 따라 양치하며 오염된 캐릭터를 정화하고, 구한 친구들과 티스티스별을 여행합니다. 양치가 끝난 뒤에는 물 뱉기 안내, 캐릭터와 사진 찍기, 캘린더 기록으로 이어져 매일의 성취를 눈으로 확인할 수 있습니다.

[📂 프로젝트 저장소](https://github.com/TeethCure/TeethCure-Game) · [📑 프로젝트 발표자료](https://canva.link/xbj7njegf40b3dn)

<br/>

## 🏆 Achievements

- 🏆 **삼성 청년 SW AI 아카데미 프로젝트 우수상**

<br/>

## 💡 기획 배경

### 양치 시간을, 기다려지는 시간으로

아이에게 양치는 반복적이고 지루한 일이 될 수 있습니다. 보호자는 아이가 양치에 잘 참여하는지, 마무리까지 따라 하는지 살펴야 합니다.

티스큐어는 <strong>“양치를 해야 하는 일에서, 하고 싶은 경험으로 바꾸자”</strong>는 생각에서 시작했습니다. 게임의 이야기와 보상, 눈으로 따라 하는 가이드를 연결해 아이가 양치에 스스로 참여할 동기를 만드는 것이 목표입니다.

| 우리가 주목한 점 | 티스큐어의 접근 |
| :--- | :--- |
| 양치가 지루하고 번거롭게 느껴져요 | 티스티스별을 구하는 이야기와 양치 게임 |
| 꾸준히 참여할 동기가 필요해요 | 캐릭터 정화와 수집 보상 |
| 양치 순서와 마무리를 따라가기 어려워요 | 양치 가이드와 물 뱉기 안내 |
| 작은 성취를 오래 기억하고 싶어요 | 캐릭터 사진과 날짜별 기록 |

<br/>

## 🗺️ 티스큐어의 모험은 이렇게 이어져요

![모험 선택, 양치 게임, 캐릭터 구출, 기록 쌓기로 이어지는 서비스 흐름](https://raw.githubusercontent.com/TeethCure/TeethCure-Game/master/assets/readme/service-journey.png)

아이 프로필을 선택하고 모험을 시작합니다. 양치 가이드와 물 뱉기 안내를 따라 미션을 마무리한 뒤, 캐릭터 보상과 사진·캘린더 기록으로 성취를 남깁니다.

<br/>

## 🔎 티스큐어 기능 살펴보기

### 1. 월드맵에서 시작하는 티스티스별 모험

거품, 과일, 수정, 구름, 치과 도시를 테마로 한 지역을 여행합니다. 모험할 지역과 캐릭터를 살펴보고 양치 미션에 참여합니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/TeethCure/TeethCure-Game/master/assets/readme/world-map.png" width="540" alt="티스티스별 월드맵 원화" />
</p>

<br/>

### 2. 가이드를 따라 즐기는 양치 게임

Android 카메라로 손과 얼굴의 랜드마크를 추적하고, 칫솔을 쥔 손의 형태와 입 주변 움직임을 추정합니다. 아이는 화면 속 가이드와 진행 상태를 보며 양치하고, 자신의 움직임이 게임에 반영되는 경험을 합니다.

- **손·얼굴 인식**: MediaPipe의 랜드마크를 활용한 동작 추정
- **양치 가이드**: 화면을 보며 따라 하는 양치 진행 안내
- **게임 피드백**: 진행 상태, 얼굴 필터와 파티클 효과

현재 구현은 손·얼굴 좌표를 이용해 양치 동작을 추정합니다. 실제 치아의 청결도나 모든 치아 면의 양치 여부를 판정하지는 않습니다.

<br/>

### 3. 오염된 캐릭터를 구하고, 친구를 모아요

양치 결과를 캐릭터의 변화로 보여줍니다. 오염된 캐릭터가 정화되는 모습으로 성취를 표현하고, 획득한 캐릭터는 컬렉션에서 확인할 수 있습니다.

<table>
  <tr><th>정화 전</th><th>정화 후</th></tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/TeethCure/TeethCure-Game/master/assets/readme/character-before.png" width="220" alt="정화 전 캐릭터 원화" /></td>
    <td align="center"><img src="https://raw.githubusercontent.com/TeethCure/TeethCure-Game/master/assets/readme/character-after.png" width="220" alt="정화 후 캐릭터 원화" /></td>
  </tr>
</table>

<br/>

### 4. 물 뱉기부터 사진과 캘린더까지

양치 후에는 물 뱉기 안내를 따라 마무리합니다. 구한 캐릭터와 함께 기념사진을 찍고, 아이 프로필별 갤러리와 캘린더에서 날짜별 기록을 돌아볼 수 있습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/TeethCure/TeethCure-Game/master/assets/readme/gargle-guide.png" width="180" alt="물 뱉기 안내에 사용하는 일러스트" />
</p>

> 캐릭터·월드맵·안내 이미지는 프로젝트에 사용한 원화입니다.

<br/>

## 💬 서비스 사용 후기

프로젝트 발표자료에 담긴 사용자 피드백입니다.

> “세균 없애는 걸 보고 더 열심히 했다”

> “양칫물 뱉는 걸 잘 따라했다”

게임 속 변화와 마무리 안내를 통해 아이가 양치 활동에 참여하는 모습을 확인했습니다.

<br/>

## 🏗️ 서비스 아키텍처

카메라 프레임의 랜드마크 추론과 양치 동작 분석은 **Android 앱에서 수행**합니다. **Spring Boot 백엔드**는 계정 인증, 프로필, 양치 기록, 지역·캐릭터 정보와 사진 업로드·조회를 담당합니다.

```mermaid
flowchart LR
    subgraph APP[Android 앱]
        CAMERA[CameraX] --> VISION[MediaPipe 손 · 얼굴 랜드마크]
        VISION --> ANALYZER[양치 동작 분석]
        ANALYZER --> UI[Jetpack Compose 게임 · 가이드]
        VISION --> FILTER[얼굴 필터 · Canvas 파티클]
        FILTER --> UI
        PHOTO[사진 촬영 · 갤러리 · 캘린더]
        UI --> PHOTO
        API[API Repository]
        UI --> API
        PHOTO --> API
    end
    API <-->|REST API · JWT| SERVER[Spring Boot]
    SERVER --> AUTH[계정 · 인증]
    SERVER --> PROFILE[프로필 · 양치 기록 · 사진]
    SERVER --> WORLD[지역 · 캐릭터 · 획득 상태]
    AUTH --> DB[(MySQL)]
    PROFILE --> DB
    WORLD --> DB
    PROFILE --> FILES[사진 파일 저장소]
```

<br/>

## 📂 저장소 구성 가이드

서비스 코드는 **[TeethCure-Game](https://github.com/TeethCure/TeethCure-Game)** 저장소에 모여 있습니다.

| 구성 | 주요 기술 | 역할 |
| :--- | :--- | :--- |
| **[Android 앱](https://github.com/TeethCure/TeethCure-Game/tree/master/teeth-cure/frontend)** | Kotlin, Jetpack Compose, CameraX, MediaPipe | 화면, 카메라 인식, 양치 게임, 캐릭터 필터, 사진·캘린더 |
| **[Backend](https://github.com/TeethCure/TeethCure-Game/tree/master/teeth-cure/backend)** | Java 21, Spring Boot, JPA, JWT, MySQL, Flyway | 계정·인증, 프로필, 양치 기록, 지역·캐릭터, 사진 API |
| **[프로젝트 자료](https://github.com/TeethCure/TeethCure-Game/tree/master/teeth-cure/exec)** | Markdown, SQL | 포팅 매뉴얼과 데이터베이스 테이블 구조 |
| **[조직 프로필](https://github.com/TeethCure/.github)** | Markdown | 서비스 소개와 프로젝트 팀원 안내 |

<br/>

## 🚀 기술 구현 포인트

### 1. 카메라 입력과 게임 진행의 연결

CameraX로 수신한 프레임에서 MediaPipe가 손·얼굴 좌표를 추출합니다. 손가락 끝·관절과 손목 사이 거리로 쥔 손 형태를 추정하고, 입 중심과 손의 상대 위치·움직임을 분석해 양치 게임에 반영합니다.

### 2. 얼굴 움직임을 따라가는 시각 효과

얼굴 랜드마크를 기준으로 필터의 위치·크기·회전을 보정합니다. Compose Canvas 기반 파티클 효과와 함께 움직임에 대한 시각적 피드백을 제공합니다.

### 3. 양치 경험을 이어 주는 프로필과 기록

프로필별 양치 기록과 사진을 관리하고, 캐릭터 컬렉션·갤러리·캘린더로 연결합니다. 한 번의 양치가 다음 모험을 시작할 이유가 되도록 경험을 구성했습니다.

<br/>

## 📑 프로젝트 문서

- [서비스 발표자료](https://canva.link/xbj7njegf40b3dn)
- [프로젝트 상세 README](https://github.com/TeethCure/TeethCure-Game#readme)
- [Android 포팅 매뉴얼](https://github.com/TeethCure/TeethCure-Game/blob/master/teeth-cure/exec/FE_PORTING_MANUAL.md)
- [Backend 포팅 매뉴얼](https://github.com/TeethCure/TeethCure-Game/blob/master/teeth-cure/exec/BE_PORTING_MANUAL.md)
- [데이터베이스 테이블 구조](https://github.com/TeethCure/TeethCure-Game/blob/master/teeth-cure/exec/backup_teeth-cure-db.sql)

<br/>

## 💁‍♂️ 프로젝트 팀원

**팀 매직포스 · 14기 대전 특화 프로젝트 B208**

| **AI/BE** | **AI/FE** | **PM/AI** | **FE** | **BE/Infra** | **FE/DA** |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="https://github.com/JeongSeong.png?size=120" width="100" height="100" alt="정성윤 프로필" /> | <img src="https://github.com/Dae12-Han.png?size=120" width="100" height="100" alt="김소원 프로필" /> | <img src="https://github.com/noachilles.png?size=120" width="100" height="100" alt="김은주 프로필" /> | <img src="https://github.com/SonGyuBeom.png?size=120" width="100" height="100" alt="손규범 프로필" /> | <img src="https://github.com/SeoYeonLee12.png?size=120" width="100" height="100" alt="이서연 프로필" /> | <img src="https://github.com/gahuily.png?size=120" width="100" height="100" alt="한가희 프로필" /> |
| [정성윤](https://github.com/JeongSeong) | [김소원](https://github.com/Dae12-Han) | [김은주](https://github.com/noachilles) | [손규범](https://github.com/SonGyuBeom) | [이서연](https://github.com/SeoYeonLee12) | [한가희](https://github.com/gahuily) |

아이들의 안전한 티스티스별 모험을 돕습니다.
