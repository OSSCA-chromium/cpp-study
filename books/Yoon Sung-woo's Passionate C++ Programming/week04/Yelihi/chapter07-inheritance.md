## 1. 상속이란 무엇이고 왜 쓰는가?

**상속(inheritance)**은 기존 클래스를 바탕으로 새 클래스를 정의하는 방법이다. 바탕이 되는 클래스를 **기초 클래스**(부모 클래스), 상속해서 만든 클래스를 **파생 클래스**(자식 클래스)라고 한다.

예를 들어 `Person`이 이름을 저장하고 출력하는 기능을 제공한다면, `UnivStudent`는 `Person`을 상속해 그 기능을 사용하면서 전공을 추가할 수 있다. C++에서는 `class UnivStudent : public Person`이라고 쓰면 대학생 객체를 사람으로 다룰 수 있는 **공개 상속**이 된다.

객체지향에서 상속이 중요한 이유 중 하나는 **여러 종류의 객체를 공통된 방식으로 다룰 수 있기 때문**이다. 이름을 출력하는 함수라면 대학생인지 직장인인지 구분할 필요 없이 `Person`이 제공하는 기능을 쓰면 된다. 직원의 급여처럼 종류마다 계산법이 다른 경우에도, 공통 함수에 같은 요청을 보내고 각 객체가 자기 방식으로 처리하게 할 수 있다.

처음에는 정규직만 처리하던 직원 관리 프로그램에 판매 실적에 따라 급여를 받는 영업직이 추가된다고 하자. 이때 “모든 직원은 `GetPay()`로 자신의 급여를 알려 준다”는 공통 약속을 정할 수 있다.

정규직과 영업직이 공통으로 `Employee`를 상속하고, `Employee`에 `GetPay()`를 가상 함수(`virtual`)로 선언할 수 있다. 급여를 집계하는 `EmployeeHandler`는 각 직원을 `Employee` 참조로 받아 같은 `GetPay()`를 호출한다. 새 직원 유형을 만드는 코드는 추가해도 급여를 더하는 반복문은 그대로 쓸 수 있다.

> [!NOTE]
> **가상 함수(`virtual`)란?**
>
> 부모 클래스에 `virtual`로 선언한 함수를 `employee.GetPay()`처럼 호출하면, 부모 타입의 참조를 사용해도 **실제 객체의 타입**에 따라 실행할 함수가 정해진다.
>
> 예를 들어 `Employee& employee`가 영업직 객체를 참조한다면, `employee.GetPay()`는 영업직 클래스에서 다시 정의한 `GetPay()`를 실행한다. 이렇게 자식 클래스에서 부모의 가상 함수를 다시 정의하는 것을 **오버라이드(override)**라고 한다.

---

## 2. 부모와 자식 클래스는 각각 무엇을 초기화하나?

`Person`을 상속한 `UnivStudent` 객체에는 `Person`이 맡는 이름과 `UnivStudent`가 맡는 전공이 함께 들어 있다. 이 예제에서는 `Person`이 기초 클래스이고 `UnivStudent`가 파생 클래스다.

`name`은 `Person`의 `private` 멤버라서 `UnivStudent`가 직접 사용할 수 없다. 대신 이름을 출력하는 `Person`의 공개 함수 `WhatYourName()`을 호출한다. 이렇게 데이터를 숨기고 정해진 함수로 다루게 하는 것을 **정보 은닉**이라고 한다.

은닉은 좋지만 결국 호출하여 사용하려면, **파생 클래스의 객체를 만들 때는 그 안에 포함된 기초 클래스 부분도 초기화해야 한다.** 예를 들어 대학생 객체를 만들려면 전공뿐 아니라 사람으로서의 이름도 필요하다.

아래 코드에서 생성자의 콜론(`:`) 뒤가 **멤버 초기화 리스트**다. `UnivStudent` 생성자는 `Person(myname)`으로 기초 생성자에 이름을 전달한다. 그러면 `Person` 생성자가 자기 멤버인 `name`을 초기화하고, 이어서 `UnivStudent` 쪽의 초기화 리스트에 있는 `major(mymajor)`가 전공을 초기화한다.

```cpp
#include <iostream>
#include <string>

class Person {
private:
    std::string name;

public:
    explicit Person(const std::string& myname)
        : name(myname) {}

    void WhatYourName() const {
        std::cout << "My name is " << name << '\n';
    }
};

class UnivStudent : public Person {
private:
    std::string major;

public:
    UnivStudent(const std::string& myname, const std::string& mymajor)
        : Person(myname), major(mymajor) {}

    void WhoAreYou() const {
        WhatYourName();
        std::cout << "My major is " << major << '\n';
    }
};
```

