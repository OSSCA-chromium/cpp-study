# 템플릿은 언제 진짜 코드가 될까

## 왜 필요할까

정수를 담는 스택을 만들었다고 해 보자.

```cpp
class IntStack {
 public:
  void Push(int value);
  int Pop();

 private:
  int data_[100];
  int size_ = 0;
};
```

잘 쓰고 있는데 이번에는 문자열을 담을 스택이 필요해졌다. 넣고 빼는 방법은 똑같고, 다른 건 데이터 타입을 적은 자리뿐이다. 가장 쉬운 방법은 복사해서 `StringStack`을 만드는 것이다. 하지만 `Pop()`에 빈 스택 검사를 빠뜨린 걸 나중에 발견하면, 복사한 클래스를 전부 찾아 고쳐야 한다.

그럼 아무 타입이나 받게 하면 어떨까? `void*`를 쓰면 클래스 하나로 끝난다.

```cpp
VoidStack stack;
int n = 10;
stack.Push(&n);

auto* s = static_cast<std::string*>(stack.Pop());   // 컴파일된다
std::cout << *s;                                    // 정의되지 않은 동작
```

중복은 사라졌지만 타입 정보도 함께 사라졌다. `int`를 넣고 `std::string`으로 꺼내도 컴파일러는 알지 못한다.

복사하면 타입은 안전하지만 코드가 중복되고, `void*`를 쓰면 중복은 없지만 타입이 안전하지 않다. 템플릿은 둘 다 해결한다.

```cpp
template <typename T>
class Stack {
 public:
  void Push(const T& value) { data_[size_++] = value; }
  T Pop() {
    assert(size_ > 0);   // 빈 스택 검사도 여기 한 번만 넣으면 된다
    return data_[--size_];
  }

 private:
  T data_[100];
  int size_ = 0;
};

Stack<int> numbers;
numbers.Push(10);
std::string s = numbers.Pop();   // 컴파일 오류: int를 std::string으로 바꿀 수 없다
```

사람은 코드를 한 번만 쓰고, 타입별로 복사하는 일은 컴파일러가 맡는다. 고칠 곳은 한 군데이고, 타입 검사도 그대로 받는다. `std::vector<int>`와 `std::vector<std::string>`을 같은 방식으로 쓸 수 있는 것도 이 덕분이다.

그런데 컴파일러가 대신 복사한다면, 그 코드는 언제 어디에 만들어질까? 이 글에서는 템플릿이 진짜 코드로 바뀌는 순간을 따라가 본다. 템플릿 정의를 왜 헤더에 두는지, 템플릿 인자가 다르면 무엇이 달라지는지, 특정 타입만 다르게 만들려면 어떻게 하는지가 모두 여기서 나온다. 마지막에는 Chromium에서 템플릿을 어떻게 쓰는지 짧게 소개한다.

## 템플릿은 함수가 아니라 틀이다

더 단순한 함수 템플릿으로 시작하자.

```cpp
template <typename T>
T Max(T a, T b) {
  return a > b ? a : b;
}

int main() {
  std::cout << Max(3, 7) << '\n';       // 7
  std::cout << Max(2.5, 1.5) << '\n';   // 2.5
}
```

`Max<int>(3, 7)`이라고 타입을 직접 적어도 되지만, 여기서는 컴파일러가 인자를 보고 `T`를 알아낸다. 그러고 나서 `T` 자리에 `int`와 `double`을 채운 함수를 각각 만든다. 최적화를 끄고 컴파일한 뒤 목적 파일을 `nm -C`로 열어 보면 확인할 수 있다. 아래는 macOS의 Apple clang에서 얻은 결과다. Linux에서는 주소 옆의 `T`가 보통 `W`로 나온다. 심볼의 종류를 나타내는 글자일 뿐, 함수가 두 개 생긴다는 점은 같다.

```
$ c++ -std=c++20 -O0 -c max.cc
$ nm -C max.o | grep Max
00000000000000dc T double Max<double>(double, double)
0000000000000098 T int Max<int>(int, int)
```

소스에는 `Max`를 한 번만 썼는데 함수는 두 개가 생겼다. 반대로 쓰지 않은 `Max<char>`는 없다. 이렇게 템플릿에 타입을 채워 실제 코드를 만드는 일을 **인스턴스화**(instantiation)라고 한다. `Max`가 함수 템플릿이라면, 여기서 나온 `Max<int>`는 템플릿 함수다. 이름은 비슷하지만 앞은 틀이고 뒤는 진짜 함수다.

### 쓰는 만큼만 만들어진다

클래스 템플릿은 한 단계 더 게으르다. 객체를 만들어도 멤버함수의 본문은 실제로 쓸 때 만들어진다.

