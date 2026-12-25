# 연산자 오버로딩: `a + b`는 사실 함수 호출이다

## 왜 필요할까

2차원 좌표를 다루는 `Point` 클래스가 있다고 해 보자. 두 좌표를 더하는 기능을 함수로 만들면 이렇게 쓰게 된다.

```cpp
Point result = p1.Add(p2).Add(p3).Multiply(2);
```

동작은 하지만 읽기가 불편하다. `int`였다면 `(p1 + p2 + p3) * 2`라고 썼을 것이다. 좌표도 결국 "더하고 곱할 수 있는 값"인데, 클래스라는 이유만으로 문법이 달라지는 셈이다.

연산자 오버로딩은 이 차이를 없애 준다. 클래스에 `+`, `*` 같은 연산자의 의미를 정해 주면, 직접 만든 타입도 기본 타입처럼 쓸 수 있다.

```cpp
Point result = (p1 + p2 + p3) * 2;
```

사실 우리는 이걸 C++을 처음 배울 때부터 쓰고 있었다. `std::cout << "hello"`의 `<<`는 원래 비트를 미는 시프트 연산자다. 출력에 쓸 수 있는 건 표준 라이브러리가 `<<`를 오버로딩해 뒀기 때문이다.

이 글에서는 연산자 오버로딩이 컴파일러 입장에서 무엇인지, 단항 연산자와 교환법칙 문제는 어떻게 다루는지, 그리고 `cout`과 `endl`이 실제로 어떻게 동작하는지 따라가 본다. 마지막에는 Chromium에서 연산자 오버로딩을 어떻게 쓰는지 짧게 소개한다.

## 연산자는 함수 호출이다

연산자 오버로딩의 정체는 단순하다. `operator+`라는 이름의 함수를 만드는 것이다.

```cpp
class Point {
 public:
  Point(int x, int y) : x_(x), y_(y) {}

  int x() const { return x_; }
  int y() const { return y_; }

  Point operator+(const Point& other) const {
    return Point(x_ + other.x_, y_ + other.y_);
  }

 private:
  int x_;
  int y_;
};

Point p1(1, 2), p2(3, 4);
Point p3 = p1 + p2;   // (4, 6)
```

컴파일러는 `p1 + p2`를 보면 이걸 함수 호출로 바꾼다.

```
p1 + p2   ⇒   p1.operator+(p2)
```

실제로 `p1.operator+(p2)`라고 직접 써도 똑같이 동작한다. `+`는 그 함수를 부르는 짧은 표기일 뿐이다. 앞에서 멤버함수가 숨겨진 `this`를 받는다고 했던 걸 떠올리면, `operator+`도 `this`로 `p1`을, 인자로 `p2`를 받는 평범한 멤버함수다.

### 멤버가 아닌 함수로도 만들 수 있다

연산자 함수는 클래스 밖에 일반 함수로 만들어도 된다.

```cpp
Point operator+(const Point& lhs, const Point& rhs) {
  return Point(lhs.x() + rhs.x(), lhs.y() + rhs.y());
}
```

이때 `p1 + p2`는 이렇게 바뀐다.

```
p1 + p2   ⇒   operator+(p1, p2)
```

멤버로 만들면 왼쪽 피연산자가 `this`가 되고, 멤버가 아니면 두 피연산자가 모두 인자로 들어간다. 컴파일러는 두 형태를 모두 찾아보고 맞는 걸 고른다. 둘 다 있으면 어느 쪽인지 정할 수 없어서 모호하다는 에러가 난다.

### 정해진 규칙

연산자 오버로딩은 연산자의 의미만 바꿀 수 있다. 문법 자체는 못 바꾼다.

- 새 연산자를 만들 수 없다. `**` 같은 건 안 된다.
- 우선순위와 피연산자 개수는 그대로다. `+`를 오버로딩해도 `*`보다 먼저 계산되지 않는다.
- 피연산자 중 하나는 직접 만든 타입이어야 한다. `int + int`의 의미는 바꿀 수 없다.
- `.`, `.*`, `::`, `?:`, `sizeof`처럼 오버로딩할 수 없는 연산자도 있다.

## 단항 연산자

피연산자가 하나인 연산자도 같은 방식이다. `-p`는 `p.operator-()`가 된다.

```cpp
Point operator-() const {
  return Point(-x_, -y_);
}
```

인자가 없는 멤버함수다. 피연산자는 `this` 하나뿐이니까.

### 전위 ++와 후위 ++

`++`는 조금 까다롭다. `++p`와 `p++` 둘 다 피연산자가 하나라서, 함수 모양으로는 구분할 수가 없다. 그래서 C++은 후위 버전에 쓰지 않는 `int` 인자를 하나 붙이기로 정했다.

```cpp
// 전위: ++p  ⇒  p.operator++()
Point& operator++() {
  ++x_;
  ++y_;
  return *this;
}

// 후위: p++  ⇒  p.operator++(0)
Point operator++(int) {
  Point old = *this;   // 바뀌기 전 값을 복사해 둔다
  ++*this;             // 전위 ++로 값을 바꾼다
  return old;          // 복사해 둔 옛날 값을 돌려준다
}
```

