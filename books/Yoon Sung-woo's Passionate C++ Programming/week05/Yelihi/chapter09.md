# Chapter 9 정리

## 1. 같은 함수가 왜 모호할까?

`MiddleDerivedOne`과 `MiddleDerivedTwo`가 모두 `Base`를 상속하고, `LastDerived`가 두 클래스를 상속한다. 한 클래스가 여러 기초 클래스를 상속하는 것을 **다중 상속**이라고 한다. 이 예처럼 공통 조상에 이르는 두 경로가 생기면 **다이아몬드 상속**이라고 부른다.

두 중간 클래스가 `public Base`로 일반 상속하면 `LastDerived` 객체 안에는 경로마다 `Base`가 하나씩 들어간다. 완성된 객체 안에 포함된 이 각각의 `Base` 부분을 **기초 클래스 부분 객체**라고 한다.

```text
LastDerived
├─ MiddleDerivedOne
│  └─ Base (base_val = 100)
└─ MiddleDerivedTwo
   └─ Base (base_val = 200)
```

두 경로에서 실행할 함수 본문은 같은 `Base::SimpleFunc()`다. 하지만 함수 안의 `this`가 어느 `Base` 부분을 가리키느냐에 따라 읽는 `base_val`이 달라진다. 그래서 `LastDerived` 안에서 경로를 지정하지 않고 `SimpleFunc()`를 호출하면 모호하다. `Base* bptr = &ld;`도 어느 `Base`를 가리킬지 정할 수 없어 컴파일되지 않는다.

아래는 그대로 실행할 수 있는 전체 예제다. 두 중간 클래스의 상속 선언에서 각각 `public Base`를, 생성자에서 각자 전달하는 `100`과 `200`을 확인하자. `ComplexFunc()`는 클래스 이름을 붙여 어떤 경로를 거칠지 지정한다.

```cpp
#include <iostream>

class Base {
private:
    int base_val;
public:
    Base(int n = 10) : base_val(n) {}

    void SimpleFunc() {
        std::cout << "Base::SimpleFunc, base_val = " << base_val << '\n';
    }
};

class MiddleDerivedOne : public Base {
public:
    MiddleDerivedOne() : Base(100) {}
};

class MiddleDerivedTwo : public Base {
public:
    MiddleDerivedTwo() : Base(200) {}
};

class LastDerived : public MiddleDerivedOne, public MiddleDerivedTwo {
public:
    void ComplexFunc() {
        MiddleDerivedOne::SimpleFunc();
        MiddleDerivedTwo::SimpleFunc();
    }
};

int main() {
    LastDerived ld;
    ld.ComplexFunc();
}
```

```text
Base::SimpleFunc, base_val = 100
Base::SimpleFunc, base_val = 200
```

호출의 모호성을 확인하려면 `ComplexFunc()` 본문의 두 호출을 `SimpleFunc();` 한 줄로 바꿔 본다. 두 경로가 서로 다른 `Base` 부분 객체로 이어지므로 컴파일 오류가 난다.

> [!NOTE]
> **기초 타입으로 변환하기**
>
> 파생 객체를 기초 클래스의 포인터나 참조로 다루는 변환을 **업캐스팅**이라고 한다. 여기서는 `Base* bptr = &ld;`가 모호하므로, `MiddleDerivedOne* one = &ld;`로 경로를 먼저 고르고 `Base* bptr = one;`으로 변환할 수 있다. 호출 경로나 변환 경로를 정해도 객체 안의 두 `Base`는 각자 상태를 유지한다.

## 2. 두 경로에서 같은 Base를 쓰고 싶다면?

1절의 전체 예제와 비교해 보자. 이번에는 두 중간 클래스가 `virtual public Base`로 상속한다. 이를 **가상 상속**이라고 한다. `LastDerived` 객체 안에서 두 경로가 하나의 `Base` 부분 객체를 공유하므로, 어느 쪽을 거쳐도 같은 `base_val`을 읽는다. `SimpleFunc()`에는 여전히 `virtual`이 붙어 있지 않다.