> [!NOTE]
> **Rule of Zero**
>
> 예제에서는 이름과 전공을 `std::string`으로 저장한다. 학생 객체를 복사하면 각 문자열이 복사되고, 객체가 소멸하면 각 문자열이 자신의 메모리를 정리한다. 이렇게 멤버가 자원 관리를 맡으면 클래스에서 복사·이동 연산이나 소멸자를 따로 작성할 필요가 없다. 이를 **Rule of Zero**라고 한다.
>
> 이름을 직접 할당한 메모리에 저장하고 `char*`로 관리하는 경우를 생각해 보자. 복사 방법을 따로 정하지 않으면 이름이 담긴 공간의 주소만 복사된다. 그 결과 두 학생 객체가 같은 공간을 가리키고, 각자 그 공간을 해제하면 이중 해제가 발생한다.

---

## 3. 생성자와 소멸자는 어떤 순서로 실행되나?

`UnivStudent` 객체를 만들면 이름을 먼저 초기화하고 그다음 전공을 초기화한다. 객체가 소멸할 때는 전공이 먼저 정리되고 이름이 나중에 정리된다. 위 예제에서 실행 순서는 다음과 같다.

- **생성** → 부모 클래스 초기화 → 자식 클래스의 멤버를 선언 순서대로 초기화 → 자식 생성자 본문 실행
- **소멸** → 자식 소멸자 본문 실행 → 자식 클래스의 멤버를 선언의 역순으로 정리 → 부모 클래스 소멸

### 왜 만들 때와 없앨 때의 순서가 반대일까?

`UnivStudent` 생성자 본문에서 `WhatYourName()`을 호출한다고 생각해 보자. 이 함수는 `Person`의 이름을 읽는다. 따라서 자식 생성자 본문이 실행되기 전에 부모 부분과 그 안의 이름이 준비되어 있어야 한다. 자식의 멤버인 전공도 같은 이유로 생성자 본문보다 먼저 초기화한다.

객체를 없앨 때는 반대다. 예를 들어 `UnivStudent`의 소멸자 본문에서 마지막으로 이름과 전공을 출력한다면, 그 시점에는 둘 다 남아 있어야 한다. 그래서 자식 소멸자 본문을 먼저 실행한 뒤 전공을 정리하고, 마지막에 이름을 가진 부모 부분을 정리한다. **먼저 준비한 부분을 나중에 정리하면, 그 부분을 사용하는 코드가 끝날 때까지 필요한 데이터가 살아 있다.**

> [!NOTE]
> **부모 타입의 포인터로 객체를 없앨 때**
>
> `Person*`로 `UnivStudent` 객체를 가리키고 그 포인터로 `delete`하는 설계에서는 `Person`에 공개 가상 소멸자 `virtual ~Person() = default;`를 선언한다. 이 예제의 `Person`에 가상 소멸자를 추가하지 않고 부모 포인터로 삭제하면 동작이 정의되지 않는다. 가상 소멸자를 선언하면 `UnivStudent`부터 위 순서대로 정리한다.

---

## 4. `protected`, 상속 방식, IS-A와 HAS-A

### 멤버에 붙는 `protected`

부모의 `protected` 멤버에는 자식 클래스에서도 접근할 수 있다. 예를 들어 계좌 잔액을 `protected`로 두면 자식 클래스가 출금 함수의 검사를 거치지 않고 잔액을 바꿀 수 있다. 잔액을 `private`으로 두고 출금 함수에서 변경하면, 출금 가능한 금액인지 확인하는 규칙을 한곳에서 관리할 수 있다.

### 상속 선언에 붙는 `public`, `protected`, `private`

`class UnivStudent : public Person`에서 `public`은 상속 관계에 붙는다. 이 선언 덕분에 클래스 외부에서도 `Person` 참조를 받는 함수에 `UnivStudent` 객체를 넘길 수 있다. `protected`나 `private`으로 상속하면 일반 호출자는 두 타입을 이렇게 바꿔 쓸 수 없다. `private`으로 상속해도 자식 클래스에서 부모의 가상 함수 동작을 다시 정의할 수 있다.

외부 코드가 자식 객체를 부모 타입으로 다루게 하려는 경우에는 `public` 상속을 쓴다. 부모 클래스의 기능을 내부 구현에만 쓰려는 경우에는 `private`이나 `protected` 상속도 선택할 수 있다. 이 접근 방식은 부모 클래스가 하나일 때도 쓸 수 있다.

