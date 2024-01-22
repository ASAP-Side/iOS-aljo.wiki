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