```cpp
#include <iostream>
using namespace std;

class Base {
private:
    int base_val;
public:
    Base(int n = 10) : base_val(n) {}
    void SimpleFunc() { // 일반 멤버함수 (비-가상)
        cout << "Base::SimpleFunc, base_val = " << base_val << endl;
    }
};

class MiddleDerivedOne : virtual public Base {
public:
    MiddleDerivedOne() : Base(100) {}
    void MiddleFuncOne() { SimpleFunc(); } // 모호성 없이 호출 가능
};

class MiddleDerivedTwo : virtual public Base {
public:
    MiddleDerivedTwo() : Base(200) {}
    void MiddleFuncTwo() { SimpleFunc(); } // 모호성 없이 호출 가능
};

class LastDerived : public MiddleDerivedOne, public MiddleDerivedTwo {
public:
    LastDerived() : Base(300) {} // 가상상속이므로 최하위 클래스에서 Base 초기화
    void ComplexFunc() {
        SimpleFunc(); // 모호성 없이 호출 가능
    }
};

int main() {
    LastDerived ld;
    ld.ComplexFunc(); // Base::SimpleFunc, base_val = 300 출력
    return 0;
}
```

이제 `ld.ComplexFunc()`는 경로를 따로 지정하지 않아도 `Base::SimpleFunc()`를 호출한다. `MiddleFuncOne()`이나 `MiddleFuncTwo()`를 호출해도 같은 `Base`의 값인 `300`을 출력한다.

### 공유하는 Base는 누가 초기화할까?

`MiddleDerivedOne`을 단독으로 만들면 `Base(100)`이 실행된다. 반면 `LastDerived`를 만들 때는 전체 객체의 타입인 `LastDerived`가 공유 `Base`를 먼저 한 번 초기화한다. 그래서 중간 클래스에 적힌 `Base(100)`과 `Base(200)`은 이때 실행되지 않고, `LastDerived`가 지정한 `Base(300)`이 실행된다. `LastDerived`가 `Base(300)`을 생략하면 이 예제에서는 인자 없이 `Base`를 초기화하므로 값이 `10`이 된다.

### 업캐스팅하면 포인터에 어떤 주소가 들어갈까?

1절과 2절의 전체 예제를 각각 별도의 파일로 두고, 각 `main()`의 `LastDerived ld;` 바로 다음에 아래 코드를 붙인다. 출력되는 주소는 실행 환경에 따라 달라질 수 있으므로 마지막 줄의 `false`와 `true`를 비교하면 된다.

```cpp
MiddleDerivedOne* one = &ld;
MiddleDerivedTwo* two = &ld;
Base* left = one;
Base* right = two;

std::cout << "LastDerived: " << static_cast<const void*>(&ld) << '\n';
std::cout << "MiddleDerivedOne: " << static_cast<const void*>(one) << '\n';
std::cout << "MiddleDerivedTwo: " << static_cast<const void*>(two) << '\n';
std::cout << "Base via one: " << static_cast<const void*>(left) << '\n';
std::cout << "Base via two: " << static_cast<const void*>(right) << '\n';
std::cout << std::boolalpha << (left == right) << '\n';
```

`static_cast<const void*>`는 이미 얻은 주소를 출력하기 위해 포인터 타입을 바꾼다. `left`와 `right`가 각각 어느 `Base`를 가리키는지는 앞의 업캐스팅에서 결정된다.

| 확인할 것                               | 두 경로 모두 일반 상속                          | 두 경로 모두 가상 상속                 |
| --------------------------------------- | ----------------------------------------------- | -------------------------------------- |
| `Base* direct = &ld;`                   | 어느 `Base`를 고를지 모호해 컴파일 오류가 난다. | 공유 `Base`를 가리킨다.                |
| 중간 클래스를 거쳐 얻은 `left`, `right` | 서로 다른 `Base`의 주소다.                      | 두 주소가 모두 같은 `Base`를 가리킨다. |
| `left == right`                         | `false`                                         | `true`                                 |

