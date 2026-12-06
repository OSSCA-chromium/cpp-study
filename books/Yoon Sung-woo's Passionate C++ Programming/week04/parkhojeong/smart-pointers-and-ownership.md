# C++ 객체의 수명과 소유권: RAII와 스마트 포인터

객체를 만드는 것만큼 중요한 일이 있다. 그 객체를 언제, 누가 정리할지 결정하는 일이다.

포인터가 객체의 주소를 알려 준다면, **소유권은 객체를 정리할 책임이 누구에게 있는지**를 나타낸다. 주소를 알고 있는 코드가 모두 객체를 삭제해도 되는 것은 아니다.

이 글에서는 RAII와 스마트 포인터를 통해 객체의 수명과 소유권을 코드에 표현하는 방법을 살펴본다. 예제는 C++14 이상을 기준으로 한다.

## 1. 직접 new와 delete를 관리하면 생기는 문제

다음 함수는 동적으로 객체를 생성한 뒤 사용한다.

```cpp
void Process(bool skip) {
    int* value = new int(10);

    if (skip) {
        return;  // delete에 도달하지 못한다.
    }

    // value를 사용하는 작업
    delete value;
}
```

`skip`이 참이면 생성한 객체를 삭제하지 못한 채 함수가 끝난다. 포인터 변수는 사라지지만, 동적으로 할당한 메모리는 자동으로 해제되지 않는다.

반환 경로마다 `delete`를 작성하는 방식은 코드가 복잡해질수록 유지하기 어렵다. 작업 중 예외가 발생하는 경로도 고려해야 한다.

삭제 책임이 불분명하면 두 곳에서 같은 객체를 삭제하거나, 이미 삭제된 객체에 접근하는 문제도 생길 수 있다.

물론 이 예제의 정수는 동적 할당이 필요하지 않다. 다음처럼 지역 변수로 만들면 충분하다.

```cpp
void Process() {
    int value = 10;
    // value를 사용하는 작업
}
```

스마트 포인터를 배우기 전에 먼저 판단할 것은 **동적 할당이 필요한가**다. 값이나 멤버로 직접 보관할 수 있다면 그 방식부터 고려한다.

## 2. RAII: 객체의 수명에 자원 관리를 연결하기

지역 객체는 범위를 벗어날 때 소멸한다. RAII(Resource Acquisition Is Initialization)는 자원의 획득과 해제를 객체의 초기화와 소멸에 연결하는 방식이다.

자원을 소유하는 객체가 소멸자에서 자원을 정리하도록 만들면, 정상 종료와 조기 반환, 예외로 인한 스택 되감기에서 같은 정리 규칙을 적용할 수 있다.

RAII는 동적 메모리에만 사용하는 개념이 아니다. 파일 핸들, 잠금 등에도 적용할 수 있다. 스마트 포인터는 이 원리를 동적 객체의 소유권 관리에 적용한다.

```cpp
#include <memory>

void Process(bool skip) {
    auto value = std::make_unique<int>(10);

    if (skip) {
        return;
    }

    // value를 사용하는 작업
}  // value가 소멸하면서 관리하던 int도 삭제된다.
```

`value`라는 스마트 포인터 객체는 지역 변수다. 이 객체의 소멸자가 동적으로 생성한 `int`를 정리한다. 조기 반환에서도 같은 원리가 적용된다.

## 3. unique_ptr: 하나의 소유자가 책임지기

`std::unique_ptr<T>`는 객체의 단독 소유권을 표현한다. 다른 코드가 객체를 참조할 수는 있지만, 그 코드까지 소유자가 되는 것은 아니다.

```cpp
#include <iostream>
#include <memory>

class Item {
public:
    void Print() const {
        std::cout << "Item\n";
    }

    ~Item() {
        std::cout << "Item 소멸\n";
    }
};

int main() {
    auto item = std::make_unique<Item>();
    item->Print();
}
```

`std::make_unique<Item>()`는 객체를 생성하고 이를 소유하는 `unique_ptr`를 반환한다. `item`이 범위를 벗어나면 관리하던 객체가 삭제된다.

`->`로 멤버에 접근하고, `*`로 객체를 참조할 수 있다는 점은 일반 포인터와 비슷하다. 차이는 소유권과 삭제 책임을 타입이 표현한다는 데 있다.

### 복사할 수 없는 이유

```cpp
auto first = std::make_unique<Item>();
// auto second = first;  // 컴파일 오류
```

소유권을 그대로 복사하면 두 소유자가 같은 객체를 각각 삭제하려고 할 수 있다. `unique_ptr`는 복사를 금지하고, 이동으로 소유권을 이전하게 한다.

### reset과 release의 차이

| 연산 | 기존 객체 처리 | 연산 후 스마트 포인터 |
|---|---|---|
| `get()` | 삭제하지 않음 | 계속 소유 |
| `reset()` | 기존 객체 삭제 | 비어 있음 |
| `release()` | 삭제하지 않고 주소 반환 | 비어 있음 |

여기서 `reset()`은 인자 없이 호출한 경우다.

