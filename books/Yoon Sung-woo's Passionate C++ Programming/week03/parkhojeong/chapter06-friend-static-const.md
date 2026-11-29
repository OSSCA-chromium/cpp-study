# 3주차 — Chapter 06

## friend, static, const, 크로미움 코드로 다시 읽기

> 『열혈 C++ 프로그래밍』 Chapter 06 「friend와 static 그리고 const」를 읽고, 같은 개념이 Chromium 코드에서 어떻게 쓰이는지 정리한 글입니다.

세 키워드는 서로 관련이 없어 보이지만, 모두 **누가 무엇을 바꿀 수 있고 누가 무엇에 접근할 수 있는지**를 정합니다. 크로미움에서는 이 규칙을 컴파일러가 검사하게 만드는 데 이 키워드들을 씁니다.

---

### 1. const와 관련해서 아직 못다한 이야기

#### const 객체는 const 멤버 함수만 호출할 수 있다

```cpp
class SoSimple {
 public:
  explicit SoSimple(int n) : num_(n) {}
  int GetData() const { return num_; }
  void AddNum(int n) { num_ += n; }

 private:
  int num_;
};

const SoSimple obj(20);
obj.GetData();   // OK
obj.AddNum(10);  // 컴파일 오류: const 객체로 비 const 함수 호출
```

`const` 객체는 상태를 바꾸지 않겠다는 약속입니다. 그래서 상태를 바꿀 가능성이 있는 함수, 즉 `const`가 붙지 않은 멤버 함수는 호출할 수 없습니다.

#### const 유무로 함수를 오버로딩할 수 있다

책은 `const` 유무만 달라도 서로 다른 함수로 오버로딩된다고 설명합니다. 크로미움의 `base::Value`가 이 방식을 그대로 씁니다(`base/values.h`).

```cpp
const DictValue& GetDict() const LIFETIME_BOUND;
DictValue& GetDict() LIFETIME_BOUND;
```

```cpp
void Read(const base::Value& v) {
  v.GetDict().Set("k", 1);  // 컴파일 오류: const DictValue&가 반환됨
}
void Write(base::Value& v) {
  v.GetDict().Set("k", 1);  // OK: DictValue&가 반환됨
}
```

호출하는 객체가 `const`면 `const` 버전이 선택되어 읽기 전용 참조를 돌려줍니다. **`const` 오버로딩 덕분에 `const`가 객체 안의 데이터까지 그대로 전달됩니다.**

---

### 2. 클래스와 함수에 대한 friend 선언

#### friend는 private에 접근할 권한을 준다

```cpp
class Boy {
 private:
  int height_;
  friend class Girl;  // Girl은 Boy의 private 멤버에 접근 가능
};
```

책은 friend가 정보 은닉을 무너뜨릴 수 있으니 **꼭 필요할 때만** 쓰라고 강조합니다. 크로미움도 같은 입장이라, friend가 필요한 대표적인 상황마다 범위를 좁힌 도구를 마련해 두었습니다.

#### 테스트에만 private을 열기: `FRIEND_TEST_ALL_PREFIXES`

private 함수를 단위 테스트에서 직접 확인하고 싶을 때가 있습니다. 클래스 전체를 friend로 열지 않고, **특정 테스트 하나만** friend로 지정합니다(`base/gtest_prod_util.h`).

```cpp
class MyClass {
 private:
  void MyMethod();
  FRIEND_TEST_ALL_PREFIXES(MyClassTest, TestName);
};
```

이름에 `ALL_PREFIXES`가 붙은 이유는 테스트 이름 앞에 `DISABLED_`나 `FLAKY_`가 붙어도 friend 선언이 그대로 유지되게 하기 때문입니다.

#### friend 범위를 생성자 하나로 좁히기: `base::PassKey`

`Foo`의 생성자를 `Manager`만 호출할 수 있게 하고 싶다고 해 봅시다. friend로 해결하면 이렇게 됩니다.

