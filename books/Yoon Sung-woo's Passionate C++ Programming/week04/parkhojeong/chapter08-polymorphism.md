# 4주차 — Chapter 08

## Chromium의 Checkbox와 RadioButton으로 이해하는 C++ 다형성

지난 장에서는 `Checkbox`와 `RadioButton`의 상속 관계를 살펴봤다. `Checkbox`는 선택 상태를 관리하고, `RadioButton`은 같은 그룹에서 하나의 항목을 선택하도록 동작을 확장했다.

이번에는 객체를 사용하는 쪽으로 시선을 옮겨 보자.

> `RadioButton` 객체를 `Checkbox` 타입으로 다루면서 선택 상태를 변경하면, 어느 클래스의 함수가 실행될까?

이 질문을 따라가며 객체 포인터, 가상 함수, 가상 소멸자와 참조자를 살펴본다.

### 08-1 객체 포인터의 참조관계

#### 포인터의 타입과 객체의 타입은 다를 수 있다

`public` 상속에서는 파생 클래스 객체를 기본 클래스 포인터로 가리킬 수 있다.

```cpp
class Base {};

class Derived : public Base {};

int main() {
    Derived object;
    Base* ptr = &object;
}
```

여기서는 두 가지를 구분해야 한다.

- `ptr`의 타입은 `Base*`다.
- 실제로 가리키는 객체는 `Derived`다.

포인터를 `Base*`로 선언했다고 해서 원래 객체가 `Base` 객체로 바뀌는 것은 아니다. `Derived` 객체의 기본 클래스 부분을 통해 접근하는 것이다.

Chromium에서 살펴본 관계도 여기에 해당한다.

```cpp
class VIEWS_EXPORT RadioButton : public Checkbox {
```

따라서 `RadioButton` 객체는 `Checkbox*`로 가리킬 수 있다. 아래는 이 관계를 설명하기 위한 코드다.

```cpp
// Chromium 사용 환경을 전제로 한 설명용 코드
views::RadioButton radio(u"항목", 1);
views::Checkbox* checkbox = &radio;
```

#### 포인터 타입은 사용할 수 있는 인터페이스를 결정한다

파생 객체를 가리킨다고 해서 파생 클래스의 모든 기능을 기본 클래스 포인터로 호출할 수 있는 것은 아니다.

```cpp
class Base {
public:
    void Common() {}
};

class Derived : public Base {
public:
    void OnlyDerived() {}
};

int main() {
    Derived object;
    Base* ptr = &object;

    ptr->Common();          // 가능
    // ptr->OnlyDerived(); // 컴파일 오류
}
```

컴파일러는 `ptr`의 타입인 `Base*`를 기준으로 호출할 멤버를 찾는다. `Base`에는 `OnlyDerived()`가 선언되어 있지 않으므로 해당 호출을 허용하지 않는다.

**실제 객체가 어떤 타입인지와, 현재 표현식으로 어떤 인터페이스를 사용할 수 있는지는 별개의 문제다.**

반대 방향의 변환도 자동으로 허용되지 않는다.

```cpp
Base base;
// Derived* ptr = &base;  // 컴파일 오류
```

모든 `Derived` 객체에는 `Base` 부분이 있지만, 모든 `Base` 객체가 `Derived`인 것은 아니기 때문이다.

#### 같은 이름의 함수가 있다면?

이번에는 두 클래스에 같은 이름의 함수를 정의해 보자.

```cpp
#include <iostream>

class Base {
public:
    void Print() const {
        std::cout << "Base\n";
    }
};

class Derived : public Base {
public:
    void Print() const {
        std::cout << "Derived\n";
    }
};

int main() {
    Derived object;

    object.Print();  // Derived

    Base* ptr = &object;
    ptr->Print();    // Base
}
```

`Print()`가 가상 함수가 아니므로 `ptr->Print()`는 포인터의 타입을 기준으로 `Base::Print()`를 호출한다.

그렇다면 기본 클래스 포인터를 사용하면서도 실제 객체에 맞는 함수를 호출하려면 어떻게 해야 할까?

### 08-2 가상함수(Virtual Function)

#### virtual로 호출 방식을 바꾸기

기본 클래스의 함수에 `virtual`을 붙여 보자.

```cpp
#include <iostream>

class Base {
public:
    virtual void Print() const {
        std::cout << "Base\n";
    }
};

class Derived : public Base {
public:
    void Print() const override {
        std::cout << "Derived\n";
    }
};

int main() {
    Derived object;
    Base* ptr = &object;

    ptr->Print();  // Derived
}
```

이번에는 `Derived::Print()`가 호출된다.

기본 클래스에서 가상 함수로 선언한 함수를 파생 클래스가 재정의하면, 기본 클래스 포인터나 참조자를 통한 가상 호출에서도 실제 객체에 맞는 구현이 실행된다.

