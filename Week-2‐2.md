### **Day 2 (24.02.13)**

#### 회의 개요
- 회의 주제
- 회의 안건
    - AlarmManager 모듈의 위치
    - 작업 확인

#### 회의 내용
- AlarmManager 모듈의 위치
    - Core Layer의 역할은 Infrastructure이기 때문에 실제 비즈니스 로직이 발생하는 곳은 DataLayer가 적절하다고 판단
- ✅ Core Layer 모듈화 구성 완료 ✅
- Tuist Resource 파일에 대한 설정 작업 수행
- Tuist 구성 작업 수행
---
### **Day 2 (24.02.13)**
#### 회의 개요
- 회의 주제
    - 디자인 시스템
- 회의 안건
    - ASAPKit 타겟 구성

#### 회의 내용
- ASAPKit 타겟 구성
    - uFeature 구조가 불필요
    - Single target 타입을 생성
    - Demo target을 추가하여 구현된 컴포넌트 테스트
- Demo 앱 Resource 구성
    - Demo 앱은 SceneDelegate가 필요 없을 것이라고 생각하여서 삭제
    - InfoPlist 값을 Target 생성에서 구성함.
- FrameWork와 Library 선택
    - 기존에 학습했던 내용대로 FrameWork를 기본으로 사용한다.
    - FrameWork에서 Static의 단점이 바이너리 사이즈가 늘어난다.
    - 하지만, 프로젝트의 크기가 영향을 끼치지 않을 것이라고 판단했다.