```cpp
class Foo {
 private:
  Foo();
  int secret_;
  friend class Manager;  // Manager는 생성자뿐 아니라 secret_까지 전부 접근 가능
};
```

필요한 건 생성자 호출 권한 하나인데, friend는 private 멤버 **전부**를 열어 버립니다. 크로미움은 이 문제를 `PassKey`로 해결합니다(`base/types/pass_key.h`).

```cpp
template <typename T>
class PassKey<T> {
  friend T;              // T만 PassKey를 만들 수 있다
  PassKey() = default;   // 생성자는 private
};
```

```cpp
class Foo {
 public:
  Foo(base::PassKey<Manager>);  // public이지만 PassKey가 있어야 호출 가능
};

class Manager {
 public:
  using PassKey = base::PassKey<Manager>;
  Manager() : foo_(blink::MakeGarbageCollected<Foo>(PassKey())) {}
};
```

두 방식을 비교하면 이렇습니다.

| | `friend class Manager` | `PassKey<Manager>` |
|---|---|---|
| friend 선언 위치 | `Foo` 안 | `PassKey` 안 (`friend T;`) |
| `Manager`가 접근할 수 있는 것 | `Foo`의 private 멤버 전부 | `PassKey<Manager>`의 생성자 하나 |
| `Foo`의 private 멤버 | 노출됨 | 노출되지 않음 |

`Foo`에는 friend 선언이 없습니다. friend 관계는 내용이 거의 없는 `PassKey`와 `Manager` 사이에만 생기고, `Manager`는 그 덕분에 `PassKey<Manager>` 객체를 만들 수 있습니다. `Foo`의 생성자는 public이지만 이 객체를 인자로 요구하므로, 결국 `Manager`만 `Foo`를 만들 수 있습니다. **friend 관계를 열쇠 객체 하나로 옮겨서, 공개되는 범위를 생성자 호출 권한 하나로 줄입니다.**

#### 하지 말아야 할 friend: `std::make_unique`

크로미움 스타일 가이드(`styleguide/c++/c++-dos-and-donts.md`)는 private 생성자를 우회하려고 `std::make_unique`를 friend로 선언하지 말라고 명시합니다.

```cpp
// DON'T
friend std::unique_ptr<Bad> std::make_unique<Bad>();  // Lost access control
```

`std::make_unique`는 누구나 호출할 수 있으므로, 이걸 friend로 만들면 결국 **아무나 생성자를 호출할 수 있게 됩니다.** 가이드는 대신 `base::WrapUnique(new Okay())`를 쓰라고 합니다. friend는 권한을 받는 쪽이 누구인지 정확히 알 때만 의미가 있다는 예입니다.

---

### 3. C++에서의 static

#### static 멤버 변수: 객체가 아니라 클래스에 속한다

static 멤버 변수는 객체마다 따로 생기지 않고 클래스에 하나만 존재합니다. 크로미움에서는 주로 **클래스에 속한 상수**를 이렇게 정의합니다(`base/time/time.h`).

```cpp
template <class TimeClass>
class TimeBase {
 public:
  static constexpr int64_t kHoursPerDay = 24;
  static constexpr int64_t kSecondsPerMinute = 60;
  static constexpr int64_t kMillisecondsPerSecond = 1000;
  ...
};
```

책에서 다루는 `const static` 멤버에 해당합니다. `constexpr`을 쓰면 컴파일 시점에 값이 정해지고, 클래스 밖에서 따로 정의하지 않아도 됩니다.

#### static 멤버 함수: 객체 없이 호출한다

static 멤버 함수는 `this`가 없으므로 객체 없이 `클래스이름::함수()`로 호출합니다. 크로미움에서 가장 흔한 예는 현재 시각을 얻는 함수입니다.

```cpp
// base/time/time.h
static Time Now();

base::Time now = base::Time::Now();
```

#### 전역 static 객체는 금지된다: `base::NoDestructor`

책은 함수 안의 static 변수가 처음 호출될 때 한 번만 초기화되고 프로그램이 끝날 때까지 유지된다고 설명합니다. 크로미움은 여기에 제약을 둡니다. **전역 생성자와 전역 소멸자를 금지**합니다.