앞 절과 연결하면 다음처럼 정리할 수 있다.

> 포인터 타입은 사용할 인터페이스를 정하고, 가상 호출은 실제 객체에 맞는 구현을 선택한다.

#### override는 재정의 의도를 검사한다

파생 클래스에서 가상 함수를 재정의할 때는 `override`를 붙이는 것이 좋다.

```cpp
void Print() const override;
```

`override`는 “이 함수는 기본 클래스의 가상 함수를 재정의한다”는 의도를 컴파일러가 검사하도록 한다.

예를 들어 `const`를 실수로 빠뜨리면 다음 코드는 컴파일 오류가 발생한다.

```cpp
class Base {
public:
    virtual void Print() const {}
};

class Derived : public Base {
public:
    void Print() override {}  // 오류: 기본 함수와 const 여부가 다르다
};
```

`override`가 없다면 의도했던 재정의에 실패한 채 별개의 함수를 선언할 수 있다. `override`는 이런 실수를 발견하는 데 도움이 된다.

가상 함수라는 성질은 파생 클래스에도 이어진다. 파생 클래스에서 `virtual`을 다시 적어야만 가상 함수가 되는 것은 아니다.

#### 다형성은 같은 인터페이스로 다른 동작을 사용하는 것이다

객체마다 다른 동작을 수행하도록 만들고 싶다고 해 보자.

```cpp
#include <iostream>

class Animal {
public:
    virtual ~Animal() = default;

    virtual void Speak() const {
        std::cout << "소리를 낸다\n";
    }
};

class Dog : public Animal {
public:
    void Speak() const override {
        std::cout << "멍멍\n";
    }
};

class Cat : public Animal {
public:
    void Speak() const override {
        std::cout << "야옹\n";
    }
};

void MakeSound(const Animal& animal) {
    animal.Speak();
}

int main() {
    Dog dog;
    Cat cat;

    MakeSound(dog);  // 멍멍
    MakeSound(cat);  // 야옹
}
```

`MakeSound()`는 전달받은 객체가 `Dog`인지 `Cat`인지 직접 구분하지 않는다. `Animal` 인터페이스의 `Speak()`를 호출할 뿐이다.

실제로 실행되는 동작은 전달받은 객체에 따라 달라진다. 이것이 이 장에서 다루는 다형성이다.

예제의 가상 소멸자는 다음 절에서 설명한다.

#### 순수 가상 함수와 추상 클래스

기본 클래스에서 공통 인터페이스만 정하고, 구체적인 동작은 파생 클래스가 제공하도록 만들 수도 있다.

```cpp
class Animal {
public:
    virtual ~Animal() = default;
    virtual void Speak() const = 0;
};
```

가상 함수 선언 뒤의 `= 0`은 순수 가상 함수를 나타낸다.

이처럼 순수 가상 함수가 남아 있는 클래스는 추상 클래스이며, 해당 타입의 객체를 직접 생성할 수 없다.

```cpp
// Animal animal;  // 컴파일 오류
```

파생 클래스가 구체적인 객체로 사용되려면 상속받은 순수 가상 함수들에 대한 구현을 제공해야 한다. 중간 기본 클래스에서 이미 재정의한 함수는 다시 구현하지 않아도 된다.

추상 클래스는 여러 객체가 공통으로 제공해야 하는 인터페이스를 표현할 때 유용하다.

#### Chromium의 SetChecked()로 연결하기

앞서 확인한 Chromium 코드에서 `Checkbox`는 다음과 같이 선언한다.

```cpp
// Checkbox
virtual void SetChecked(bool checked);
```

`RadioButton`은 이 함수를 재정의한다.

```cpp
// RadioButton
void SetChecked(bool checked) override;
```

따라서 다음 설명용 코드의 호출은 `RadioButton::SetChecked()`로 연결된다.

```cpp
views::RadioButton radio(u"항목", 1);
views::Checkbox* checkbox = &radio;

checkbox->SetChecked(true);
```

호출하는 쪽은 `Checkbox` 인터페이스를 사용하지만, 실제 객체가 라디오 버튼이므로 라디오 버튼의 선택 규칙이 적용된다.

이 재정의가 없다면 해당 호출은 기본 클래스의 구현을 사용하므로 라디오 버튼만의 그룹 선택 처리를 수행하지 않는다.

#### 기본 클래스 구현을 명시적으로 호출하기

`RadioButton::SetChecked()`는 그룹 내 다른 버튼의 선택을 해제한 뒤 다음 코드를 실행한다.

```cpp
Checkbox::SetChecked(checked);
```

`Checkbox::`처럼 클래스 이름을 명시하면 해당 기본 클래스 구현을 직접 호출한다. 이 호출에서는 가상 호출을 통한 구현 선택이 일어나지 않는다.

이렇게 두 역할을 연결한다.

