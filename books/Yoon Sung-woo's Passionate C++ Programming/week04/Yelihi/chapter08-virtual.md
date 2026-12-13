## 1. 부모 타입의 포인터로 자식 객체를 가리킬 수 있나?

공개 상속에서는 기초 클래스(부모 클래스)의 포인터로 파생 클래스(자식 클래스)의 객체를 가리킬 수 있다. `BBB`가 `AAA`를 공개 상속하고, `CCC`가 다시 `BBB`를 공개 상속한다고 하자. `AAA*`는 직접 상속한 `BBB` 객체와 간접적으로 상속한 `CCC` 객체를 모두 가리킬 수 있다.

여기서 공개 상속이 필요한 이유는 `main()` 같은 외부 코드에서 `BBB*`를 `AAA*`로 바꾸기 때문이다. `BBB : public AAA`는 외부에서도 `BBB`를 `AAA`로 다룰 수 있게 한다. 이 선언을 `private AAA`나 `protected AAA`로 바꾸면 `BBB` 안에는 여전히 `AAA` 부분이 있지만, 외부의 `AAA* ptr = &b;`는 컴파일되지 않는다. 이 예제의 `CCC*`에서 `AAA*`로 변환할 때도 같은 공개 상속 경로를 이용한다.

```cpp
#include <iostream>

class AAA {
public:
    void CommonFunc() const { std::cout << "AAA::CommonFunc\n"; }
};

class BBB : public AAA {
public:
    void OnlyBbbFunc() const { std::cout << "BBB::OnlyBbbFunc\n"; }
};

class CCC : public BBB {};

int main() {
    BBB b;
    CCC c;

    AAA* ptr = &b;
    ptr->CommonFunc();
    // ptr->OnlyBbbFunc();  // 컴파일 오류

    ptr = &c;
    ptr->CommonFunc();
}
```

`ptr`이 실제로 `BBB` 객체를 가리킬 때도 `ptr->OnlyBbbFunc()`는 컴파일되지 않는다. 컴파일러는 `ptr`의 선언 타입인 `AAA*`를 기준으로 호출할 멤버를 찾는다. `CommonFunc()`는 `AAA`에 있지만 `OnlyBbbFunc()`는 `BBB`에만 있다.

> [!NOTE]
> **정적 타입과 동적 타입**
>
> `*ptr`을 코드에서 보면 `AAA` 타입의 객체를 다루는 표현이다. 이때 `AAA`를 **정적 타입**이라고 한다. 실제 객체가 `BBB`라면 **동적 타입**은 `BBB`다. 다음 절에서는 정적 타입에서 찾은 함수가 가상 함수일 때, 동적 타입이 호출에 어떤 영향을 주는지 살펴본다.

---

## 2. 가상 함수로 같은 요청에 다르게 응답하기

1절에서는 포인터를 통해 **어떤 함수를 호출할 수 있는지** 살펴봤다. 이제 호출할 수 있는 함수 중 **어느 클래스의 동작이 실행되는지** 살펴본다.

`Base`과 `Dog`에 같은 형태의 `Speak()`가 있다고 하자. `Base::Speak()`에 `virtual`이 없으면 `Base*`로 호출할 때는 `Base::Speak()`가 실행된다. 아래처럼 부모 함수에 `virtual`을 붙이면, `ptr->Speak()`를 호출했을 때 실제 객체가 개이면 `Dog::Speak()`가, 고양이면 `Cat::Speak()`가 실행된다.

```cpp
#include <iostream>

class Base {
public:
    virtual void Speak() const { std::cout << "Base speak\n"; }
};

class Dog : public Base {
public:
    void Speak() const override { std::cout << "Bark!\n"; }
};

class Cat : public Base {
public:
    void Speak() const override { std::cout << "Meow!\n"; }
};

int main() {
    Dog dog;
    Cat cat;
    const Base* ptr = &dog;
    ptr->Speak();  // Bark!

    ptr = &cat;
    ptr->Speak();  // Meow!
}
```

두 호출은 모두 `ptr->Speak()`지만, `ptr`이 가리키는 객체에 따라 출력이 바뀐다. 이를 **런타임 다형성**이라고 한다. 실행 중 실제 객체의 타입에 따라 호출할 함수를 고르는 방식을 **동적 바인딩**이라고 한다.

> [!NOTE]
> **오버라이드와 `override`**
>
> 자식 클래스에서 부모의 가상 함수 동작을 다시 정의하는 것을 **오버라이드**라고 한다. 자식 함수에 `override`를 붙이면 컴파일러가 이 함수가 부모의 가상 함수를 제대로 재정의하는지 확인한다. 예를 들어 위 코드에서 `Dog::Speak()`의 `const`를 빠뜨리면 컴파일 오류가 난다.

### 다형성을 쓰면 어떤 코드가 달라질까?

위 예제에서 `ptr->Speak()`를 호출하는 코드는 개의 울음소리와 고양이의 울음소리를 직접 고르지 않는다. 새 동물 타입을 추가할 때는 그 타입의 `Speak()`를 구현하고 호출하는 쪽에 객체를 전달한다. 그러면 `Base*`로 받아 `Speak()`를 호출하는 코드는 그대로 쓸 수 있다.

