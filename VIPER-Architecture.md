## 1. VIPER 란 무엇인가?

- MVC, MVVM 등 다양한 IOS 아키텍처 패턴 중 하나.
- View, Interactor, Presenter, Entity, and Router의 약자.

### 1.1 VIPER의 구조
![](https://cdn-images-1.medium.com/max/1600/1*0pN3BNTXfwKbf08lhwutag.png)

- View : View의 역할은 사용자들에 의해 발생한 액션들을 Presenter에게 전달한다.

- Presenter : 발생한 액션에 필요한 데이터들을 Interactor에 요청하고, Interactor로 부터 가져온 데이터들을 보여주기 위해 View로 전달한다. 그리고 화면 전환을 위해 Router에게 요청을 한다.

- Interactor : Presenter로 부터 요청 받은 데이터들을 Data Store로 부터 받아오고, 받아온 데이터들을 가공하여서 Presenter에게 전달한다. 이러한 기능을 수행하기 위한 비지니스 로직들을 포함하고 있고, UI와 관련이 없어야 하고 독립적인 존재이어야 한다.

- Entity : 가공되지 않은 순수 데이터 객체이다.

- Router : 화면 전환을 위한 모든 네비게이션 로직을 가지고 있고, Presenter에서 요청한 다음 화면으로 이동시켜준다.