```cpp
template <typename T>
class Box {
 public:
  explicit Box(T value) : value_(value) {}
  T Get() const { return value_; }
  bool IsBigger(const Box& other) const { return value_ > other.value_; }

 private:
  T value_;
};

struct Point { int x; int y; };

Box<Point> box(Point{1, 2});
box.Get();            // OK
box.IsBigger(box);    // 컴파일 오류: Point에는 operator>가 없다
```

`Point`에는 `>`가 없으니 `IsBigger()`는 말이 안 되는 코드다. 그래도 마지막 줄만 지우면 문제없이 컴파일된다. 부르지 않은 `IsBigger()`의 본문은 만들어지지 않기 때문이다. 템플릿을 쓸 때 오류가 정의한 곳이 아니라 사용한 곳에서 뒤늦게 터지는 경우가 많은 것도 같은 이유다.

## 그래서 정의를 헤더에 둔다

보통 클래스는 선언을 `.h`에, 멤버함수 정의를 `.cc`에 둔다. `Stack`도 똑같이 나눠 보자.

```cpp
// stack.h
template <typename T>
class Stack {
 public:
  void Push(const T& value);
  T Pop();

 private:
  T data_[100];
  int size_ = 0;
};
```

```cpp
// stack.cc
#include "stack.h"

#include <cassert>

template <typename T>
void Stack<T>::Push(const T& value) { data_[size_++] = value; }

template <typename T>
T Stack<T>::Pop() {
  assert(size_ > 0);
  return data_[--size_];
}
```

```cpp
// main.cc
#include "stack.h"

int main() {
  Stack<int> stack;
  stack.Push(10);
  return stack.Pop();
}
```

두 파일 모두 컴파일은 된다. 그런데 링크에서 실패한다.

```
Undefined symbols for architecture arm64:
  "Stack<int>::Pop()", referenced from:
      _main in main.o
  "Stack<int>::Push(int const&)", referenced from:
      _main in main.o
```

컴파일러는 `.cc` 파일을 하나씩 따로 컴파일한다. 각 파일의 입장에서 보면 이유가 드러난다.

```
stack.cc   틀은 있다.  그런데 어떤 T로 만들지 모른다.       → 아무것도 안 만든다
main.cc    T는 int다.  그런데 Push()의 틀이 안 보인다.      → "어딘가 있겠지" 하고 링커에 맡긴다
링커       Stack<int>::Push()를 찾는다.                    → 아무도 안 만들었다
```

실제로 `stack.o`를 `nm`으로 열어 보면 `Stack`과 관련된 심볼이 하나도 없다. 틀과 타입을 둘 다 아는 파일이 없었던 것이다.

해결책은 `main.cc`에서 틀이 보이게 하는 것이다. 그래서 템플릿은 멤버함수 정의까지 헤더에 둔다.

여기서 질문이 하나 생긴다. 일반 함수의 정의를 헤더에 두고 여러 `.cc`에서 포함하면 중복 정의로 링크 오류가 난다. 템플릿은 왜 괜찮을까? C++ 규칙이 템플릿에는 예외를 두기 때문이다. 정의가 모두 같다면 여러 파일에서 `Stack<int>::Push()`를 만들어도 되고, 프로그램에서는 하나로 취급한다. `inline` 함수와 비슷한 대우를 받는 셈이다.

> 쓸 타입이 정해져 있다면 `stack.cc` 끝에 `template class Stack<int>;`라고 적는 방법도 있다. "이 파일에서 `int`용을 만들어라"라고 직접 지시하는 것으로, 명시적 인스턴스화라고 한다. 대신 적어 두지 않은 타입을 쓰면 다시 링크 오류가 난다.

## `Stack<int>`와 `Stack<double>`은 남남이다

틀은 같아도 찍혀 나온 클래스는 서로 다르다. 부모가 같은 것도 아니고, 이름이 비슷할 뿐 아무 관계가 없다.

```cpp
Stack<int> a;
Stack<double> b;
b = a;   // 컴파일 오류: 서로 다른 타입이다
```

`int`를 `double`에 대입할 수 있다고 해서 `Stack<int>`를 `Stack<double>`에 대입할 수 있는 건 아니다. 이 사실을 알면 다음 두 가지도 쉽게 이해된다.

### 값도 템플릿 인자가 될 수 있다

템플릿 인자로는 타입뿐 아니라 값도 넘길 수 있다.

```cpp
template <typename T, int N>
class Array {
  T data_[N];
};

Array<int, 3> x;
Array<int, 5> y;
x = y;   // 컴파일 오류: 서로 다른 타입이다
```

`Array<int, 3>`과 `Array<int, 5>`도 서로 다른 클래스다. `sizeof`를 찍어 보면 `int`가 4바이트인 환경에서 각각 12와 20이 나온다. 길이를 생성자로 받았다면 길이가 맞는지 실행 중에 검사해야 했을 것이다. 여기서는 길이가 타입의 일부라서 컴파일러가 대신 막아 준다. 대신 `N`은 컴파일할 때 정해져야 하므로, 사용자에게 입력받은 값은 쓸 수 없다.