7장의 급여 집계에도 같은 방식을 적용할 수 있다. 집계 코드는 정규직이나 영업직의 계산식을 직접 알 필요 없이, `Employee`가 제공하는 `GetPay()`를 호출해 합계를 구한다. 새 직원 유형의 급여 계산법은 그 클래스에 추가하고, 어떤 직원을 만들고 집계에 넣을지는 객체를 준비하는 코드에서 정한다.

> [!NOTE]
> **의존성 역전 원칙(DIP)과의 연결**
>
> 급여 집계 코드와 직원별 급여 계산 코드가 모두 `Employee`의 공통 약속에 의존하도록 설계할 수 있다. 집계 코드는 `GetPay()`가 있다는 약속을 이용하고, 각 직원 클래스는 그 약속을 구현한다. 이렇게 상위 기능과 세부 구현이 공통 추상화에 의존하도록 하는 것이 의존성 역전 원칙이다. 가상 함수는 집계 코드가 이 약속을 통해 실제 직원의 계산을 실행할 수 있게 한다.

### 순수 가상 함수와 추상 클래스

원과 다른 도형은 모두 넓이를 구할 수 있지만, 넓이를 구하는 공식은 도형에 따라 다르다. 이때 `Shape`는 “도형은 `Area()`로 넓이를 알려 준다”는 약속을 정하고, 실제 계산은 `Circle` 같은 자식 클래스에 맡길 수 있다.

```cpp
#include <iostream>

class Shape {
public:
    virtual double Area() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
private:
    double radius;

public:
    explicit Circle(double r) : radius(r) {}

    double Area() const override {
        return 3.14 * radius * radius;
    }
};

int main() {
    Circle circle(2.0);
    const Shape& shape = circle;
    std::cout << shape.Area() << '\n';  // 12.56
}
```

`Area() const = 0`처럼 가상 함수 선언에 `= 0`을 붙이면 **순수 가상 함수**가 된다. `Shape`처럼 순수 가상 함수가 남아 있는 클래스는 **추상 클래스**다. `Shape shape;`로 객체를 직접 만들 수 없지만, `const Shape& shape = circle;`처럼 자식 객체를 부모 타입의 참조로 다룰 수 있다.

> [!NOTE]
> **자식 클래스에서 구현을 맡는다는 뜻**
>
> `Circle`에서 `Area()`를 구현했기 때문에 `Circle` 객체를 만들 수 있다. `Circle`에서 `Area()`를 오버라이드하는 선언 자체를 빼면 `Circle`도 추상 클래스로 남는다. 새 도형을 추가해도 `Shape` 참조로 넓이를 구하는 코드는 같은 `Area()`를 호출하면 된다.

---

## 3. 가상 소멸자와 부모 타입의 참조자

### 부모 타입의 포인터로 객체를 삭제하려면?

7장에서는 자식 객체를 소멸할 때 자식 부분부터 정리한 뒤 부모 부분을 정리한다는 순서를 살펴봤다. 이번에는 `new`로 만든 자식 객체를 **부모 타입의 포인터로 `delete`**하는 경우다. 위 `Shape`의 소멸자에 `virtual`이 붙어 있는 이유도 여기에 있다.

```cpp
#include <iostream>

class Base {
public:
    virtual ~Base() { std::cout << "~Base()\n"; }
};

class Derived : public Base {
public:
    ~Derived() override { std::cout << "~Derived()\n"; }
};

int main() {
    Base* object = new Derived();
    delete object;  // ~Derived() 다음 ~Base()
}
```

`object`의 타입은 `Base*`지만 실제 객체는 `Derived`다. `Base`의 소멸자가 가상 함수이므로 `Derived`의 소멸자부터 실행되고, 이어서 `Base`가 정리된다. 부모 소멸자가 가상 함수이면 자식 소멸자도 가상 함수다. 위 코드에서는 이를 `override`로 표시했다.

> [!NOTE]
> **가상 소멸자를 빼면 어떻게 되나?**
>
> 이 예제처럼 부모 포인터로 자식 객체를 삭제하는 코드에서 부모 소멸자가 가상 함수가 아니면 **정의되지 않은 동작**이 발생한다. 즉 C++은 어떤 결과가 나올지 보장하지 않는다.


### 부모 타입의 참조자로 자식 객체를 다룰 수 있나?

1절에서는 `AAA*`로 `BBB` 객체를 가리켰다. 공개 상속에서는 `AAA&` 참조자도 `BBB` 객체에 연결할 수 있다. 예를 들어 2절의 `main()`에서 `Dog dog;`를 만든 뒤 다음 두 줄을 실행하면 `Bark!`가 출력된다.

```cpp
const Base& ref = dog;
ref.Speak();  // Bark!
```

포인터와 마찬가지로, 어떤 멤버를 호출할 수 있는지는 참조자의 타입으로 판단한다. 호출하는 함수가 가상 함수라면 실제 객체에 맞는 동작이 실행된다.