> [!NOTE]
> **다중 상속에서 공개할 역할과 내부 구현을 나누기**
>
> C++에서는 클래스 하나가 여러 기초 클래스를 상속할 수 있다. 이를 **다중 상속**이라고 한다. 아래에서 `Report`는 외부에 출력할 수 있는 객체(`Printable`)로 공개되며, 제목을 꾸미는 기능(`HeadingStyle`)은 보고서의 내부 구현에 쓴다. `Printable`의 `Print() = 0`은 출력 함수를 선언만 해 두고, 실제 출력 방법은 `Report` 같은 파생 클래스에서 정한다는 뜻이다.
>
> ```cpp
> #include <iostream>
> #include <string>
>
> class Printable {
> public:
>     virtual ~Printable() = default;
>     virtual void Print() const = 0;
> };
>
> class HeadingStyle {
> public:
>     std::string FormatHeading(const std::string& title) const {
>         return "== " + title + " ==";
>     }
> };
>
> class Report : public Printable, private HeadingStyle {
> public:
>     void Print() const override {
>         std::cout << FormatHeading("Report") << '\n';
>     }
> };
>
> void PrintDocument(const Printable& document) {
>     document.Print();
> }
>
> void PrintHeading(const HeadingStyle& style, const std::string& title) {
>     std::cout << style.FormatHeading(title) << '\n';
> }
>
> int main() {
>     HeadingStyle style;
>     PrintHeading(style, "Summary");  // == Summary ==
>
>     Report report;
>     PrintDocument(report);           // == Report ==
>     // PrintHeading(report, "Summary");  // private 상속이므로 컴파일 오류
> }
> ```
>
> **`Report`가 `HeadingStyle`을 상속하는 방식**
>
> `Report`는 `Printable`을 공개 상속하므로 위 예제의 `PrintDocument(report)`는 동작한다. 이제 `HeadingStyle` 앞의 지정자만 `public`, `protected`, `private`으로 바꿔 본다. `FormatHeading()`의 선언은 세 경우 모두 공개 함수로 그대로 둔다.
>
> **외부에서 `PrintHeading(report, "Summary")` 호출**
>
> `PrintHeading()`은 `HeadingStyle` 참조를 받아 제목을 꾸민다. `public HeadingStyle`이면 외부에서 `report`를 이 함수에 넘길 수 있어 `== Summary ==`가 출력된다. `protected`나 `private`이면 외부에서 `report`를 `HeadingStyle` 참조로 넘길 수 없다.
>
> **`SalesReport`에서 `FormatHeading()` 직접 호출**
>
> 위 예제의 `Report`와 `main()`을 아래 코드로 교체해 보자. `SalesReport`가 자기 제목을 정해 `FormatHeading()`을 직접 호출한다.
>
> ```cpp
> class Report : public Printable, protected HeadingStyle {
> public:
>     void Print() const override {
>         std::cout << FormatHeading("Report") << '\n';
>     }
> };
>
> class SalesReport : public Report {
> public:
>     void Print() const override {
>         std::cout << FormatHeading("Sales report") << '\n';
>     }
> };
>
> int main() {
>     SalesReport report;
>     PrintDocument(report);  // == Sales report ==
> }
> ```
>
> `public HeadingStyle`이어도 `SalesReport`에서 같은 함수를 호출할 수 있다. `private HeadingStyle`이면 `Report` 내부에서는 상속받은 `FormatHeading()`을 호출할 수 있지만, `SalesReport`에서 같은 방식으로 호출하면 컴파일 오류가 난다.
>
> 제목을 꾸미는 기능만 재사용한다면, `HeadingStyle` 객체를 `Report`의 멤버로 두는 합성으로도 표현할 수 있다.
>
> | `Report`가 `HeadingStyle`을 상속하는 방식 | 외부에서 `PrintHeading(report, "Summary")` 호출 | `SalesReport`에서 `FormatHeading()` 직접 호출 |
> | ----------------------------------------- | ----------------------------------------------- | --------------------------------------------- |
> | `public`                                  | 가능                                            | 가능                                          |
> | `protected`                               | 불가능                                          | 가능                                          |
> | `private`                                 | 불가능                                          | 불가능                                        |

### IS-A와 HAS-A 구분하기

- **IS-A(일종이다)** → 대학생은 사람의 일종이다. 사람을 받는 함수에 대학생을 넘겨도 함수가 기대하는 동작이 유지되는 관계는 공개 상속으로 표현할 수 있다.
- **HAS-A(가지고 있다)** → 경찰은 장비를 가지고 있다. `Police`가 `Gun`을 멤버로 두는 것처럼, 필요한 객체를 멤버로 포함하는 방식을 **합성**이라고 한다. 장비가 없는 상태도 표현하려면 C++17의 `std::optional<Gun>`을 쓸 수 있다.

---

## 심화 · Chromium은 상속을 어떻게 쓰는가?

### 다중 상속 · 주소창 자동완성의 `ShortcutsBackend`