특히 `release()`는 메모리를 해제하는 함수가 아니다. 스마트 포인터가 소유권을 내려놓는 함수이므로 반환된 포인터의 정리 책임을 다른 곳에서 맡아야 한다. 일반적인 사용에서는 객체를 직접 꺼내기보다 스마트 포인터 자체를 이동하는 편이 명확하다.

## 4. std::move: 소유권 이전하기

```cpp
#include <memory>
#include <utility>

int main() {
    auto first = std::make_unique<int>(10);
    auto second = std::move(first);

    // first는 비어 있고, second가 기존 객체를 소유한다.
}
```

이 과정에서 관리하던 `int` 객체를 새로 복사하는 것은 아니다. 같은 객체를 삭제할 책임이 `first`에서 `second`로 옮겨 간다.

`std::move` 자체가 자원을 이동시키는 함수는 아니다. 이동 연산을 선택할 수 있는 형태로 표현식을 변환한다. 위 예제에서는 `unique_ptr`의 이동 생성자가 실제 소유권 이전을 수행한다.

이동이 끝난 `unique_ptr`는 비어 있으므로 역참조해서는 안 된다. 이 빈 상태 보장은 `unique_ptr`의 특성이며, 모든 타입의 이동 후 상태가 동일하다고 일반화하면 안 된다.

함수가 소유권을 전달받도록 선언할 수도 있다.

```cpp
void Consume(std::unique_ptr<int> value) {
    // value를 사용하거나 다른 소유자에게 이동한다.
}  // 다른 곳으로 이동하지 않았다면 여기서 객체를 삭제한다.

// 호출하는 쪽
auto value = std::make_unique<int>(10);
Consume(std::move(value));
```

매개변수를 값으로 받는 `unique_ptr`는 이 함수에 소유권을 넘긴다는 뜻을 표현한다.

## 5. 소유하지 않고 잠시 사용하기

객체를 사용하는 모든 함수가 소유권을 가져야 하는 것은 아니다.

```cpp
#include <iostream>
#include <memory>

void PrintValue(const int& value) {
    std::cout << value << '\n';
}

int main() {
    auto value = std::make_unique<int>(10);
    PrintValue(*value);
}
```

`PrintValue()`는 객체를 읽기만 한다. 소유권은 계속 `value`에 남아 있으며, 함수가 끝났다고 관리 대상 객체가 삭제되지도 않는다.

함수의 역할에 따라 매개변수를 선택하면 의도가 드러난다.

| 매개변수 | 표현하려는 의도 |
|---|---|
| `const T&` | 존재하는 객체를 읽기 위해 빌려 쓰기 |
| `T&` | 존재하는 객체를 수정하기 위해 빌려 쓰기 |
| `T*` | 비소유 접근이며, 필요에 따라 null을 허용하기 |
| `std::unique_ptr<T>` | 단독 소유권을 전달받기 |
| `std::shared_ptr<T>` | 공유 소유권을 전달받기 |

이 표는 인터페이스를 설계할 때의 관례다. 일반 포인터 타입 자체가 비소유를 강제하지는 않으므로 함수의 계약도 함께 확인해야 한다.

또한 포인터와 참조자는 원래 객체의 수명을 자동으로 늘려 주지 않는다. 소유자가 객체를 삭제한 뒤에는 빌려 둔 포인터나 참조자를 사용하면 안 된다.

```cpp
auto owner = std::make_unique<int>(10);
int* borrowed = owner.get();  // 소유권은 owner에 남아 있다.

owner.reset();
// *borrowed;  // 이미 삭제된 객체를 가리키므로 사용하면 안 된다.
```

## 6. shared_ptr: 수명을 함께 책임져야 할 때

여러 소유자가 같은 객체의 수명을 함께 유지해야 한다면 `std::shared_ptr`를 사용할 수 있다.

```cpp
#include <memory>

int main() {
    auto first = std::make_shared<int>(10);

    {
        auto second = first;
        first.reset();
        // second가 소유권을 유지하므로 int 객체는 살아 있다.
    }  // 마지막 shared_ptr가 소유권을 내려놓아 객체가 삭제된다.
}
```

`shared_ptr`를 복사하면 객체 자체가 아니라 공유 소유권을 복사한다. 마지막 공유 소유자가 소유권을 내려놓을 때 관리 대상 객체가 삭제된다.

단순히 여러 함수에서 객체에 접근한다는 이유만으로 공유 소유가 필요한 것은 아니다. 하나의 소유자가 수명을 관리하고 다른 함수는 참조자로 잠시 사용하는 구조라면 `unique_ptr`로 충분할 수 있다.

또한 `shared_ptr`의 소유권 관리가 공유 객체의 데이터까지 동기화해 주지는 않는다. 여러 스레드가 관리 대상 객체를 수정한다면 별도의 동기화가 필요하다.

### 같은 주소로 소유자를 따로 만들지 않기

```cpp
auto first = std::make_shared<int>(10);
// std::shared_ptr<int> second(first.get());  // 잘못된 소유 관계
```

