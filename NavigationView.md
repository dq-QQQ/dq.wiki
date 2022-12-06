# NavigationView 소개

네비게이션뷰는 스택 구조의 뷰 계층을 구조화하고 화면을 전환하는 등 UI를 구성할 때 사용하는 모듈이다. 

당근마켓을 예로들면 특정 상품을 누르면 해당 상품을 소개해주는 화면으로 전환된다. 

iOS 개발에서는 NavigationView로 상품들을 나열해놓은 화면, 상품 당 소개하는 화면들을 감싸면 이 화면들간의 상호작용을 할 수 있게 해준다.
  
애플 공식문서에서 NavigationView 설명을 보면 Deprecated라는 단어를 볼 수 있다. 

현재 SwiftUI의 최신버전에서는 지원을 하지 않는다는 얘기이다.

NavigationView의 가용버전은 iOS13부터 16.1까지의 기기이며 그렇다면 iOS16.2의 사용자부터는 NavigationView 가 들어간 앱을 사용하지 못하는 결과를 얻을 수 있다. 

이 때는 NavigationStack 혹은 NavigationSplitView를 사용해야 하는데 이 모듈들을 사용하면 iOS 16.1이전의 사용자는 사용을 할 수 없다.

# NavigationView 구현

이 모듈은 비동기적인 이벤트를 다루는 Combine이라는 프레임워크를 이용해서 해결을 하였다. Combine에 PassthroughSubject라는 모듈이 있다.

이 모듈은 Subject와 Subscriber라는 개념으로 접근을 하는데 Subject는 send 메서드를 이용하여 스트림에 값을 넣을 수 있는 주체이고, Subscriber는 다단계의 구조처럼 아래의 모듈들에게 한번에 브로드캐스트할 수 있다. 

따라서 MainViewHandler라는 클래스를 PassthroughSubject로 선언을 하면 해당 클래스로 감싸진 모듈들에게 비동기로 화면을 바꿀 수 있는 권한을 줄 수 있다.

화면이 바뀔 때마다 currentPage라는 변수의 값을 바꾸면서 해당 변수의 값이 바뀌었다고 아래 계층의 뷰들에게 알리는 형식으로 NavigationView를 구현하였다.

이러다보니 하위 화면에서 전체화면을 바꾸고 싶다면 NavigationView클래스를 인스턴스화 시킨 곳 즉 코드 계층 구조의 최상단으로 이동을 해야 하며 이는 코드의 구조를 복잡하게 만드는 원인이 된다.