```text
Checkbox*를 통한 SetChecked(true)
    ↓ 가상 호출
RadioButton::SetChecked(true)
    ↓ 그룹 선택 규칙 처리
Checkbox::SetChecked(true)
    ↓ 기본 클래스의 상태 변경 처리
```

파생 클래스는 달라지는 동작을 구현하고, 기본 클래스가 이미 제공하는 처리는 명시적으로 호출해 활용한다.

### 08-3 가상 소멸자와 참조자의 참조 가능성

#### 객체를 삭제할 때도 실제 타입이 중요하다

기본 클래스 포인터로 파생 객체의 함수를 호출하는 것처럼, 기본 클래스 포인터를 통해 객체를 삭제하는 상황도 생긴다.

이 경우에는 기본 클래스 소멸자가 가상인지 확인해야 한다.

```cpp
#include <iostream>

class Base {
public:
    virtual ~Base() {
        std::cout << "Base 소멸\n";
    }
};

class Derived : public Base {
public:
    ~Derived() override {
        std::cout << "Derived 소멸\n";
    }
};

int main() {
    Base* ptr = new Derived;
    delete ptr;
}
```

예상 출력은 다음과 같다.

```text
Derived 소멸
Base 소멸
```

가상 소멸자를 통해 파생 클래스의 소멸자부터 실행되고, 이어서 기본 클래스의 소멸자가 실행된다.

이 예제처럼 기본 클래스 포인터로 파생 객체를 `delete`할 때 기본 클래스 소멸자가 비가상이면 **정의되지 않은 동작**이다.

단순히 “기본 클래스 소멸자만 호출된다”고 이해해서는 안 된다. 프로그램의 동작 자체가 보장되지 않는 상황이다.

#### 스마트 포인터도 소멸자 설계를 대신하지 않는다

일반적인 소유권 관리는 직접 `new`와 `delete`를 작성하기보다 스마트 포인터를 사용하는 편이 편리하다.

```cpp
#include <memory>

class Base {
public:
    virtual ~Base() = default;
};

class Derived : public Base {};

int main() {
    std::unique_ptr<Base> object = std::make_unique<Derived>();
}
```

하지만 기본 삭제자를 사용하는 `std::unique_ptr<Base>`도 결국 `Base*`를 통해 객체를 삭제한다. 따라서 이런 형태로 파생 객체를 소유하려면 기본 클래스에 가상 소멸자가 필요하다.

스마트 포인터는 삭제 시점을 관리하지만, 올바른 삭제를 위한 클래스 설계까지 자동으로 해결하지는 않는다.

#### 참조자도 기본 클래스 인터페이스를 사용할 수 있다

포인터뿐 아니라 참조자도 파생 객체를 기본 클래스 타입으로 다룰 수 있다.

```cpp
Derived object;
Base& ref = object;
```

앞서 `MakeSound(const Animal& animal)` 예제에서도 같은 원리를 사용했다.

참조자를 통한 가상 함수 호출 역시 실제 객체에 맞는 구현으로 연결된다.

```cpp
Dog dog;
const Animal& animal = dog;

animal.Speak();  // Dog::Speak()
```

다만 참조자를 만들었다고 객체의 소유권이 이전되는 것은 아니다. 이 예제에서 `dog`는 자신의 범위가 끝날 때 소멸한다.

#### 값으로 전달하면 객체 슬라이싱이 발생할 수 있다

기본 클래스 타입으로 값을 전달하는 경우는 포인터나 참조자를 전달하는 경우와 다르다.

```cpp
#include <iostream>

class Base {
public:
    virtual ~Base() = default;

    virtual void Print() const {
        std::cout << "Base\n";
    }
};

class Derived : public Base {
public:
    void Print() const override {
        std::cout << "Derived\n";
    }
};

void ByReference(const Base& object) {
    object.Print();
}

void ByValue(Base object) {
    object.Print();
}

int main() {
    Derived object;

    ByReference(object);  // Derived
    ByValue(object);      // Base
}
```

`ByReference()`는 원래 `Derived` 객체를 참조한다.

반면 `ByValue()`는 전달받은 객체의 기본 클래스 부분을 복사해 새로운 `Base` 매개변수 객체를 만든다. 파생 클래스 부분은 전달되지 않는다. 이를 **객체 슬라이싱**이라고 한다.

`ByValue()` 안에서도 `Print()`는 가상 함수다. 다만 그곳의 객체 자체가 `Base`이므로 `Base::Print()`가 실행된다.

다형성을 유지하며 기존 객체를 사용하려면 포인터나 참조자로 전달해야 하는 이유다.

### 08-4 Chromium 코드 분석 프로젝트

이번 실습에서는 지난 장에서 확인한 Chromium의 상속 구조를 함수 호출 관점에서 다시 읽는다. `Checkbox`와 `RadioButton`의 선언과 구현을 따라가며 가상 함수 호출과 기본 클래스 구현의 명시적 호출을 구분한다.

