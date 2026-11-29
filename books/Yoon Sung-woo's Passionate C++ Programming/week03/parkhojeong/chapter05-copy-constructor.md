# 3주차 — Chapter 05

블로그 글: https://bako94.tistory.com/365

## 복사 생성자, 크로미움 코드로 다시 읽기

> 『열혈 C++ 프로그래밍』 Chapter 05 「복사 생성자」를 읽고, 같은 개념이 Chromium 코드에서 어떻게 쓰이는지 정리한 글입니다.

책은 얕은 복사 버그를 고치는 도구로 복사 생성자를 소개합니다. 크로미움에서 복사 생성자는 **"이 타입을 복사해도 되는가"를 결정하는 설계 수단**입니다.

---

### 1. 복사 생성자와의 첫 만남

#### 복사 생성자의 모양

```cpp
class SoSimple {
 public:
  SoSimple(int n1, int n2) : num1_(n1), num2_(n2) {}
  SoSimple(const SoSimple& copy) : num1_(copy.num1_), num2_(copy.num2_) {}

 private:
  int num1_;
  int num2_;
};

SoSimple sim2 = sim1;  // SoSimple sim2(sim1); 로 해석되어 복사 생성자 호출
```

- 정의하지 않으면 컴파일러가 **멤버 단위로 복사하는 디폴트 복사 생성자**를 만듭니다.
- 매개변수는 **참조형**이어야 합니다. 값으로 받으면 인자 전달에 또 복사가 필요해 무한 재귀가 되므로, 컴파일러가 이런 선언을 허용하지 않습니다.
- `explicit`을 붙이면 `sim2 = sim1` 형태의 묵시적 호출이 막힙니다.

#### 크로미움은 디폴트에 맡기지 않는다

크로미움 스타일 가이드(`styleguide/c++/c++-dos-and-donts.md`)는 복사 가능 여부를 **항상 명시**하라고 요구합니다.

```cpp
class TypeName {
 public:
  TypeName(int arg);
  TypeName(const TypeName&) = delete;
  TypeName& operator=(const TypeName&) = delete;
  ...
};
```

선언부만 보고 복사 가능 여부를 알 수 있게 하려는 것입니다. 예전에 쓰던 `DISALLOW_COPY_AND_ASSIGN` 매크로는 `= delete`로 대체되어 현재 소스(서드파티 제외)에는 남아 있지 않습니다.

---

### 2. 깊은 복사와 얕은 복사

#### 책의 예제: 두 번 지워지는 포인터

```cpp
class Person {
 public:
  Person(const char* myname, int myage) {
    name_ = new char[strlen(myname) + 1];
    strcpy(name_, myname);
    age_ = myage;
  }
  ~Person() { delete[] name_; }

 private:
  char* name_;
  int age_;
};

Person man2 = man1;  // 포인터 값만 복사 → 소멸 시 같은 메모리를 두 번 delete[]
```

디폴트 복사 생성자는 포인터가 가리키는 문자열이 아니라 주소만 복사합니다. 해결책은 메모리를 새로 할당하는 **깊은 복사**입니다.

```cpp
Person(const Person& copy) : age_(copy.age_) {
  name_ = new char[strlen(copy.name_) + 1];
  strcpy(name_, copy.name_);
}
```

실제 코드에서는 깊은 복사 말고도 선택지가 더 있습니다. 크로미움에서 네 가지를 찾아보겠습니다.

#### (1) 깊은 복사: `GURL`

`GURL`은 중첩 URL용 `std::unique_ptr<GURL> inner_url_`을 가지므로 직접 깊은 복사를 구현합니다(`url/gurl.cc`).

```cpp
GURL::GURL(const GURL& other)
    : spec_(other.spec_),
      is_valid_(other.is_valid_),
      is_http_or_https_(other.is_http_or_https_),
      parsed_(other.parsed_) {
  if (other.inner_url_)
    inner_url_ = std::make_unique<GURL>(*other.inner_url_);
  ...
}
```

