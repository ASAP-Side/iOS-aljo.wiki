## **Day 1 (24.01.22)**

### 회의 내용
#### 1. 프로젝트 관리 방안
- Notion을 통합하는 것은 이미 생성된 Github Board 활용성이 떨어짐
- Github Canvan Board만 활용하는 것으로 결정

#### 2. KeyChain 타입 구현 논의

![AJKeyChain](https://github.com/ASAP-Side/iOS-aljo/assets/52390923/964a38cf-ec8f-4fb3-80e1-052036f074e1)

- 프로토콜로 Observable 반환
- Upsert Method를 구현하기 위해서 내부에 add, update private 메서드 구현
    - result 처리를 위해 inout 매개변수를 생각함.
    - reference 타입 처럼 활용할 수 있는 장점 (실제, reference 타입을 사용하는 것은 아님)
    - result라는 변수에 반복적으로 할당하는 코드를 삭제할 수 있음
---
## **Day 2 (24.01.23)**

## 회의 개요

- 회의 주제
    - UserDefaults 타입 구현
- 회의 안건
    - KeyValueStorage에 대한 타입 설계

## 회의 내용
![AJUserDeafults](https://github.com/ASAP-Side/iOS-aljo/assets/85005933/0875e1da-969f-4583-b686-935780f587a4)

### UserDefaults.rx를 사용하지 않은 이유

- UserDefault.rx는 KVO를 활용하여서 데이터를 전달하고 있다.
- KVO를 동작시키는 것은 불필요한 작업이라고 생각
- 또한, 추가적인 KeyValueStorage에 대한 의존성이 생길 수 있기 때문에 타입을 설계
---
## **Day 3 (24.01.24)**

### Tuist 관련 작업 수행

### 경민
- Tuist + Xcode Cloud를 활용한 CI 오류 원인 파악
- Custom Script 생성 및 적용

### 태영
- Module scaffold Templete 수정
    - target attribute 삭제
    - stencil 파일 수정
- Project app 메서드 수정
    - targets 배열로 변경
---
## **Day 4 (24.01.25)**
## 회의 개요

- 회의 주제
    - AlarmScheduler 타입 설계
- 회의 안건
    - AlarmSchedule을 담당하는 타입 설계
    - Design System 구현 시기 및 중요 사항 파악

## 회의 내용

- AlarmScheduler를 생성 완료
  ![AJAlarm](https://github.com/ASAP-Side/iOS-aljo/assets/52390923/adf4f113-1080-4ad4-b935-e98d7821a3c0)

- Design System 내에서 중요한 사항을 파악
    - Calender View
    - 다양한 요소가 들어갈 수 있는 통합 List뷰
    - 라디오 버튼
    - 공유된 이미지만 받아 올 수 있는 ImagePickerView