이렇게 작성하면 서로 독립적인 소유권 관리 정보가 같은 객체를 관리하게 되어 중복 삭제 문제가 생긴다. 소유권을 공유하려면 `auto second = first;`처럼 기존 `shared_ptr`를 복사해야 한다.

## 7. weak_ptr: 수명을 유지하지 않고 관찰하기

두 객체가 서로를 `shared_ptr`로 소유하면 순환 참조가 생길 수 있다.

```text
A ── shared_ptr ──→ B
A ←─ shared_ptr ─── B
```

외부의 소유자가 사라져도 두 객체가 서로의 소유권을 유지한다. 이런 구조에서는 자동으로 객체가 정리되지 않을 수 있다.

상대의 수명을 책임질 필요가 없는 관계에는 `std::weak_ptr`를 사용할 수 있다.

```cpp
#include <memory>

struct Node {
    std::shared_ptr<Node> child;
    std::weak_ptr<Node> parent;
};

int main() {
    auto root = std::make_shared<Node>();
    root->child = std::make_shared<Node>();
    root->child->parent = root;
}
```

이 예제에서 부모는 자식을 소유하지만, 자식은 부모의 수명을 유지하지 않는다. `weak_ptr`는 공유 소유자 수를 늘리지 않는다.

`weak_ptr`로 객체를 사용하려면 `lock()`으로 일시적인 공유 소유권을 얻는다.

```cpp
// Node 정의가 있는 문맥
void InspectParent(const Node& node) {
    if (auto parent = node.parent.lock()) {
        // parent를 보유하는 동안 부모 객체의 수명이 유지된다.
    } else {
        // 참조할 부모 객체가 없다.
    }
}
```

관리 대상 객체가 이미 소멸했다면 `lock()`은 빈 `shared_ptr`를 반환한다. 먼저 `expired()`를 확인한 뒤 객체가 계속 살아 있을 것이라 가정하기보다, 사용할 공유 소유권을 `lock()`으로 얻고 그 결과를 확인한다.

## 8. 다형적 객체의 소유와 가상 소멸자

[상속과 다형성](chapter08-polymorphism.md)에서 기본 클래스 포인터를 통해 파생 객체를 사용하는 방법을 살펴봤다. 스마트 포인터로 소유권을 관리하면서도 같은 방식을 사용할 수 있다.

```cpp
#include <iostream>
#include <memory>

class Base {
public:
    virtual ~Base() = default;
    virtual void Print() const = 0;
};

class Derived : public Base {
public:
    void Print() const override {
        std::cout << "Derived\n";
    }
};

int main() {
    std::unique_ptr<Base> object = std::make_unique<Derived>();
    object->Print();  // Derived
}  // Derived 객체를 삭제한다.
```

여기서는 두 가지 역할을 구분해야 한다.

- 가상 함수는 실제 객체에 맞는 동작을 선택한다.
- 스마트 포인터는 소유권과 삭제 시점을 관리한다.

기본 삭제자를 사용하는 `unique_ptr<Base>`는 `Base*`를 통해 객체를 삭제한다. 위 예제에서 기본 클래스의 소멸자가 비가상이면 삭제 시 정의되지 않은 동작이 발생한다.

따라서 이 형태로 파생 객체를 소유하려면 기본 클래스의 가상 소멸자가 필요하다. 스마트 포인터가 클래스의 소멸자 설계를 대신해 주지는 않는다.

`shared_ptr`의 삭제 방식은 구분할 필요가 있다. `std::shared_ptr<Base> object = std::make_shared<Derived>();`는 생성 시 관리하던 파생 타입의 삭제 정보를 유지하므로 위 `unique_ptr` 예제와 삭제 방식이 다르다. 하지만 이미 `Base*`로 변환한 포인터에서 공유 소유를 시작하면 같은 보장을 얻지 못한다. 이 차이를 근거로 다형적 기본 클래스의 소멸자 설계를 생략해서는 안 된다.

## 9. 소유권을 읽는 연습

코드에서 스마트 포인터를 만났다면 다음 순서로 확인해 보자.

1. 객체를 값이나 멤버로 직접 보관할 수 있는가?
2. 동적 객체를 정리할 책임은 누구에게 있는가?
3. 소유자는 하나인가, 여러 곳에서 수명을 유지해야 하는가?
4. 함수는 객체를 잠시 사용하는가, 소유권을 전달받는가?
5. 빌린 포인터나 참조자가 소유자보다 오래 남을 가능성이 있는가?
6. 공유 소유 관계에 순환이 있는가?
7. 기본 클래스 타입으로 삭제한다면 소멸자 설계가 적절한가?

스마트 포인터 타입을 선택하기 전에 이 질문에 답하면 객체가 왜 그 시점까지 살아 있어야 하는지, 누가 정리를 책임지는지 설명할 수 있다.

---

이 글의 코드는 개념 설명용이다. 일부 코드 블록은 앞의 선언을 사용하는 발췌 예제이며, 이번 초안에서는 빌드·실행 검증을 진행하지 않았다.