`Person`과 같은 구조입니다. 다만 `spec_`이 `std::string`이라 문자열은 알아서 깊게 복사되고, 직접 처리할 멤버는 `inner_url_` 하나뿐입니다. **스스로 복사할 줄 아는 멤버로 구성하면 직접 짜야 할 깊은 복사가 줄어듭니다.**

#### (2) 의도된 얕은 복사: `scoped_refptr`, `SkBitmap`

자원을 **공유**하는 게 목적이면 얕은 복사가 정답입니다. 이중 해제는 참조 카운트로 막습니다.

```cpp
// base/memory/scoped_refptr.h — 포인터를 복사하고 참조 카운트를 올린다
scoped_refptr(const scoped_refptr& r) : scoped_refptr(r.ptr_) {}
```

`SkBitmap`도 복사하면 픽셀 메모리를 공유합니다(`third_party/skia/include/core/SkBitmap.h`: *"Shares pixels if src has pixels allocated, so both bitmaps reference the same pixels."*). 큰 이미지를 매번 복사하지 않아도 되지만, 복사본을 수정하면 원본도 바뀐다는 점을 알고 써야 합니다.

#### (3) 복사 금지: `base::AutoLock`

`AutoLock`은 `Person`과 같은 구조로, 메모리 대신 **락**을 다룹니다. 생성자에서 락을 잡고 소멸자에서 풉니다(`base/synchronization/lock_impl.h`, 발췌).

```cpp
template <class LockType>
class BasicAutoLock {
 public:
  explicit BasicAutoLock(LockType& lock, ...) : lock_(lock) {
    lock_.Acquire();
  }
  BasicAutoLock(const BasicAutoLock&) = delete;
  BasicAutoLock& operator=(const BasicAutoLock&) = delete;
  ~BasicAutoLock() { lock_.Release(); }

 private:
  LockType& lock_;
};

using AutoLock = internal::BasicAutoLock<Lock>;  // base/synchronization/lock.h
```

`Person`에서 쓴 두 가지 복사 방식을 `AutoLock`에 적용해 보면 둘 다 실패합니다.

| 복사 방식 | `Person` | `AutoLock` |
|---|---|---|
| 얕은 복사(디폴트) | `delete[]` 두 번 → 이중 해제 | `Release()` 두 번 → 이중 해제 |
| 깊은 복사 | 새 메모리 할당 → **해결** | 같은 락을 다시 `Acquire()` → 데드락 또는 크래시 |

메모리는 하나 더 만들 수 있지만, 락은 데이터를 지키는 바로 그 락이어야 해서 하나 더 만들 수 없습니다. 같은 락을 다시 잡는 것도 `base::Lock`이 지원하지 않습니다(`lock.h`: *"Acquiring a lock that is already held by the calling thread is not supported"*). **복제할 수 없는 자원이라면 복사 생성자를 고칠 게 아니라 `= delete`로 선언해 복사 자체를 금지해야 합니다.** 복사 생성자 선언을 코드에서 빼는 것과는 다릅니다. 선언을 빼면 컴파일러가 디폴트 복사 생성자를 다시 만들어 얕은 복사 버그로 돌아갑니다.

복사 생성자를 지우면 실수가 런타임이 아니라 **컴파일 시점에** 드러납니다.

```cpp
base::AutoLock auto_lock(lock_);
base::AutoLock copy = auto_lock;  // error: call to deleted constructor of 'base::AutoLock'
```

락을 넘겨야 할 때를 위해 **이동만 허용하는** `MovableAutoLock`도 있습니다.

```cpp
BasicMovableAutoLock(const BasicMovableAutoLock&) = delete;
BasicMovableAutoLock(BasicMovableAutoLock&& other)
    : lock_(std::exchange(other.lock_, nullptr)) {}  // 원본은 비운다

~BasicMovableAutoLock() {
  if (lock_) lock_->Release();  // 비어 있으면 아무것도 안 함
}
```