Chromium 주소창의 자동완성은 사용자가 이전에 선택한 제안을 다시 표시하는 데 쓸 데이터를 저장한다. 이 데이터를 관리하는 `ShortcutsBackend`는 서비스로서 종료 처리를 해야 하고, 방문 기록과 검색 엔진 설정이 바뀔 때도 대응해야 한다. 실제 헤더에서 클래스 선언 첫 부분을 발췌하면 다음과 같다. [Chromium `shortcuts_backend.h`](https://chromium.googlesource.com/chromium/src/+/main/components/omnibox/browser/shortcuts_backend.h)

```cpp
class ShortcutsBackend : public RefcountedKeyedService,
                         public history::HistoryServiceObserver,
                         public TemplateURLServiceObserver {
```

| 기초 클래스                       | `ShortcutsBackend`에서 맡는 역할                                                                                                                                               | IS-A 관계                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| `RefcountedKeyedService`          | `ShutdownOnUIThread()`에서 방문 기록 알림 등록을 해제한다.                                                                                        | 서비스 종료 절차에 참여하는 서비스의 일종이다. |
| `history::HistoryServiceObserver` | 방문 기록 삭제 알림을 받는다. `OnHistoryDeletions()`는 전체 기록을 지웠다면 저장된 제안 데이터를 모두 삭제하고, 일부만 지웠다면 삭제된 주소에 해당하는 데이터를 찾아 삭제한다. | 방문 기록 서비스의 관찰자다.                   |
| `TemplateURLServiceObserver`      | 검색 엔진 설정의 변경 알림을 받는다. `OnTemplateURLServiceChanged()`는 삭제되었거나 비활성화된 검색 키워드와 연결된 데이터를 정리한다.                                         | 검색 엔진 설정 서비스의 관찰자다.              |

세 역할의 실제 구현은 같은 파일에서 확인할 수 있다. [Chromium `shortcuts_backend.cc`](https://chromium.googlesource.com/chromium/src/+/main/components/omnibox/browser/shortcuts_backend.cc)

예를 들어 방문 기록을 삭제하면, 방문 기록 서비스는 등록된 관찰자에게 `OnHistoryDeletions()`를 호출한다. **관찰자(observer)**는 다른 객체에서 일어난 일을 알림으로 받는 객체다. 방문 기록 서비스는 그 객체를 `HistoryServiceObserver`로 다룬다. 실제 객체가 `ShortcutsBackend`라면 이 클래스가 오버라이드한 함수가 실행된다. 1절에서 직원의 공통 타입으로 `GetPay()`를 호출했을 때 실제 직원 유형에 맞는 계산이 실행되는 것과 같은 원리다. [Chromium `history_service.cc`](https://chromium.googlesource.com/chromium/src/+/main/components/history/core/browser/history_service.cc)

> [!NOTE]
> **상속으로 역할을 맡고, 멤버로 등록을 관리한다**
>
> `ShortcutsBackend`는 두 관찰자 타입을 공개 상속하고, 생성자에서 각 서비스에 알림을 등록한다. 등록 상태는 `base::ScopedObservation` 타입의 멤버가 관리한다. 4절의 `public Printable`처럼 다른 코드가 객체를 기초 타입으로 다룰 수 있게 하고, 알림에 연결하는 작업은 멤버 객체에 맡기는 구조다. [클래스 선언과 멤버](https://chromium.googlesource.com/chromium/src/+/main/components/omnibox/browser/shortcuts_backend.h) · [생성자와 등록 코드](https://chromium.googlesource.com/chromium/src/+/main/components/omnibox/browser/shortcuts_backend.cc)

### 단일 상속 · 환경설정 변경을 전달하는 `PrefChangeRegistrar`

환경설정 변경 알림을 받는 클래스인 `PrefChangeRegistrar`는 기초 클래스 하나를 공개 상속한다. 아래는 실제 헤더의 선언 첫 줄이다. `COMPONENTS_PREFS_EXPORT`는 빌드에서 클래스의 공개 범위를 지정하는 매크로다. 상속 관계는 `: public PrefObserver`에 드러난다. [Chromium `pref_change_registrar.h`](https://github.com/chromium/chromium/blob/main/components/prefs/pref_change_registrar.h)

```cpp
class COMPONENTS_PREFS_EXPORT PrefChangeRegistrar final : public PrefObserver {
```

`PrefChangeRegistrar`는 설정 항목을 등록할 때 `service_->AddPrefObserver(path, this);`를 호출한다. 이때 환경설정 서비스에는 자신을 `PrefObserver`로 넘긴다. 이후 설정이 바뀌면 서비스가 `OnPreferenceChanged()`를 호출하고, `PrefChangeRegistrar`는 그 항목에 등록된 함수가 있으면 실행한다. 클래스 선언의 `final`은 다른 클래스가 `PrefChangeRegistrar`를 다시 상속할 수 없다는 뜻이다. 공개 상속으로 관찰자 역할을 제공하면서 구현 클래스의 추가 상속은 막은 사례다. [Chromium `pref_change_registrar.cc`](https://chromium.googlesource.com/chromium/src/+/main/components/prefs/pref_change_registrar.cc)
