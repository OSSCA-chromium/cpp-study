# chapter 10

## 1. `pos1 + pos2`는 어떤 함수를 호출할까?

정수끼리 더할 때는 `+`를 쓴다. 2차원 좌표를 나타내는 `Point`도 `+`로 더할 수 있다면, 두 좌표를 합친다는 뜻이 코드에 바로 드러난다. 이렇게 클래스에 연산자의 동작을 정의하는 것을 **연산자 오버로딩**이라고 한다.

`pos1 + pos2`에 맞는 연산자 함수가 멤버 함수라면 `pos1.operator+(pos2)`가 호출된다. 클래스 밖에 정의한 함수가 선택되면 `operator+(pos1, pos2)`가 호출된다. 아래 예제에서는 왼쪽의 `pos1`이 멤버 함수를 호출하고, 오른쪽의 `pos2`가 인자로 들어간다.

```cpp
class Point {
private:
    int xpos, ypos;
public:
    Point(int x = 0, int y = 0) : xpos(x), ypos(y) {}

    // pos1 + pos2 에서 '+' 기호가 호출하는 함수
    Point operator+(const Point& ref) const {
        return Point(xpos + ref.xpos, ypos + ref.ypos);
    }
};

int main() {
    Point pos1(3, 4);
    Point pos2(10, 20);
    Point pos3 = pos1 + pos2; // pos1.operator+(pos2)와 같은 의미
}

```

이 예제에서 `pos3`의 좌표는 `(13, 24)`다. `+`는 두 좌표를 더해 새 객체를 반환하므로 원래의 두 좌표는 바뀌지 않는다. `+`를 보고 덧셈을 기대하는 사람이 코드를 그대로 읽을 수 있다.

> [!NOTE]
> **연산자 오버로딩으로 바꿀 수 있는 범위**
>
> 클래스에 맞는 동작을 정할 수 있지만, 연산자의 우선순위와 결합성, 피연산자의 개수는 그대로다. 예를 들어 `a + b * c`에서는 여전히 곱셈이 덧셈보다 먼저 묶인다. 기본 타입끼리 하는 연산의 동작도 그대로다.

---

## 2. `++pos`와 `pos++`는 무엇을 돌려줄까?

`+`처럼 피연산자, 즉 연산에 참여하는 값이 둘인 연산자를 **이항 연산자**라고 한다. `++`와 `--`처럼 하나만 다루는 연산자는 **단항 연산자**다.

`Point pos(3, 4);`에서 시작한다고 하자. 아래 예제에서 전위 증가 `++pos`는 좌표를 `(4, 5)`로 바꾸고, 변경된 `pos`를 참조로 돌려준다. 같은 초기 상태에서 후위 증가 `pos++`를 쓰면 `pos`는 역시 `(4, 5)`가 되지만, 식의 결과는 변경 전 좌표인 `(3, 4)`의 복사본이다.

```cpp
class Point {
private:
    int xpos, ypos;
public:
    Point(int x = 0, int y = 0) : xpos(x), ypos(y) {}

    // 전위 증가: ++pos
    Point& operator++() {
        xpos += 1;
        ypos += 1;
        return *this; // *this는 "이 객체 자기 자신"을 뜻한다
    }

    // 후위 증가: pos++ (매개변수 int는 전위와 구분하기 위한 표식)
    const Point operator++(int) {
        const Point retobj(xpos, ypos); // 바뀌기 전 상태 저장
        xpos += 1;
        ypos += 1;
        return retobj; // 이전 상태 반환
    }
};

```

> [!NOTE]
> **`*this`와 후위 증가의 `int`**
>
> `this`는 현재 멤버 함수를 호출한 객체의 주소를 담은 포인터다. `*this`는 그 객체 자체를 뜻한다. 전위 증가가 `Point&`를 반환하므로 `++pos`의 결과는 원래의 `pos`를 참조한다. 후위 증가의 `operator++(int)`에 있는 `int`는 좌표를 얼마나 늘릴지 지정하는 값이 아니라, 전위와 후위 선언을 구분하기 위한 자리다.

---

## 3. 왜 `pos * 3`은 되는데 `3 * pos`는 안 될까?

`Point`의 두 좌표를 숫자만큼 늘리는 곱셈을 만든다고 하자. 멤버 함수 `Point::operator*(int)`만 정의하면 두 식의 결과는 다음과 같다.

```cpp
Point pos(1, 2);
Point a = pos * 3; // 왼쪽이 Point, 오른쪽이 int
Point b = 3 * pos; // 왼쪽이 int, 오른쪽이 Point -> 멤버 연산자만 있으면 컴파일 오류

```

`pos * 3`에서는 왼쪽의 `pos`가 `Point` 객체이므로 `pos.operator*(3)`을 호출할 수 있다. `3 * pos`의 왼쪽은 `int`다. 이 순서도 지원하려면 두 피연산자를 인자로 받는 클래스 밖의 연산자 함수를 정의한다.

```cpp
class Point {
private:
    int xpos, ypos;
public:
    Point(int x = 0, int y = 0) : xpos(x), ypos(y) {}

    // Point * int 를 처리하는 멤버함수
    Point operator*(int times) const {
        return Point(xpos * times, ypos * times);
    }

    // 전역 함수가 private 멤버(xpos, ypos)에 접근할 수 있도록 허용
    friend Point operator*(int times, const Point& ref);
};

// int * Point 를 처리하는 전역 함수
Point operator*(int times, const Point& ref) {
    return ref * times; // 이미 만들어 둔 Point * int 연산을 재사용한다.
}

```

이제 두 식은 모두 같은 좌표를 반환한다. 클래스 밖의 함수가 `ref * times`로 기존 멤버 함수에 일을 맡기므로, 실제 곱셈 규칙은 한 곳에만 있다.

> [!NOTE]
> **이 예제에서 `friend`가 필요할까?**
>
> `friend`로 선언한 함수는 클래스의 `private` 멤버에도 접근할 수 있다. 위 함수는 `xpos`나 `ypos`를 직접 읽지 않고 공개된 `operator*`만 호출한다. 따라서 위 코드에서는 `friend` 선언을 빼도 동작한다.

---

## 4. 연산자와 이름 있는 함수 중 무엇을 쓸까?

`Point`의 좌표를 더하거나 벡터에 숫자를 곱하는 동작은 `+`와 `*`로 표현해도 뜻을 짐작하기 쉽다. 할인 적용처럼 기호만으로 동작이 잘 드러나지 않는 경우에는 `ApplyDiscount()`처럼 이름을 붙이면 호출하는 곳에서 의도를 읽을 수 있다.

좌표를 곱하는 예제처럼 같은 계산을 여러 순서로 허용할 때는 한쪽 연산을 다른 쪽에 위임할 수 있다. 계산 규칙이 달라져도 구현 한 곳만 고치면 된다.