`int` 인자는 이름도 없고 쓰지도 않는다. 두 함수를 구분하는 표시일 뿐이다.

둘의 차이는 반환값에 있다. 메모리에서 일어나는 일을 따라가 보면 이렇다.

```
p = (1, 1)일 때

++p
  ① p를 (2, 2)로 바꾼다
  ② p 자신을 참조로 돌려준다         → 결과: p, 값은 (2, 2)

p++
  ① old라는 임시 객체에 (1, 1)을 복사한다
  ② p를 (2, 2)로 바꾼다
  ③ old를 값으로 돌려준다             → 결과: 임시 객체, 값은 (1, 1)
```

전위 `++`는 자기 자신을 참조로 돌려주니 복사가 없다. 그래서 `++(++p)`처럼 이어서 쓸 수도 있다. 후위 `++`는 옛날 값을 돌려줘야 하니 임시 객체를 하나 만들어야 한다. 반복문에서 `it++`보다 `++it`을 쓰라는 얘기가 나오는 이유가 이것이다. `int`라면 컴파일러가 최적화해서 차이가 없지만, 복사 비용이 있는 클래스라면 후위 쪽이 일을 더 한다.

## 교환법칙 문제

좌표에 정수를 곱하는 연산자를 멤버로 만들어 보자.

```cpp
Point operator*(int times) const {
  return Point(x_ * times, y_ * times);
}

Point a = p * 3;   // OK: p.operator*(3)
Point b = 3 * p;   // 에러!
```

`p * 3`은 잘 되는데 `3 * p`는 컴파일이 안 된다. 함수 호출로 바꿔 보면 이유가 보인다.

```
p * 3   ⇒   p.operator*(3)    ← Point의 멤버함수, 있음
3 * p   ⇒   3.operator*(p)    ← int의 멤버함수? 그런 건 없다
```

멤버 연산자는 왼쪽 피연산자가 그 클래스여야 한다. `3`은 `int`이고, `int`에 멤버함수를 추가할 방법은 없다.

해결책은 멤버가 아닌 함수를 하나 더 만드는 것이다. 멤버가 아니면 왼쪽 피연산자 자리에 아무 타입이나 올 수 있다.

```cpp
Point operator*(int times, const Point& p) {
  return p * times;   // 이미 있는 멤버 버전을 그대로 쓴다
}

Point b = 3 * p;   // operator*(3, p)
```

새 함수는 순서만 바꿔서 기존 함수를 부른다. 곱셈 로직이 한 곳에만 있으니 나중에 고칠 때도 한 곳만 고치면 된다.

## cout, cin, endl의 정체

이제 `std::cout << "x = " << x << std::endl;`이 어떻게 동작하는지 볼 수 있다.

### cout은 객체다

`std::cout`은 `std::ostream` 클래스의 객체다. 프로그램이 시작될 때 표준 라이브러리가 하나 만들어 두는 전역 객체일 뿐이다. 그리고 `<<`는 `ostream`에 오버로딩된 연산자다.

```
std::cout << x   ⇒   std::cout.operator<<(x)
```

`int`, `double` 같은 기본 타입용 `operator<<`는 `ostream`의 멤버로 정의되어 있다. 문자열용은 멤버가 아닌 함수로 되어 있는데, 앞에서 봤듯이 어느 쪽이든 `<<`로 똑같이 쓸 수 있다.

### 이어 쓸 수 있는 이유

`<<`는 왼쪽부터 계산된다. 그래서 긴 출력문은 이렇게 묶인다.

```
std::cout << "x = " << x << std::endl
  ⇒ ((std::cout << "x = ") << x) << std::endl
```

`operator<<`는 출력을 마친 뒤 자기 자신, 즉 `cout`을 참조로 돌려준다. 그래서 `(std::cout << "x = ")`의 결과가 다시 `cout`이 되고, 그 `cout`에 `<< x`를 하고, 또 그 결과에 `<< std::endl`을 하는 식으로 이어진다. 전위 `++`가 `*this`를 참조로 돌려줘서 `++(++p)`가 되는 것과 같은 원리다.

### endl은 함수다

`std::endl`은 객체도 특수한 값도 아니고 함수다. 단순하게 쓰면 이런 모양이다.

```cpp
std::ostream& endl(std::ostream& os) {
  os.put('\n');   // 줄을 바꾸고
  os.flush();     // 버퍼를 비운다
  return os;
}
```

실제로는 템플릿이지만 하는 일은 이게 전부다. 그럼 `std::cout << std::endl`은 어떻게 동작할까. `ostream`에는 함수 포인터를 받는 `operator<<`가 하나 더 있다.

```cpp
std::ostream& operator<<(std::ostream& (*func)(std::ostream&)) {
  return func(*this);   // 받은 함수에 자기 자신을 넘겨서 호출한다
}
```

`cout << endl`은 `cout.operator<<(endl)`이 되고, 이 함수가 `endl(cout)`을 대신 불러 준다. `endl`을 값처럼 넘기면 `cout`이 그 함수를 실행해 주는 구조다.

직접 흉내 내 보면 더 분명해진다.