- 전역 생성자(static initializer)는 프로그램 시작을 느리게 합니다. 크로미움은 Linux, Mac, Android 등에서 그 개수를 정해 두고 늘어나지 않는지 검사합니다(`docs/static_initializers.md`).
- 전역 소멸자는 종료 시점에 순서를 예측하기 어려운 정리 작업을 일으킵니다. 크로미움 빌드는 이를 `-Wexit-time-destructors` 경고로 잡습니다(`build/config/compiler/BUILD.gn`).

그래서 소멸자가 있는 타입을 static으로 둘 때는 **함수 안의 static + `base::NoDestructor`** 조합을 씁니다. `base/no_destructor.h`의 주석이 이유를 그대로 설명합니다.

> Chromium bans global constructors and destructors: using a function-local static variable prevents the former, while using `base::NoDestructor<T>` prevents the latter.

실제 예는 지난 글에서 본 `GURL`에 있습니다(`url/gurl.cc`).

```cpp
// static 멤버 함수 + 함수 안 static + NoDestructor
const GURL& GURL::EmptyGURL() {
  static base::NoDestructor<GURL> empty_gurl;
  return *empty_gurl;
}
```

- 함수 안 static이라 첫 호출 때 생성되므로 **전역 생성자가 없습니다.**
- `NoDestructor`로 감싸서 프로그램 종료 시 **소멸자가 실행되지 않습니다.**

#### mutable: const 함수 안에서도 바꿀 수 있는 멤버

책은 `mutable`을 "const 함수 안에서 예외적으로 값을 바꿀 수 있게 하는 키워드"로 소개하면서, 꼭 필요할 때만 쓰라고 합니다. 크로미움에서 가장 흔한 쓰임은 **락**입니다(`base/i18n/locale_holder.h`, `.cc`).

```cpp
class ThreadSafeLocaleHolder final {
 public:
  LanguageTag GetLocale() const;

 private:
  mutable base::Lock lock_;
  ...
};

LanguageTag ThreadSafeLocaleHolder::GetLocale() const {
  base::AutoLock lock(lock_);  // const 함수지만 락은 잡고 풀어야 한다
  return locale_;
}
```

`GetLocale()`은 값을 읽기만 하므로 `const`가 맞습니다. 하지만 여러 스레드에서 안전하게 읽으려면 락을 잡고 풀어야 하고, 이는 `lock_`의 상태를 바꿉니다. 락은 객체의 논리적 상태가 아니라 구현 세부이므로 `mutable`로 둡니다. **`const`는 비트 단위로 아무것도 안 바뀐다는 뜻이 아니라, 바깥에서 보이는 상태가 안 바뀐다는 뜻입니다.** 크로미움에서 `mutable base::Lock`을 쓰는 헤더 파일은 이 글을 쓰는 시점에 200개입니다.

---

### 4. 정리

| 키워드 | 책의 핵심 | 크로미움에서의 쓰임 |
|---|---|---|
| `const` 멤버 함수 | const 객체는 const 함수만 호출 | `GetDict()`의 const 오버로딩으로 읽기 전용을 끝까지 전달 |
| `friend` | 꼭 필요할 때만 | `FRIEND_TEST_ALL_PREFIXES`, `PassKey`로 범위를 최소화 |
| `static` 멤버 | 클래스에 하나만 존재 | `static constexpr` 상수, `Time::Now()` 같은 static 함수 |
| 함수 안 `static` | 처음 한 번만 초기화 | 전역 생성자·소멸자 금지 → `NoDestructor`와 함께 사용 |
| `mutable` | const 함수 안의 예외 | const 읽기 함수의 `mutable base::Lock` |

세 키워드 모두 **규칙을 사람의 주의가 아니라 컴파일러 검사로 지키게 하는 도구**입니다. 크로미움은 여기에 `PassKey`, `NoDestructor` 같은 작은 도구를 더해 그 범위를 더 좁힙니다.
