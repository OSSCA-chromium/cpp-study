# 4주차 — Chapter 07

## Chromium의 Checkbox와 RadioButton으로 이해하는 C++ 상속

> 『열혈 C++ 프로그래밍』 Chapter 07 「상속(Inheritance)의 이해」를 읽고, 같은 개념이 Chromium 코드에서 어떻게 쓰이는지 정리한 초안입니다.

버튼, 체크박스, 라디오 버튼은 서로 다른 UI 요소지만 공통된 기능을 가지고 있다. 화면에 텍스트를 표시하고, 사용자 입력을 처리하며, 자신의 상태를 관리한다.

이러한 공통 기능을 각 클래스에 따로 구현하면 비슷한 코드가 반복된다. C++의 상속은 기존 클래스의 특성을 바탕으로 더 구체적인 클래스를 정의할 수 있도록 한다.

이번 글에서는 상속의 기본 문법을 살펴보고, Chromium의 `Checkbox`와 `RadioButton`이 어떻게 연결되어 있는지 확인한다.

### 07-1 상속에 들어가기에 앞서

체크박스는 각 항목을 독립적으로 선택하거나 해제할 수 있다. 라디오 버튼은 같은 그룹에 속한 항목 중 하나를 선택하는 데 사용한다. 선택 규칙에는 차이가 있지만, 두 요소 모두 선택 여부를 저장하고 화면에 표시해야 한다.

Chromium에서는 `RadioButton`이 `Checkbox`를 상속한다.

```cpp
// ui/views/controls/button/radio_button.h — 클래스 선언 일부
class VIEWS_EXPORT RadioButton : public Checkbox {
```

여기서 `Checkbox`는 **기본 클래스**, `RadioButton`은 **파생 클래스**다. `VIEWS_EXPORT`는 심벌 공개를 위한 매크로이므로, 상속 문법을 읽을 때는 다음 부분에 집중하면 된다.

```cpp
class RadioButton : public Checkbox
```

파생 클래스는 기본 클래스가 제공하는 기능을 활용하면서 자신의 기능을 추가할 수 있다. 이 사례에서는 기본 클래스의 선택 상태 관리 기능을 활용하고, 파생 클래스에서 그룹 선택 규칙을 구현한다.

다만 코드가 비슷하다는 이유만으로 상속을 선택해서는 안 된다. 상속은 두 클래스 사이에 관계를 만드는 설계이기도 하다. 어떤 관계에 적합한지는 문법을 살펴본 뒤 다시 이야기하자.

### 07-2 상속의 문법적인 이해

#### 기본 클래스와 파생 클래스 선언하기

상속 선언의 기본 형태는 다음과 같다.

```cpp
class Derived : public Base {
    // 파생 클래스의 멤버
};
```

콜론 뒤에는 상속 방식과 기본 클래스 이름을 작성한다.

Chromium의 `RadioButton`은 `Checkbox`를 `public`으로 상속한다. 따라서 `Checkbox`가 공개한 기능을 `RadioButton` 객체에서도 사용할 수 있다.

예를 들어 `Checkbox`에는 다음 함수가 선언되어 있다.

```cpp
bool GetChecked() const;
```

`RadioButton`은 이 함수를 다시 구현하지 않고 사용한다. 실제 예제 코드에서도 라디오 버튼의 선택 상태를 다음과 같이 확인한다.

```cpp
radio_buttons_[0]->GetChecked()
```

상속받은 기능을 활용하기 위해 파생 클래스에 같은 함수를 다시 작성할 필요는 없다.

#### 기본 클래스 부분도 함께 초기화된다

파생 클래스 객체를 이해할 때 중요한 점은 **그 안에 기본 클래스 부분도 존재한다**는 것이다.

`RadioButton` 객체를 생성하면 라디오 버튼에 추가된 부분뿐 아니라 `Checkbox`에 해당하는 부분도 초기화해야 한다. 이를 위해 파생 클래스 생성자의 초기화 목록에서 기본 클래스 생성자를 지정한다.

실제 생성자의 시작 부분은 다음과 같다.

```cpp
// ui/views/controls/button/radio_button.cc
RadioButton::RadioButton(const std::u16string& label, int group_id)
    : Checkbox(label) {
```