```cpp
class MyOstream {
 public:
  MyOstream& operator<<(int value) {
    printf("%d", value);
    return *this;
  }
  MyOstream& operator<<(const char* str) {
    printf("%s", str);
    return *this;
  }
  MyOstream& operator<<(MyOstream& (*func)(MyOstream&)) {
    return func(*this);
  }
};

MyOstream& myendl(MyOstream& os) {
  printf("\n");
  fflush(stdout);
  return os;
}

MyOstream mycout;
mycout << "x = " << 3 << myendl;   // x = 3
```

`cin >> x`도 같다. `std::cin`은 `std::istream` 객체이고, `>>`는 `istream`에 오버로딩된 연산자다. 값을 채워 넣어야 하니 오른쪽 피연산자를 참조로 받는다는 점만 다르다.

### 내 클래스를 cout으로 출력하기

`std::cout << p`처럼 `Point`를 출력하고 싶다면 `operator<<`를 만들면 된다. 그런데 왼쪽 피연산자가 `ostream`이다. 교환법칙 문제와 같은 상황이다. `ostream`은 표준 라이브러리 클래스라 멤버를 추가할 수 없으니, 멤버가 아닌 함수로 만들어야 한다.

```cpp
std::ostream& operator<<(std::ostream& os, const Point& p) {
  os << '(' << p.x() << ", " << p.y() << ')';
  return os;   // 이어 쓸 수 있도록 os를 돌려준다
}

std::cout << "p = " << p << std::endl;   // p = (1, 2)
```

입력도 같은 모양이다.

```cpp
std::istream& operator>>(std::istream& is, Point& p) {
  int x, y;
  is >> x >> y;
  p = Point(x, y);
  return is;
}
```

## Chromium에서는

마지막으로 이런 내용이 실제 큰 프로젝트에서 어떻게 쓰이는지 Chromium을 예로 짧게 살펴보자. Chromium은 Google C++ 스타일 가이드를 따르는데, 이 가이드는 의미가 분명하고 기본 타입과 비슷하게 동작할 때만 연산자를 오버로딩하라고 한다. 그래서 주로 값처럼 다루는 타입에서 볼 수 있다.

**시간 간격은 숫자처럼 계산한다.** `base::TimeDelta`는 시간 간격을 나타내는 클래스다. `+`, `-`, `*`, `/`가 오버로딩되어 있어서 `delay * 2`나 `end - start`처럼 쓸 수 있다. 앞에서 본 교환법칙 문제도 그대로 풀려 있다. `base/time/time.h`에는 멤버 `operator*` 말고도 이런 함수가 따로 있다.

```cpp
template <typename T>
constexpr TimeDelta operator*(T a, TimeDelta td) {
  return td * a;
}
```

`2 * delay`를 위해 순서만 바꿔 멤버 버전을 부르는, 앞의 `Point` 예제와 똑같은 모양이다.

**타입으로 의미를 구분한다.** `gfx::Point`(위치)와 `gfx::Vector2d`(이동량)는 비슷해 보이지만 연산 결과가 다르다. `Point + Vector2d`는 `Point`이고, `Point - Point`는 `Vector2d`다. "위치에 이동량을 더하면 새 위치, 두 위치의 차이는 이동량"이라는 의미를 연산자의 반환 타입으로 표현한 것이다. 반면 `Point + Point`는 정의되어 있지 않다. 위치끼리 더하는 건 의미가 없으니까.

**로그 출력은 `operator<<`로 한다.** Chromium의 로그는 `LOG(INFO) << "delay: " << delay;`처럼 쓴다. `LOG(INFO)`가 스트림을 만들어 주고, 각 타입이 `std::ostream`용 `operator<<`를 제공한다. `TimeDelta`에도 앞에서 만든 `Point`용과 같은 모양의 함수가 있고, 주석에 "For logging use only"라고 적혀 있다.

**전위와 후위 `++`를 함께 구현한다.** `base/containers/checked_iterators.h`의 `CheckedContiguousIterator`는 범위를 검사하는 반복자다. 전위 `++`는 끝을 넘지 않는지 `CHECK`로 확인한 뒤 위치를 옮기고 `*this`를 참조로 돌려준다. 후위 `++`는 앞에서 본 것처럼 옛날 값을 복사해 두고, 전위 `++`를 부른 뒤, 복사본을 돌려준다.

## 마치며

연산자 오버로딩은 문법이 낯설어 보이지만, 안을 보면 `operator+`라는 이름의 함수를 만드는 것뿐이다. `a + b`는 `a.operator+(b)`나 `operator+(a, b)`로 바뀌고, 나머지는 모두 여기서 나온다. 교환법칙 문제는 멤버 연산자의 왼쪽 피연산자가 `this`여야 해서 생긴다. 후위 `++`의 비용은 옛날 값을 돌려주려고 만드는 임시 객체에서 온다. `cout << a << b`가 이어지는 건 `operator<<`가 스트림을 참조로 돌려주기 때문이다. 연산자를 보면 머릿속에서 함수 호출로 바꿔 읽는 습관을 들이면, 처음 보는 연산자 코드도 금방 읽힌다.
