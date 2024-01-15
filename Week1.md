### **Day 1 (24.01.08)**

#### 1. URLRequest 생성 타입 관련 회의
- request, upload를 외부로 드러내지 않을꺼면 그냥 NetworkProvider에서 private method로 구현하면 되지 않을까?
    - 은닉화 Provider 객체를 사용할때, request와 upload는 내부로직으로 생각을 함.
    - private로 바꾸는 생각을 하게 됨.
    - 모듈화를 하는 과정을 거치게 된다면, internal로 사용해도 무방하다.
- Provider 객체가 static 메서드를 꼭 써야하는가?
    - 인스턴스를 만들지 않는 장점이 있을 것 같음
- RequestBehavior requestURLEncoded에서 destination을 받는다면 쿼리, 바디 등을 한번에 해결할 수 있음
    - 네이밍 신경써서 케이스를 더 쪼개자
- multipartForm을 만드는걸 router에서 할건가 Provider에서 할건가
    - 일단 외부에서 task에 multipartForm 타입을 전달하는 방식
    - multipartForm에 의존성이 강해지니까 Parameters를 사용하는 방법
    - Repository와 Infra의 입장에서는 Multi를 만든게 Infra가 맞을 것 같다.

### **Day 2 (24.01.09)**

#### APIClient static Method 관련 논의
- APIClient를 static 메서드로 해도 의존성 주입을 할 수 있다.
- 인스턴스 메서드로 하는 것이 더 일반적이라고 생각
- Test Code와 Mock한 객체를 구성하기 위해서 프로토콜을 활용하여서 의존성 주입이 가능하도록 해야 한다.

### **Day 3 (24.01.10)**

#### 알람 설정 관련 비즈니스 로직 회의
- 알람을  지우고, 설정하는 부분이 복잡하다고 느껴짐
  - 단순히 ViewModel에서 Infra에 직접 호출하다 보니 스트림이 복잡하다고 느껴짐
  - Domain Layer를 나누면 괜찮을 것이라고 판단

### **Day 5 (24.01.12)**
#### 모듈화 설계
![image](https://github.com/ASAP-Side/iOS-aljo/assets/52390923/bccd191d-00cf-4d86-ba92-ecc856a85fdb)

##### Feature
- Feature는 앱의 Flow를 기준으로 나뉜 모듈의 계층입니다.
- 사용 흐름에 따라 Home, DashBoard, Auth 등의 모듈이 포함됩니다.

##### Domain
- 앱에서 사용되는 비지니스 로직에 관련된 계층입니다.
- 실제 활용될 Alarm, Group, AppSetting과 관련된 모듈이 포함됩니다.

##### Data
- Core와 Domain의 의존성 분리를 위한 계층으로 정의하였습니다.
- 즉, Core와 Domain이 서로 알지 못하도록 하는 역할입니다.

##### Core
- 하드웨어와 가장 가까운 영역에서 동작하는 Layer로 정의했습니다.
- 네트워크 통신을 하거나 저장과 관련된 모듈을 구성하도록 하였습니다.

##### Shared
- 다양한 이름과 범주를 구분하는 것보다는 Uil성 모듈이 포함되는 것이 적절하다고 판단했습니다.
- 즉, Founation에서 발생하는 Extension, Log를 작성하기 위한 모듈을 포함시켰습니다.

##### Design System
- 디자인 시스템은 사용자 인터페이스를 구성하기 위한 모듈이다.
- 위의 레이어는 사용자에게 전달되어야 하는 데이터를 전달하는 책임을 갖는다.
- 하지만, Design은 데이터와 연관되지 않으며, 관심사를 가질 이유가 없기 때문에 Design에 대한 부분을 따로 설정 하였다.

##### Player의 위치는?
- Player라는 타입이 하드웨어와 가까운 것은 맞다고 판단
- 하지만, 앱을 사용하면서 알람 매니저가 다른 플레이어를 갖는 일은 없을 것으로 판단
- 그래서, 내부적으로 Player를 갖도록 설계하는 방법을 생각하였음.
- 추후, 다른 모듈에서 해당 객체가 필요한 경우가 있을 수 있으니 Foundation Layer 모듈로 분리