함수의 매개변수처럼 템플릿 인자에도 디폴트 값을 줄 수 있다. `template <typename T = int, int N = 7>`이라고 선언하면 `Array<>`는 `Array<int, 7>`과 같은 타입이 된다. C++14까지는 인자를 모두 생략해도 `<>`를 적어야 한다. C++17부터는 `Array x;`처럼 생략할 수 있는 경우도 있다.

### static 변수도 따로 가진다

static 멤버변수는 클래스마다 하나다. 그럼 클래스 템플릿에서는 몇 개일까?

```cpp
template <typename T>
class Counter {
 public:
  Counter() { ++count; }
  static int count;
};

template <typename T>
int Counter<T>::count = 0;

Counter<int> a, b;
Counter<double> c;

std::cout << Counter<int>::count << '\n';      // 2
std::cout << Counter<double>::count << '\n';   // 1
```

`Counter<int>`와 `Counter<double>`은 다른 클래스니까 `count`도 따로 가진다. 함수 템플릿 안에 선언한 static 지역변수도 마찬가지로 `Func<int>()`와 `Func<double>()`에 하나씩 생긴다. "템플릿의 static"이라는 규칙을 새로 외울 필요는 없다. 찍혀 나온 클래스와 함수에 원래 규칙을 그대로 적용하면 된다.

## 특정 타입만 다르게 찍고 싶다면

같은 틀이 모든 타입에 맞는 건 아니다. 앞의 `Max`에 C 문자열을 넘겨 보자.

```cpp
const char* a = "apple";
const char* b = "banana";
Max(a, b);   // 무엇을 비교할까?
```

`T`가 `const char*`가 되니 `a > b`는 글자가 아니라 주소를 비교한다. 컴파일은 되지만 사전순으로 뒤에 있는 문자열을 얻는다는 보장이 없다. 이럴 때 "이 타입만큼은 틀 대신 이걸 써라"라고 알려 주는 것이 **특수화**(specialization)다.

```cpp
template <>
const char* Max(const char* a, const char* b) {
  return std::strcmp(a, b) > 0 ? a : b;
}

Max(a, b);   // "banana"
```

### 특수화한 함수는 더 이상 틀이 아니다

그런데 이 코드를 헤더에 넣고 두 `.cc`에서 포함하면 링크 오류가 난다.

```
duplicate symbol 'char const* Max<char const*>(char const*, char const*)'
```

템플릿은 헤더에 둬도 된다고 했는데 왜 이럴까? `template <>`를 다시 보면 꺾쇠 안이 비어 있다. 채울 `T`가 남아 있지 않다. 겉모습은 템플릿이지만 이미 완성된 함수이고, 그래서 일반 함수와 똑같이 중복 정의 규칙을 적용받는다. 해결 방법도 일반 함수와 같다. 하나는 `inline`을 붙이는 것이다.

```cpp
template <>
inline const char* Max(const char* a, const char* b) {
  return std::strcmp(a, b) > 0 ? a : b;
}
```

다른 하나는 정의를 `.cc`로 옮기는 것이다. 이때 헤더에는 선언을 반드시 남겨야 한다.

```cpp
// max.h
template <>
const char* Max(const char* a, const char* b);   // 정의는 max.cc에 있다
```

일반 함수라면 선언을 빠뜨렸을 때 컴파일 오류가 난다. 하지만 여기서는 원래 틀이 보이기 때문에, 다른 파일이 특수화가 있는 줄 모르고 주소를 비교하는 `Max<const char*>`를 만들어 버릴 수 있다. C++ 규칙 위반이지만 컴파일러가 알려 줄 의무는 없다. 실제로 `"banana"`가 더 앞 주소에 오도록 배열에 두고 선언 없이 빌드해 보니, 오류도 경고도 없이 `-O0`에서는 `banana`, `-O2`에서는 `apple`이 나왔다. 결과는 주소 배치와 컴파일러에 따라 달라질 수 있다.

### 일부만 정하는 부분 특수화

클래스 템플릿은 조건의 일부만 정할 수도 있다. 예를 들어 "포인터면 주소 대신 가리키는 값을 출력해라"는 이렇게 쓴다.

```cpp
template <typename T>
class Printer {
 public:
  static void Print(const T& value) { std::cout << value << '\n'; }
};

template <typename T>
class Printer<T*> {   // 모든 포인터 타입에 적용된다
 public:
  static void Print(T* value) {
    if (value) std::cout << *value << '\n';
    else       std::cout << "null\n";
  }
};

int n = 10;
Printer<int>::Print(n);     // 10
Printer<int*>::Print(&n);   // 10
```