`Checkbox(label)`은 `label`을 전달해 기본 클래스 생성자를 호출한다는 뜻이다. 기본 클래스의 초기화가 끝나면 `RadioButton` 생성자 본문이 실행된다.

`Checkbox` 역시 다른 클래스를 상속한다.

```cpp
class VIEWS_EXPORT Checkbox : public LabelButton {
```

그리고 생성자에서 `LabelButton` 생성자를 지정한다.

```cpp
// ui/views/controls/button/checkbox.cc
Checkbox::Checkbox(const std::u16string& label,
                   PressedCallback callback,
                   int button_context)
    : LabelButton(std::move(callback), label, button_context) {
```

이 부분만 따라가면 다음과 같은 연결을 확인할 수 있다.

```text
LabelButton
    └── Checkbox
            └── RadioButton
```

위 구조는 전체 상속 관계 중 일부를 나타낸 것이다. 이번 장에서는 `Checkbox`와 `RadioButton` 사이의 관계에 집중한다.

#### 생성과 소멸의 순서

기본 클래스와 파생 클래스의 생성자 본문은 기본 클래스부터 실행된다. 소멸자 본문은 반대 순서로 실행된다.

간단한 예제로 확인해 보자.

```cpp
#include <iostream>

class Base {
public:
    Base() {
        std::cout << "Base 생성\n";
    }

    ~Base() {
        std::cout << "Base 소멸\n";
    }
};

class Derived : public Base {
public:
    Derived() {
        std::cout << "Derived 생성\n";
    }

    ~Derived() {
        std::cout << "Derived 소멸\n";
    }
};

int main() {
    Derived object;
}
```

예상 출력은 다음과 같다.

```text
Base 생성
Derived 생성
Derived 소멸
Base 소멸
```

파생 클래스가 사용하는 기본 클래스 부분을 먼저 초기화하고, 소멸할 때는 파생 클래스 부분부터 정리한다고 이해하면 된다. 이 예제는 지역 객체의 수명을 보여 주며, 기본 클래스 포인터를 통한 삭제와 가상 소멸자는 다음 장에서 다룬다.

### 07-3 protected 선언과 세 가지 형태의 상속

상속을 읽을 때는 **멤버의 접근 지정자**와 **상속 방식**을 구분해야 한다.

#### 멤버의 접근 지정자

Chromium의 `Checkbox`에서 필요한 선언만 추리면 다음과 같다.

```cpp
// 설명에 필요한 멤버만 발췌
public:
  virtual void SetChecked(bool checked);
  bool GetChecked() const;

protected:
  int GetIconState(ButtonState for_state) const;

private:
  bool checked_ = false;
```

각 접근 지정자의 역할은 다음과 같다.

| 접근 지정자 | 해당 클래스 내부 | 파생 클래스 내부 | 외부 코드 |
|---|---|---|---|
| `public` | 접근 가능 | 접근 가능 | 접근 가능 |
| `protected` | 접근 가능 | 접근 가능¹ | 직접 접근 불가 |
| `private` | 접근 가능 | 직접 접근 불가 | 직접 접근 불가 |

¹ 파생 클래스에서 `protected` 멤버에 접근할 때도 대상 객체의 타입 등에 관한 제약이 있다. 여기서는 자신의 기본 클래스 부분에 접근하는 경우를 중심으로 이해한다. 표는 `friend` 등 별도의 접근 권한을 부여하지 않은 경우를 기준으로 한다.

`GetChecked()`는 외부 코드에서도 선택 여부를 확인할 수 있도록 공개되어 있다.

반면 실제 상태를 저장하는 `checked_`는 `private`이다. `RadioButton` 객체에도 이 상태는 존재하지만, `RadioButton`의 멤버 함수에서 `checked_`에 직접 접근할 수는 없다. 공개된 함수 등을 통해 상태를 읽거나 변경해야 한다.

`protected`는 파생 클래스의 구현에 필요한 기능을 제공할 때 사용할 수 있다. 실제로 `RadioButton::GetImage()`는 `Checkbox`의 `protected` 함수들을 다음과 같이 사용한다.

```cpp
GetIconImageColor(GetIconState(for_state))
```

외부에 모두 공개하지 않으면서 파생 클래스가 활용할 수 있는 통로를 만든 것이다.