복사는 자원을 가진 객체를 둘로 만들고, 이동은 자원의 주인만 바꿉니다. 그래서 `Release()`는 한 번만 호출됩니다.

#### (4) 복사 금지 + 명시적 깊은 복사: `base::Value`

```cpp
// base/values.h
  // Deleted to prevent accidental copying.
  Value(const Value&) = delete;
  Value& operator=(const Value&) = delete;

  // Creates a deep copy of this value.
  Value Clone() const;
```

깊은 복사는 가능하지만 비쌉니다. 복사 생성자는 코드에 드러나지 않으니, `Clone()`이라는 이름 있는 함수로만 복사하게 해서 **비싼 연산이 코드에 보이도록** 했습니다.

| 전략 | 크로미움 예 |
|---|---|
| 깊은 복사를 복사 생성자로 구현 | `GURL` |
| 얕은 복사 + 참조 카운트로 공유 | `scoped_refptr`, `SkBitmap` |
| 복사 금지 (필요하면 이동만 허용) | `AutoLock`, `MovableAutoLock` |
| 복사 금지 + 명시적 깊은 복사 함수 | `base::Value::Clone()` |

---

### 3. 복사 생성자의 호출 시점

책은 복사 생성자가 호출되는 경우를 세 가지로 정리합니다. 크로미움에서는 각 경우를 이렇게 다룹니다.

**① 객체로 객체를 초기화할 때**: 복사가 지워진 타입이면 컴파일 오류입니다. `base::Value v2 = v1;` 대신 `v1.Clone()`이나 `std::move(v1)` 중 하나를 골라야 하므로 의도가 코드에 남습니다.

**② 값으로 인자를 전달할 때**: 읽기만 하면 `const T&`로 받고, 소유가 필요하면 값으로 받아 `std::move`로 넘깁니다.

```cpp
void Inspect(const base::DictValue& dict);                     // 읽기만
void SetDict(base::DictValue dict) { dict_ = std::move(dict); }  // 소유

SetDict(my_dict);             // 컴파일 오류: 복사 금지
SetDict(std::move(my_dict));  // OK
```

**③ 값으로 반환할 때**: 책은 반환 시 임시 객체가 복사 생성된다고 설명하지만, 지금은 대부분 복사가 일어나지 않습니다. C++17부터 prvalue 반환은 복사 생략이 보장되고, 지역 변수 반환은 NRVO나 이동이 적용됩니다. 그래서 복사가 금지된 타입도 값으로 반환할 수 있습니다.

```cpp
base::DictValue BuildDict() {
  base::DictValue dict;
  dict.Set("key", "value");
  return dict;  // 복사 없음 → NRVO 또는 이동
}
```

---

### 4. 정리

크로미움에서 복사 생성자는 타입의 의미를 선언하는 수단입니다.

- **복사해도 되는 값** → 복사를 허용 (`GURL`)
- **자원을 공유하는 핸들** → 얕은 복사 + 참조 카운트 (`scoped_refptr`, `SkBitmap`)
- **복제할 수 없는 자원** → 복사 금지, 필요하면 이동만 (`AutoLock`, `MovableAutoLock`)
- **복사가 비싼 객체** → 복사 금지 + `Clone()` (`base::Value`)

어느 경우든 복사 생성자와 대입 연산자는 **함께, 명시적으로** 선언합니다. 하나만 정의하면 다른 쪽에서 같은 얕은 복사 버그가 다시 생기기 때문입니다. 대입 연산자는 책 뒤쪽의 연산자 오버로딩 장에서 이어집니다.

#### 직접 해 볼 만한 것

복사 연산을 `= delete`한 헤더 파일 수를 세어 볼 수 있습니다(이 글을 쓰는 시점에 서드파티 포함 2만 개 이상).

```bash
git grep -c "(const .*&) = delete;" -- '*.h' | wc -l
```

아무 클래스나 골라 "왜 복사가 막혀 있을까?"를 생각해 보면 책 예제보다 다양한 답을 찾을 수 있습니다.
