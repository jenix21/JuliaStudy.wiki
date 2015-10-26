http://learnxinyminutes.com/docs/julia/

### 타입 만들기

* type 정의하기

* type 인스턴스 만들기

* typeof() 함수로 타입을 얻어서 다른 인스턴스 만들기

> 구조체 스타일의 타입은 *구체적인 타입* 이라고 하고, 서브타입을 갖을 수 없다.
> 추상 타입은 서브타입을 갖을 수 있지만, 인스턴스는 만들 수 없다.

* 추상 타입 정의하기

> `subtypes()` 함수로 추상 타입의 서브타입들을 볼 수 있다. (어떻게 나열되나? 등록하나?)

> 모든 타입은 슈터 타입이 있으며, `super()` 함수로 알 수 있다.

* 서브 타입 만들기 (subtyping operator 를 사용한다)

> 타입 정의 밖에서 추가적인 생성자를 만들 수 있는데, outer constructor 라고 한다.
> 타입과 동일한 이름을 사용하며, 생성자를 디폴트로 사용할 값을 전달하여 호출한다.

* outer constructor 만들기

> inner constructor 를 정의하면, 디폴트 생성자를 사용할 수 없으며, 값을 제약할 때 사용할 수 있다.
> outer constructor 를 더 선호한다.

* inner constructor 만들기