#### 1. 선언에서 호출 규칙 찾기

먼저 다음 두 파일을 비교한다.

```text
ui/views/controls/button/checkbox.h
ui/views/controls/button/radio_button.h
```

확인할 항목은 다음과 같다.

- `Checkbox::SetChecked()`의 `virtual`
- `RadioButton::SetChecked()`의 `override`
- 두 함수의 매개변수와 반환형

#### 2. 재정의된 구현 따라가기

다음 파일에서 `RadioButton::SetChecked()`를 읽는다.

```text
ui/views/controls/button/radio_button.cc
```

함수의 흐름은 다음과 같다.

1. 선택 상태가 같으면 반환한다.
2. 자신을 선택하는 경우 같은 그룹의 다른 라디오 버튼을 해제한다.
3. `Checkbox::SetChecked(checked)`를 호출한다.

여기서 구분할 것은 **가상 호출로 파생 구현에 진입하는 과정**과 **기본 구현을 명시적으로 호출하는 과정**이다.

#### 3. 호출 지점의 타입 확인하기

앞서 읽었던 사용 예제는 다음 파일에 있다.

```text
ui/views/examples/radio_button_example.cc
```

호출 코드를 볼 때 함수 이름만 보지 말고 다음 내용을 함께 확인해 보자.

- 객체를 가리키는 포인터나 참조자의 타입
- 실제 생성된 객체의 타입
- 호출 대상 함수가 가상인지
- 클래스 이름을 명시한 호출인지

기본 클래스 포인터를 통한 실제 호출 지점과 객체의 소유·삭제 경로는 추가로 추적할 대상이다. 이 초안에서는 확인한 클래스 선언과 구현을 바탕으로 호출 원리를 설명한다.

#### 4. 소멸자 선언 읽기

`RadioButton`에는 다음 소멸자가 선언되어 있다.

```cpp
~RadioButton() override;
```

소멸자에도 `override`를 붙일 수 있다. 이는 기본 클래스에서 이어지는 가상 소멸자를 재정의한다는 의미다.

소멸자의 가상성은 상속되므로 파생 클래스에서 `virtual`이라는 단어가 보이지 않는다는 이유만으로 비가상 소멸자라고 판단하면 안 된다.

실제 객체가 언제, 어떤 타입을 통해 삭제되는지는 소유권을 관리하는 코드까지 확인해야 한다.

### 08 코드 분석 문제의 답안

앞에서 살펴본 객체 포인터, 가상 함수, 소멸자와 값 전달의 차이를 질문과 답으로 정리한다.

**1. 기본 클래스 포인터로 파생 클래스 전용 함수를 호출할 수 있는가?**

직접 호출할 수 없다. 컴파일러는 기본 클래스 포인터 타입을 기준으로 사용할 멤버를 찾는다. 실제 객체가 파생 클래스라는 사실만으로 파생 클래스 전용 인터페이스가 공개되지는 않는다.

**2. `virtual`이 있으면 무엇이 달라지는가?**

기본 클래스 포인터나 참조자를 통한 가상 함수 호출에서 실제 객체에 맞는 재정의된 구현이 실행된다. 단, `Base::Function()`처럼 구현을 명시한 호출은 구분해야 한다.

**3. `override`가 필요한 이유는 무엇인가?**

기본 클래스의 가상 함수를 올바르게 재정의했는지 컴파일러가 검사하도록 하기 위해서다. 매개변수나 `const` 여부 등을 잘못 작성한 실수를 발견할 수 있다.

**4. 가상 소멸자는 언제 필요한가?**

이 글의 예제처럼 기본 클래스 포인터를 통해 파생 객체를 삭제할 때 필요하다. 비가상 소멸자를 가진 기본 클래스 포인터로 파생 객체를 삭제하면 정의되지 않은 동작이 발생한다.

**5. 가상 함수가 있는데도 값 전달에서 기본 구현이 실행되는 이유는 무엇인가?**

기본 클래스 타입의 매개변수로 복사하면서 객체 슬라이싱이 일어나기 때문이다. 함수 안에 만들어진 객체가 기본 클래스 객체이므로 그 객체에 맞는 기본 구현이 실행된다.

### 참고한 Chromium 소스

앞서 확인한 로컬 소스의 리비전 `98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08`을 기준으로 한다.

- [checkbox.h](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/controls/button/checkbox.h)
- [radio_button.h](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/controls/button/radio_button.h)
- [radio_button.cc](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/controls/button/radio_button.cc)
- [radio_button_example.cc](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/examples/radio_button_example.cc)

코드 일부는 설명을 위해 발췌했다. Chromium 사용 예제는 설명용이며, Chromium 빌드·실행 검증은 진행하지 않았다.