**`Base* right = two;`에서 공유 `Base`의 주소는 어떻게 찾을까?** `MiddleDerivedTwo`가 단독 객체일 때와 `LastDerived`의 일부일 때는 공유 `Base`까지의 거리가 달라질 수 있다. Itanium C++ ABI를 따르는 구현에서는 필요할 때 `two`가 가리키는 부분의 숨은 테이블 포인터(`vptr`)를 따라가, **가상 테이블(vtable)**에서 `Base`까지의 거리인 **오프셋**을 읽는다. 기준 주소에 그 거리를 더하면 공유 `Base`의 주소를 얻는다. 위 예제의 `SimpleFunc()`는 일반 함수이지만, 가상 상속에서 주소를 찾는 데는 이 테이블 정보가 쓰일 수 있다. [Itanium C++ ABI의 가상 기초 클래스 오프셋](https://itanium-cxx-abi.github.io/cxx-abi/abi.html#vtable-components)

## 3. Base 포인터로 가상 함수를 호출하면 무엇이 실행될까?

두 경로가 하나의 `Base`를 공유하는 구조는 그대로 두고, 이번에는 `Base::SimpleFunc()` 앞에 `virtual`을 붙인다. 이제 `Base*`로 호출해도 실제 객체에 맞는 구현이 실행된다. 아래에서는 `MiddleDerivedOne`만 `SimpleFunc()`를 오버라이드한다.

```cpp
#include <iostream>
using namespace std;

class Base {
protected:
    int base_val;
public:
    Base(int n = 10) : base_val(n) {}
    virtual void SimpleFunc() { // 가상함수
        cout << "Base::SimpleFunc, base_val = " << base_val << endl;
    }
    virtual ~Base() {}
};

class MiddleDerivedOne : virtual public Base {
public:
    MiddleDerivedOne() : Base(100) {}
    void SimpleFunc() override { // MiddleDerivedOne에서만 오버라이딩
        cout << "MiddleDerivedOne::SimpleFunc, base_val = " << base_val << endl;
    }
};

class MiddleDerivedTwo : virtual public Base {
public:
    MiddleDerivedTwo() : Base(200) {}
    // SimpleFunc()를 오버라이딩하지 않음
};

class LastDerived : public MiddleDerivedOne, public MiddleDerivedTwo {
public:
    LastDerived() : Base(300) {}
    void ComplexFunc() {
        SimpleFunc(); // 실제 객체에 맞는 가상 함수 호출
    }
};

int main() {
    LastDerived ld;
    Base* bptr = &ld; // 업캐스팅: 단일 Base 서브오브젝트를 가리킴

    ld.ComplexFunc();   // MiddleDerivedOne::SimpleFunc, base_val = 300
    bptr->SimpleFunc(); // MiddleDerivedOne::SimpleFunc, base_val = 300 (동적 다형성)
    return 0;
}
```

> [!NOTE]
> **동적 다형성**
>
> `bptr->SimpleFunc()`를 호출할 수 있는지는 포인터의 선언 타입인 `Base*`를 기준으로 확인한다. `Base`에 `SimpleFunc()`가 있고 가상 함수로 선언되어 있으므로, 어느 구현이 실행될지는 실제로 가리키는 객체에 따라 달라진다. 실제 객체가 `Base`라면 `Base::SimpleFunc()`가, 위 예제처럼 `LastDerived`라면 그 객체의 최종 오버라이더인 `MiddleDerivedOne::SimpleFunc()`가 실행된다. 같은 호출을 여러 타입의 객체에 적용하고 각 객체에 맞는 동작을 얻는 것을 **동적 다형성**이라고 한다.

`bptr`에는 업캐스팅으로 얻은 공유 `Base`의 주소가 이미 들어 있다. 이제 **`bptr->SimpleFunc()`에서 어느 구현을 실행할지** 정한다. 컴파일러가 테이블을 사용하는 경우, 공유 `Base` 부분의 `vptr`을 따라가 vtable에서 `SimpleFunc()`에 해당하는 **함수 항목**을 찾는다. 이 항목은 `MiddleDerivedOne::SimpleFunc()`를 실행하도록 연결한다. 필요하면 호출 과정에서 `this`를 `MiddleDerivedOne` 부분의 주소로 보정한다. 함수가 `base_val`을 읽으면 공유 `Base`의 값인 `300`이 나온다. [Itanium C++ ABI의 가상 테이블과 호출 규칙](https://itanium-cxx-abi.github.io/cxx-abi/abi.html#vtable)

2절의 변환에서 읽은 항목은 **`Base`까지의 거리**이고, 이번 호출에서 참조한 항목은 **실행할 함수로 연결되는 항목**이다. C++은 주소 변환과 호출 결과를 규정하며, 테이블의 구체적인 배치와 사용 방식은 구현에 따라 달라진다.

> [!NOTE]
> **최종 오버라이더**
>
> 가상 함수 호출에서 해당 기초 클래스 부분 객체에 대해 최종적으로 실행되는 구현을 **최종 오버라이더**라고 한다. 이 예제에서는 `MiddleDerivedOne::SimpleFunc()`가 공유 `Base`의 `SimpleFunc()`에 대한 유일한 최종 오버라이더다. [C++ 표준 초안의 가상 함수 규칙](https://timsong-cpp.github.io/cppwp/n4950/class.virtual)

### 두 중간 클래스가 모두 오버라이드하면?

`MiddleDerivedTwo`에도 `void SimpleFunc() override`를 추가하면, 공유 `Base`의 같은 가상 함수에 서로 다른 최종 오버라이더가 생긴다. 이 경우 호출 문장을 지워도 `LastDerived`의 클래스 정의 자체가 컴파일되지 않는다. `LastDerived`에서 다시 오버라이드해 두 경로에 적용할 구현을 정하면 해결된다. 두 중간 클래스에 오버라이드가 있는 상태에서, 아래 함수를 `LastDerived`의 `public:` 영역에 있는 `ComplexFunc()` 앞에 추가한다.

```cpp
void SimpleFunc() override {
    MiddleDerivedOne::SimpleFunc();
}
```

이제 `Base*`로 부르면 먼저 `LastDerived::SimpleFunc()`가 실행되고, 그 안에서 이름을 명시한 `MiddleDerivedOne` 구현을 호출한다. 앞에서는 **어느 `Base`를 쓸지** 경로를 골랐고, 여기서는 **공유 `Base`의 가상 함수가 어떤 구현을 쓸지** 클래스에서 정했다.

## 4. Chromium에서는 어디에 썼을까? (AI Search)

Chromium의 `DevToolsTrustTokenBrowsertest`는 브라우저 테스트 하나에서 개발자 도구 프로토콜과 Trust Token 테스트 서버를 함께 사용한다. 이 두 테스트 기반 클래스가 공통으로 쓰는 `ContentBrowserTest`를 어떻게 공유하고, 양쪽 준비 코드를 어떻게 실행하는지 살펴보자. 아래 발췌는 Chromium의 같은 리비전에서 상속 선언과 준비·종료 함수에 해당하는 부분만 골랐다. 먼저 누가 공통 기초 클래스를 공유하는지 확인하고, 이어서 프레임워크가 부르는 함수에서 각 중간 클래스의 구현까지 따라간다.

### 두 상속 경로가 만나는 곳

먼저 두 테스트 기반 클래스의 선언을 보면 `ContentBrowserTest` 앞에 각각 `virtual public`이 붙어 있다. 두 클래스에 다른 기초 클래스도 있지만, 여기서 공유하는 것은 `ContentBrowserTest` 부분이다. [프로토콜 테스트 헤더](https://github.com/chromium/chromium/blob/c22be54/content/browser/devtools/protocol/devtools_protocol_test_support.h#L16-L34) · [Trust Token 테스트 헤더](https://github.com/chromium/chromium/blob/c22be54/content/browser/network/trust_token_browsertest.h#L30-L47)

```cpp
class DevToolsProtocolTest : virtual public ContentBrowserTest,
                             public WebContentsDelegate,
                             public TestDevToolsProtocolClient {
 protected:
  void SetUpOnMainThread() override;
  void TearDownOnMainThread() override;
  // 프로토콜 클라이언트 관련 멤버 생략
};

class TrustTokenBrowsertest : virtual public ContentBrowserTest,
                              public WebContentsObserver {
 public:
  void SetUpOnMainThread() override;
  // 접근 관찰 콜백과 테스트 서버 멤버 생략
};
```

최종 테스트 클래스는 이 두 클래스를 공개 상속한다. 직접 상속 목록에 `virtual`이 없더라도, 두 중간 클래스가 이미 `ContentBrowserTest`를 가상 상속했으므로 최종 객체 안에는 `ContentBrowserTest` 부분이 하나만 생긴다. [최종 테스트 클래스](https://github.com/chromium/chromium/blob/c22be54/content/browser/devtools/devtools_trust_token_browsertest.cc#L21-L31)

```text
DevToolsTrustTokenBrowsertest
├─ DevToolsProtocolTest ──┐
└─ TrustTokenBrowsertest ─┴─ ContentBrowserTest (공유)
```

### 준비와 종료는 어디서 실행할까?

테스트 프레임워크의 `BrowserTestBase`는 테스트 본문 앞에서 `SetUpOnMainThread()`를, 본문 뒤에서 `TearDownOnMainThread()`를 가상 호출한다. 이 예에서 실행되는 첫 구현은 두 함수 모두 최종 테스트 클래스인 `DevToolsTrustTokenBrowsertest`의 오버라이드다. [프레임워크 호출 지점](https://github.com/chromium/chromium/blob/c22be54/content/public/test/browser_test_base.cc#L909-L939)

두 중간 클래스의 헤더에 있는 `SetUpOnMainThread() override`는 준비 함수를 재정의한다는 선언이다. 아래 `.cc` 코드에는 두 함수의 실제 구현이 있다.

두 중간 클래스는 테스트 준비 작업을 각각 구현한다. `TrustTokenBrowsertest` 쪽에서는 로컬 호스트 이름을 루프백 주소로 연결하도록 설정하고, HTTPS 테스트 서버의 인증서와 요청 처리기를 준비한다. `DevToolsProtocolTest` 쪽의 준비 함수도 테스트 호스트가 루프백 주소를 가리키도록 설정한다. Trust Token 쪽은 마지막에 웹 콘텐츠를 관찰 대상으로 등록하고 서버를 시작한다. [Trust Token 준비 구현](https://github.com/chromium/chromium/blob/c22be54/content/browser/network/trust_token_browsertest.cc#L91-L105) · [프로토콜 준비·종료 구현](https://github.com/chromium/chromium/blob/c22be54/content/browser/devtools/protocol/devtools_protocol_test_support.cc#L27)

```cpp
void TrustTokenBrowsertest::SetUpOnMainThread() {
  host_resolver()->AddRule("*", "127.0.0.1");

  server_.SetSSLConfig(net::EmbeddedTestServer::CERT_TEST_NAMES);
  server_.AddDefaultHandlers(
      base::FilePath(FILE_PATH_LITERAL("content/test/data")));

  SetupCrossSiteRedirector(embedded_test_server());
  SetupCrossSiteRedirector(&server_);

  network::test::RegisterTrustTokenTestHandlers(&server_, &request_handler_);

  TrustTokenBrowsertest::Observe(shell()->web_contents());
  ASSERT_TRUE(server_.Start());
}

void DevToolsProtocolTest::SetUpOnMainThread() {
  host_resolver()->AddRule("*", "127.0.0.1");
}

void DevToolsProtocolTest::TearDownOnMainThread() {
  DetachProtocolClient();
}
```

최종 클래스의 `SetUpOnMainThread()`와 `TearDownOnMainThread()`는 각각 Trust Token 쪽을 먼저 부르고, DevTools 프로토콜 쪽을 이어서 부른다. [최종 테스트 클래스의 준비·종료 구현](https://github.com/chromium/chromium/blob/c22be54/content/browser/devtools/devtools_trust_token_browsertest.cc#L21-L32)

```cpp
class DevToolsTrustTokenBrowsertest : public DevToolsProtocolTest,
                                      public TrustTokenBrowsertest {
 public:
  void SetUpOnMainThread() override {
    TrustTokenBrowsertest::SetUpOnMainThread();
    DevToolsProtocolTest::SetUpOnMainThread();
  }

  void TearDownOnMainThread() override {
    TrustTokenBrowsertest::TearDownOnMainThread();
    DevToolsProtocolTest::TearDownOnMainThread();
  }

  // 테스트 본문에서 사용하는 토큰 조회·검증 도우미 생략
};
```

| 단계 | 최종 테스트 클래스에서 이어지는 호출 |
| --- | --- |
| 준비 | `TrustTokenBrowsertest::SetUpOnMainThread()`로 서버를 준비한 뒤 `DevToolsProtocolTest::SetUpOnMainThread()`를 호출한다. |
| 테스트 본문 | 프레임워크가 해당 테스트의 본문을 실행한다. |
| 종료 | `TrustTokenBrowsertest::TearDownOnMainThread()`는 상속받은 기본 구현을 호출하고, `DevToolsProtocolTest::TearDownOnMainThread()`는 프로토콜 클라이언트를 분리한다. |

`TrustTokenBrowsertest` 헤더에 종료 함수가 따로 선언돼 있지 않은 것은 `BrowserTestBase`의 빈 기본 구현을 상속하기 때문이다. [기본 준비·종료 함수](https://github.com/chromium/chromium/blob/c22be54/content/public/test/browser_test_base.h#L74-L81)

여기서 앞의 `LastDerived` 예제와 같은 두 단계가 보인다. 먼저 **가상 상속**으로 `ContentBrowserTest` 부분을 공유한다. 두 중간 클래스의 포인터를 각각 `ContentBrowserTest*`로 변환한다면 둘 다 같은 부분 객체를 가리킨다. 그다음 **가상 함수 오버라이드**로 테스트 프레임워크가 호출할 준비 동작을 하나로 정한다. 두 중간 클래스가 모두 `SetUpOnMainThread()`를 오버라이드했으므로, 최종 테스트 클래스의 오버라이드가 없으면 공유 기초 부분의 최종 오버라이더가 둘이 된다.

최종 오버라이더 안에서는 `TrustTokenBrowsertest::`와 `DevToolsProtocolTest::`를 붙여 실행할 구현을 명시한다. 이렇게 클래스 이름을 붙인 호출은 가상 호출을 하지 않으므로, 최종 클래스의 함수로 되돌아오지 않고 지정한 구현을 바로 실행한다. 전체 객체에는 공통 기초 부분이 하나 있고, 준비 작업은 최종 클래스가 정한 순서로 두 번의 별도 호출을 통해 실행된다.