#### 세 가지 상속 방식

상속 선언에도 `public`, `protected`, `private`을 사용할 수 있다.

```cpp
class A : public Base {};
class B : protected Base {};
class C : private Base {};
```

상속 방식에 따라 기본 클래스의 멤버에 적용되는 접근 수준이 달라진다.

| 상속 방식 | 기본 클래스의 `public` 멤버 | 기본 클래스의 `protected` 멤버 |
|---|---|---|
| `public` 상속 | `public` | `protected` |
| `protected` 상속 | `protected` | `protected` |
| `private` 상속 | `private` | `private` |

기본 클래스의 `private` 멤버는 어느 방식에서도 파생 클래스가 직접 접근할 수 없다.

예를 들어 `public` 상속은 기본 클래스가 공개한 인터페이스를 파생 클래스에서도 공개한다. 반면 `private` 상속은 그 기능을 파생 클래스의 내부 구현에서 활용하도록 접근 범위를 제한한다.

Chromium의 `RadioButton`과 `Checkbox` 관계는 `public` 상속이다. 나머지 두 방식은 이 코드에 사용된 방식이 아니라, 문법 비교를 위해 구분해서 이해하면 된다.

또한 파생 클래스에서 사용한다는 이유로 모든 데이터를 `protected`로 선언할 필요는 없다. `Checkbox`처럼 데이터는 `private`으로 유지하고 필요한 기능을 함수로 제공하면, 상태 변경 규칙을 기본 클래스에서 관리할 수 있다.

### 07-4 상속을 위한 조건

#### 공통 코드만으로 상속을 결정하지 않는다

상속을 사용하면 기존 구현을 활용할 수 있다. 하지만 코드 재사용만을 기준으로 상속 관계를 만들면 클래스의 의미와 동작이 어긋날 수 있다.

`public` 상속을 검토할 때는 다음 질문이 도움이 된다.

> 기본 클래스가 사용되는 자리에 파생 클래스를 사용해도, 기대한 의미와 동작이 유지되는가?

이것이 흔히 말하는 **IS-A 관계**를 판단하는 중요한 기준이다.

반면 자동차가 엔진을 가지고 있는 것처럼 **HAS-A 관계**라면, 멤버로 포함하는 방식이 자연스럽다.

```cpp
class Engine {
public:
    void Start() {}
};

class Car {
public:
    void Start() {
        engine_.Start();
    }

private:
    Engine engine_;
};
```

`Car`는 엔진의 기능을 사용하지만 엔진 자체는 아니다. 이 경우에는 상속 없이도 필요한 기능을 활용할 수 있다.

#### Chromium에서는 기능을 어떻게 나누었을까?

`RadioButton::SetChecked()`를 보면 기본 클래스와 파생 클래스의 역할 분담을 확인할 수 있다.

실제 구현의 흐름을 요약하면 다음과 같다.

```cpp
// 실제 구현의 흐름을 설명하기 위한 축약 코드
void RadioButton::SetChecked(bool checked) {
    if (checked == GetChecked()) {
        return;
    }

    if (checked) {
        // 같은 그룹의 다른 라디오 버튼을 찾아 선택을 해제한다.
    }

    Checkbox::SetChecked(checked);
}
```

파생 클래스는 같은 그룹의 다른 버튼을 해제하는 규칙을 처리한다. 마지막에는 `Checkbox::SetChecked(checked)`를 호출해 기본 클래스의 상태 변경 처리를 활용한다.

여기서 `Checkbox::`는 기본 클래스의 구현을 명시적으로 지정하는 표현이다.

이 사례는 기존 구현을 활용하면서 동작을 확장하는 모습을 보여 준다. 다만 “라디오 버튼은 체크박스다”라는 문장만으로 설계의 적절성을 설명하기는 어렵다. 실제로 두 UI 요소는 클릭과 선택 규칙이 다르다.

따라서 **어떤 기능을 공유하고 어떤 동작을 변경하는지**를 먼저 분석하고, 기본 클래스의 사용자가 기대하는 동작과 충돌하지 않는지 질문해 보자.

코드에 등장하는 `virtual`과 `override`는 이러한 동작 변경과 관련된 문법이다. 자세한 호출 원리는 다형성을 다루는 다음 장에서 살펴본다.

