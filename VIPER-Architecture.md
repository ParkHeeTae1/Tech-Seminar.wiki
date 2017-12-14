## 1. VIPER 란 무엇인가?

- MVC, MVVM 등 다양한 IOS 아키텍처 패턴 중 하나.
- View, Interactor, Presenter, Entity, and Router의 약자.

### 1.1 VIPER의 구조
![](https://cdn-images-1.medium.com/max/1600/1*0pN3BNTXfwKbf08lhwutag.png)

- View : View의 역할은 사용자들에 의해 발생한 액션들을 Presenter에게 전달한다.

- Presenter : 발생한 액션에 필요한 데이터들을 Interactor에 요청하고, Interactor로 부터 가져온 데이터들을 보여주기 위해 View로 전달한다.

- Interactor : 

- Entity : 

- Router : 