다만 "모든 포인터"에는 `const char*`도 들어간다. 그래서 `Printer<const char*>::Print("apple")`은 첫 글자인 `a`만 출력한다. 문자열 전체를 출력하려면 `const char*`용 전체 특수화를 따로 만들어야 한다.

부분 특수화에는 `T`가 아직 남아 있으니 여전히 틀이다. 부분 특수화는 클래스 템플릿에서는 되지만 함수 템플릿에서는 안 된다. 함수는 보통 오버로딩으로 같은 일을 한다.

## Chromium에서는

마지막으로 이런 내용이 실제 큰 프로젝트에서 어떻게 쓰이는지 Chromium을 예로 짧게 살펴보자.

**길이를 타입에 담는다.** `base/containers/span.h`의 `base::span`은 연속된 메모리의 일부를 가리키는 클래스다. 길이를 템플릿 인자 `Extent`로 받으므로, 앞의 `Array<int, 3>`처럼 길이가 타입의 일부가 된다. 앞쪽 원소만 잘라내는 `first()`를 보면 차이가 드러난다. 고정 길이 span에는 두 가지 버전이 있다.

```cpp
template <size_t Count>
constexpr auto first() const
  requires(Count <= extent)
{ ... }

constexpr auto first(StrictNumeric<size_type> count) const {
  CHECK(size_type{count} <= extent);
  ...
}
```

`first<4>()`처럼 길이를 템플릿 인자로 넘기면 범위를 벗어났을 때 컴파일이 안 된다. 함수 인자로 넘기면 실행 중에 `CHECK`로 검사한다. 같은 실수를 언제 잡느냐가 달라진다.

**길이를 모를 때는 부분 특수화를 쓴다.** 길이를 실행 중에야 아는 경우에는 `Extent`가 `dynamic_extent`가 된다. 이 경우는 따로 부분 특수화되어 있다.

```cpp
template <typename ElementType, typename InternalPtrType>
class GSL_POINTER span<ElementType, dynamic_extent, InternalPtrType> {
  ...
  InternalPtrType data_ = nullptr;
  size_t size_ = 0;
};
```

고정 길이 span에는 `data_`만 있고 `size_`가 없다. 길이가 이미 타입에 적혀 있으니 객체마다 저장할 필요가 없기 때문이다.

**특수화로 이름 차이를 메운다.** `base::ScopedObservation`은 옵저버 등록을 관리하다가 소멸할 때 자동으로 해제해 주는 클래스다. 기본적으로 대상에 `AddObserver()`와 `RemoveObserver()`가 있다고 가정한다. 이름이 `AddFoo()`, `RemoveFoo()`인 클래스라면 `ScopedObservationTraits`를 특수화해서 알려 준다. 다음은 `base/scoped_observation_traits.h`의 주석에 실린 예다.

```cpp
template<>
struct ScopedObservationTraits<CustomSource, FooObserver> {
  static void AddObserver(CustomSource* source, FooObserver* observer) {
    source->AddFoo(observer);
  }
  static void RemoveObserver(CustomSource* source, FooObserver* observer) {
    source->RemoveFoo(observer);
  }
};
```

`ScopedObservation`도 `CustomSource`도 고치지 않고 둘을 이어 붙였다. 특수화하지 않은 채로 쓰면 어떻게 될까? 기본 템플릿 안의 `static_assert`가 "Please provide a custom specialization"이라는 메시지로 알려 준다. 템플릿 오류는 읽기 어렵기로 유명한데, 무엇을 해야 하는지 미리 적어 둔 것이다.

참고로 이 특수화에는 앞에서 본 함수 특수화와 달리 `inline`이 없는데도 괜찮다. 클래스의 전체 특수화는 일반 클래스처럼 헤더에 둘 수 있고, 클래스 안에서 정의한 멤버함수는 자동으로 `inline`이 되기 때문이다.

## 마치며

템플릿은 코드가 아니라 코드를 찍어내는 틀이다. 틀만으로는 아무것도 만들어지지 않으니, 쓰는 쪽에서 볼 수 있게 정의를 헤더에 둔다. 찍혀 나온 결과는 서로 다른 타입이니 대입도 안 되고 static 변수도 따로 가진다. 함수의 전체 특수화는 빈칸이 남지 않은 완성품이라 일반 함수의 규칙을 따른다.

물론 공짜는 아니다. 코드를 한 번만 쓰는 건 사람이지 컴파일러가 아니다. 타입마다 코드를 만드니 컴파일 시간과 실행 파일 크기가 늘어날 수 있다. 템플릿에서 이상한 오류를 만나면 `T` 자리에 실제 타입을 채운 코드를 떠올려 보자. 그리고 그 코드가 어느 파일에서 만들어지는지 물어보면, 대부분의 실마리는 거기서 나온다.
