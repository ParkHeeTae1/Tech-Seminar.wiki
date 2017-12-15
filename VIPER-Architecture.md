## 1. VIPER 란 무엇인가?

- MVC, MVVM 등 다양한 IOS 아키텍처 패턴 중 하나.
- View, Interactor, Presenter, Entity, and Router의 약자.


### 1.1 VIPER의 구조
![](https://cdn-images-1.medium.com/max/1600/1*0pN3BNTXfwKbf08lhwutag.png)

- View : View의 역할은 사용자들에 의해 발생한 액션들을 Presenter에게 전달한다.

- Presenter : 발생한 액션에 필요한 데이터들을 Interactor에 요청하고, Interactor로 부터 가져온 데이터들을 보여주기 위해 View로 전달한다. 그리고 화면 전환을 위해 Router에게 요청을 한다.

<img width="550" alt="presenter" src="https://user-images.githubusercontent.com/29560569/34027049-8e2e3ce4-e19d-11e7-980f-274b82272fae.png">

- Interactor : Presenter로 부터 요청 받은 데이터들을 DataManager로 부터 받아오고, 받아온 데이터들을 가공하여서 Presenter에게 전달한다. 이러한 기능을 수행하기 위한 비지니스 로직들을 포함하고 있고, UI와 관련이 없어야 하고 독립적인 존재이어야 한다.

<img width="550" alt="interator" src="https://user-images.githubusercontent.com/29560569/34027048-8e0035d8-e19d-11e7-9cdd-0469167a831c.png">

- Entity : 가공되지 않은 순수 데이터 객체이다.

<img width="272" alt="entity" src="https://user-images.githubusercontent.com/29560569/34027047-8dd06ff6-e19d-11e7-9d13-4ff69eee0321.png">

- Router : 화면 전환을 위한 모든 네비게이션 로직을 가지고 있고, Presenter에서 요청한 다음 화면으로 이동시켜준다.


### 1.2 VIPER의 장점

- 재사용성이 뛰어난 코드로 분리할 수 있다.
- 역할분담이 잘 되어진 구조이다.
- 기능별 테스트가 쉽다.

### 1.3 VIPER의 단점

- 많은 양의 클래스를 생성 해야한다.
- 유지보수의 비용이 많이 든다.