### 07-5 Chromium 코드 분석 프로젝트

이번 실습에서는 기존 코드에서 상속 관계를 추적한다. 책의 은행 계좌 프로젝트 05단계 대신 진행하는 별도의 Chromium 분석 실습이다.

출발점은 `ui/views/examples/radio_button_example.cc`다. 이 예제는 같은 그룹에 속한 라디오 버튼 세 개를 생성하고, 특정 버튼을 선택하거나 현재 선택 상태를 표시한다.

다음 순서로 읽어 보자.

| 순서 | 확인할 코드 | 확인할 내용 |
|---|---|---|
| 1 | `RadioButtonExample::CreateExampleView()` | 라디오 버튼 생성 시 전달하는 값 |
| 2 | `RadioButton` 클래스 선언 | 기본 클래스와 상속 방식 |
| 3 | `RadioButton::RadioButton()` | 기본 클래스 생성자 호출 |
| 4 | `Checkbox` 클래스 선언 | 공개 함수와 내부 상태의 접근 범위 |
| 5 | `RadioButton::SetChecked()` | 파생 클래스가 추가한 선택 규칙 |
| 6 | `RadioButtonExample::StatusButtonPressed()` | 상속받은 `GetChecked()`의 사용 |

읽은 뒤에는 다음 질문에 답해 보자.

1. `RadioButton`이 `GetChecked()`를 다시 구현하지 않아도 되는 이유는 무엇인가?
2. `RadioButton`에서 `checked_`에 직접 접근할 수 없는 이유는 무엇인가?
3. 생성자 초기화 목록의 `Checkbox(label)`은 어떤 역할을 하는가?
4. `RadioButton::SetChecked()`가 마지막에 기본 클래스의 함수를 호출하는 이유는 무엇인가?
5. 선택 상태 저장과 그룹 선택 규칙은 각각 어느 클래스가 담당하는가?

### 07 코드 분석 문제의 답안

아래는 이 글의 자체 실습 질문에 대한 답안이며, 교재 프로그래밍 문제의 답안은 아니다.

**1. `GetChecked()`를 다시 구현하지 않아도 되는 이유**

`RadioButton`이 `Checkbox`를 `public`으로 상속하고, `Checkbox`에 공개된 `GetChecked()`가 있기 때문이다. 파생 클래스 객체에서도 이 함수를 사용할 수 있다.

**2. `checked_`에 직접 접근할 수 없는 이유**

`checked_`는 `Checkbox`의 `private` 멤버다. 객체의 기본 클래스 부분에 존재하지만, 파생 클래스에는 직접 접근 권한이 없다.

**3. `Checkbox(label)`의 역할**

`RadioButton` 객체의 기본 클래스 부분을 초기화할 때 사용할 생성자와 인자를 지정한다. 이 초기화는 `RadioButton` 생성자 본문 실행보다 먼저 이루어진다.

**4. `Checkbox::SetChecked()`를 호출하는 이유**

파생 클래스에서 그룹 선택 규칙을 처리한 뒤, 기본 클래스가 제공하는 선택 상태 변경 처리를 활용하기 위해서다. 상태를 변경하는 기본 로직을 파생 클래스에 다시 작성하지 않아도 된다.

**5. 두 클래스의 역할 분담**

`Checkbox`는 선택 상태를 저장하고 관련 기능을 제공한다. `RadioButton`은 이를 활용하면서 같은 그룹에서 하나를 선택하도록 하는 동작을 추가한다.

### 참고한 Chromium 소스

로컬 `~/chromium/src`의 리비전 `98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08`을 기준으로 읽었다. 아래 링크는 같은 리비전에 고정했다.

- [radio_button.h](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/controls/button/radio_button.h)
- [radio_button.cc](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/controls/button/radio_button.cc)
- [checkbox.h](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/controls/button/checkbox.h)
- [checkbox.cc](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/controls/button/checkbox.cc)
- [radio_button_example.cc](https://chromium.googlesource.com/chromium/src/+/98ab5c530cbbb9cf351f4e48ccb4ca75bc974b08/ui/views/examples/radio_button_example.cc)

코드 일부는 설명을 위해 발췌하거나 축약했다. Chromium 빌드와 실행 검증은 진행하지 않았다.
