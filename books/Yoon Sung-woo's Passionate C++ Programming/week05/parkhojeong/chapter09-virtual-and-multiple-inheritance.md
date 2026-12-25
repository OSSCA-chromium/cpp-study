# 가상함수와 다중상속은 메모리에서 어떻게 동작할까

## 왜 필요할까

그림판 프로그램을 만든다고 해 보자. 화면에는 원, 사각형, 선 같은 도형이 섞여 있고, 화면을 다시 그릴 때는 이걸 전부 하나씩 그려야 한다. 가상함수가 없다면 이런 코드를 쓰게 된다.

```cpp
for (Shape* s : shapes) {
  if (s->type == kCircle)      static_cast<Circle*>(s)->Draw();
  else if (s->type == kRect)   static_cast<Rect*>(s)->Draw();
  else if (s->type == kLine)   static_cast<Line*>(s)->Draw();
}
```

도형 종류가 하나 늘 때마다 이런 분기를 찾아다니며 고쳐야 한다. 가상함수를 쓰면 이렇게 끝난다.

```cpp
for (Shape* s : shapes) {
  s->Draw();   // 실제 객체가 원이면 원을, 사각형이면 사각형을 그린다
}
```

부르는 쪽은 `Shape`라는 공통 타입만 알면 되고, 실제로 어떤 `Draw()`가 불릴지는 객체가 정한다. 새 도형을 추가해도 이 루프는 건드릴 필요가 없다. 가상함수가 필요한 이유가 이것이다.

다중상속은 한 객체가 여러 역할을 맡아야 할 때 필요하다. 예를 들어 메인 창은 탭이 추가될 때도 알림을 받아야 하고, 테마가 바뀔 때도 알림을 받아야 한다. 탭 관리 코드는 "탭 알림을 받을 수 있는 객체"만 알고 싶고, 테마 관리 코드는 "테마 알림을 받을 수 있는 객체"만 알고 싶다. 이럴 때 메인 창이 두 인터페이스를 모두 상속하면, 각 코드는 자기가 아는 타입으로 같은 객체를 다룰 수 있다.

둘 다 써 보면 편하다. 그런데 이게 실제로 어떻게 돌아가는지는 생각보다 신경 쓸 일이 별로 없다. 컴파일러가 알아서 해 주니까.

이 글에서는 그 "알아서"의 안쪽을 들여다본다. 객체가 메모리에 어떻게 놓이는지, 가상함수 호출이 어떤 순서로 처리되는지, 생성자와 소멸자가 도는 동안 무슨 일이 일어나는지, 다중상속을 하면 포인터가 어떻게 달라지는지를 그림으로 따라가 본다. 마지막에는 이런 내용이 Chromium 같은 큰 프로젝트에서 어떻게 드러나는지 짧게 소개한다.

## 멤버함수는 객체 안에 없다

객체를 "데이터와 함수가 같이 들어 있는 상자"로 그리는 경우가 많은데, 메모리에서 보면 그렇지 않다.

```cpp
class Data {
  int data_;
 public:
  explicit Data(int num) : data_(num) {}
  void ShowData() { std::cout << data_ << '\n'; }
  void Add(int num) { data_ += num; }
};
```

`Data` 객체를 100개 만들어도 메모리에 생기는 건 `int` 100개뿐이다. `ShowData()`나 `Add()`의 코드는 딱 한 벌만 있고, 모든 객체가 그걸 같이 쓴다. 그럼 함수는 지금 어느 객체를 다루는지 어떻게 알까? 숨겨진 인자 `this`로 받는다. C로 흉내 내 보면 감이 온다.

```c
typedef struct { int data_; } Data;

void Data_ShowData(Data* this_) { printf("%d\n", this_->data_); }
void Data_Add(Data* this_, int num) { this_->data_ += num; }

// obj.Add(3);  →  Data_Add(&obj, 3);
```

그러니까 일반 멤버함수 호출은 그냥 평범한 함수 호출이다. 어떤 함수를 부를지 컴파일할 때 이미 정해진다. `sizeof(Data)`를 찍어 보면 `sizeof(int)`와 똑같이 나온다.

## 가상함수 테이블

`virtual`이 붙으면 얘기가 달라진다. 포인터가 실제로 어떤 객체를 가리킬지는 실행해 봐야 알기 때문에, 컴파일 시점에는 어떤 함수를 부를지 정할 수가 없다. 컴파일러는 이걸 테이블 하나로 해결한다.

```cpp
class AAA {
 public:
  virtual void Func1() { std::cout << "AAA::Func1\n"; }
  virtual void Func2() { std::cout << "AAA::Func2\n"; }
};

class BBB : public AAA {
 public:
  void Func1() override { std::cout << "BBB::Func1\n"; }
  void Func3() { std::cout << "BBB::Func3\n"; }
};
```

가상함수가 있는 클래스마다 가상함수 주소를 모아 둔 테이블(vtable)이 하나씩 생긴다. 그리고 객체마다 자기 클래스의 vtable을 가리키는 숨은 포인터(vptr)가 하나 들어간다.

```
AAA 객체                AAA의 vtable
┌──────────┐          ┌──────────────────┐
│ vptr ────┼────────▶ │ [0] AAA::Func1   │
└──────────┘          │ [1] AAA::Func2   │
                      └──────────────────┘
```

```
BBB 객체                BBB의 vtable
┌──────────┐          ┌──────────────────┐
│ vptr ────┼────────▶ │ [0] BBB::Func1   │  ← 오버라이딩해서 바뀐 칸
└──────────┘          │ [1] AAA::Func2   │  ← 물려받은 그대로
                      └──────────────────┘
```

`AAA`의 vtable에서 0번 칸은 `AAA::Func1`이지만, `BBB`의 vtable에서는 같은 0번 칸에 `BBB::Func1`이 들어가 있고 `AAA::Func1`은 아예 없다. 오버라이딩이라는 게 결국 테이블의 그 칸에 유도 클래스 함수 주소를 대신 써 넣는 일이다. 한편 `Func3`는 `virtual`이 아니라서 vtable에 칸이 없다. 평범한 멤버함수처럼 컴파일할 때 호출 대상이 정해진다.

그래서 이런 코드가 동작한다.

```cpp
AAA* ptr = new BBB();
ptr->Func1();   // BBB::Func1 출력
```

내부적으로는 대략 이렇게 처리된다.

```
ptr->Func1()
  ⇒ (ptr->vptr)[0](ptr)
       ① 객체에서 vptr을 읽고
       ② vtable 0번 칸에서 함수 주소를 읽고
       ③ 그 주소로 간접 호출 (this = ptr)
```

컴파일러가 만드는 코드는 "vtable 0번 칸을 불러라"까지다. 그 칸에 뭐가 들어 있는지는 실행할 때 객체의 vptr이 정한다. 동적 바인딩이라는 게 이게 전부다.

공짜는 아니다. 객체마다 포인터가 하나씩 늘고, 호출할 때마다 메모리를 두 번 더 읽은 뒤 간접 호출을 한다. 그리고 컴파일러가 어떤 함수가 불릴지 모르니 인라이닝도 하기 어렵다. 대부분은 신경 쓸 수준이 아니지만, 아주 작은 함수를 루프 안에서 수백만 번 부르면 차이가 난다.

이 비용을 줄이는 방법 중 하나가 `final`이다. 클래스에 `final`을 붙이면 더 이상 유도 클래스가 없다는 걸 컴파일러가 알게 된다. 그러면 그 타입으로 하는 가상 호출은 어떤 함수가 불릴지 확실하니, vtable을 거치지 않는 직접 호출로 바꿀 수 있다(devirtualization). 인라이닝도 다시 가능해진다.

### 생성자에서 가상함수를 부르면

위에서 `ptr->Func1()`은 `BBB::Func1`을 불렀다. 그런데 같은 호출을 `AAA`의 생성자 안에서 하면 결과가 다르다.

```cpp
class AAA {
 public:
  AAA() { Func1(); }
  virtual void Func1() { std::cout << "AAA::Func1\n"; }
};

class BBB : public AAA {
 public:
  BBB() : name_("bbb") {}
  void Func1() override { std::cout << "BBB::Func1 " << name_ << '\n'; }
 private:
  std::string name_;
};

BBB* p = new BBB();   // "AAA::Func1" 출력
```

`BBB` 객체를 만들었는데 `BBB::Func1`이 아니라 `AAA::Func1`이 불린다. `new BBB()` 한 줄이 메모리에서 어떻게 처리되는지 따라가 보면 이유가 보인다.

**1단계: 메모리 할당.** 먼저 `operator new`가 `sizeof(BBB)`만큼 메모리를 잡는다. 이 시점에는 아직 생성자가 하나도 돌지 않았다. vptr 자리도, `name_` 자리도 쓰레기 값이다.

```
p가 가리킬 메모리
┌──────────────────────┐
│ vptr   : ???         │
├──────────────────────┤
│ name_  : ???         │
└──────────────────────┘
```

**2단계: `AAA` 생성자.** 이제 `BBB` 생성자가 불리는데, `BBB` 생성자는 자기 일을 하기 전에 기초 클래스인 `AAA` 생성자부터 부른다. `AAA` 생성자는 맨 먼저 vptr에 `AAA`의 vtable 주소를 써 넣고, 그다음 본문을 실행한다.

```
┌──────────────────────┐
│ vptr   : AAA vtable ─┼──▶ [0] AAA::Func1
├──────────────────────┤
│ name_  : ???         │   ← 아직 초기화 전
└──────────────────────┘
```

본문의 `Func1()`도 가상 호출이니 vptr을 따라간다. 지금 vptr이 가리키는 건 `AAA`의 vtable이라서 `AAA::Func1`이 불린다.

**3단계: `BBB` 생성자.** `AAA` 생성자가 끝나고 `BBB` 생성자로 돌아오면, vptr을 `BBB`의 vtable 주소로 덮어쓴다. 그다음 `name_`을 `"bbb"`로 초기화하고, 마지막으로 `BBB` 생성자 본문을 실행한다.

```
┌──────────────────────┐
│ vptr   : BBB vtable ─┼──▶ [0] BBB::Func1
├──────────────────────┤
│ name_  : "bbb"       │
└──────────────────────┘
```

**4단계: 완성.** `new`가 이 메모리의 주소를 돌려주고 `p`에 담긴다. 이제부터 `p->Func1()`을 부르면 `BBB::Func1`이 불린다.

`BBB b;`처럼 스택에 만들 때도 순서는 같다. 1단계에서 `operator new` 대신 스택에 자리를 잡는다는 점만 다르다.

만약 2단계에서 `BBB::Func1`이 불렸다면 어땠을까. 아직 초기화되지 않은 `name_`을 출력하려다 프로그램이 죽었을 수도 있다. 그래서 C++은 일부러 이렇게 동작한다. `AAA` 생성자가 도는 동안 이 객체는 아직 `AAA`일 뿐이고, `BBB`가 되는 건 `BBB` 생성자에 들어간 다음이다.

### 소멸자에서 가상함수를 부르면

소멸자도 같은 일이 일어난다. 순서만 거꾸로다. `AAA`에 소멸자를 하나 추가하고 그 안에서 `Func1()`을 불러 보자.

```cpp
class AAA {
 public:
  AAA() { Func1(); }
  virtual ~AAA() { Func1(); }
  virtual void Func1() { std::cout << "AAA::Func1\n"; }
};

delete p;   // "AAA::Func1" 출력
```

이번에도 `BBB` 객체를 지우는데 `AAA::Func1`이 불린다. `delete p;` 한 줄이 메모리에서 어떻게 처리되는지 따라가 보자.

**1단계: `BBB` 소멸자 본문.** 지우기 직전의 객체는 완성된 `BBB`다. vptr은 `BBB`의 vtable을 가리키고 `name_`도 살아 있다. `BBB` 소멸자 본문이 이 상태에서 실행된다. 여기서 `Func1()`을 불렀다면 `BBB::Func1`이 불렸을 것이다.

```
┌──────────────────────┐
│ vptr   : BBB vtable ─┼──▶ [0] BBB::Func1
├──────────────────────┤
│ name_  : "bbb"       │
└──────────────────────┘
```

**2단계: `BBB` 멤버 정리.** 본문이 끝나면 `BBB`의 멤버인 `name_`이 파괴된다. 문자열 버퍼가 해제되고, 이 자리는 더 이상 믿을 수 없는 값이 된다.

```
┌──────────────────────┐
│ vptr   : BBB vtable  │
├──────────────────────┤
│ name_  : (파괴됨)    │
└──────────────────────┘
```

**3단계: `AAA` 소멸자.** 이어서 `AAA` 소멸자가 불린다. `AAA` 소멸자는 맨 먼저 vptr을 `AAA`의 vtable 주소로 되돌려 놓고, 그다음 본문을 실행한다.

```
┌──────────────────────┐
│ vptr   : AAA vtable ─┼──▶ [0] AAA::Func1
├──────────────────────┤
│ name_  : (파괴됨)    │
└──────────────────────┘
```

본문의 `Func1()`은 vptr을 따라가는데, 지금 vptr은 `AAA`의 vtable을 가리킨다. 그래서 `AAA::Func1`이 불린다.

**4단계: 메모리 반환.** 소멸자가 모두 끝나면 `operator delete`가 메모리를 돌려준다. 이제 `p`는 아무것도 아닌 곳을 가리키는 포인터(dangling pointer)가 된다.

생성자 때와 똑같은 이유다. 3단계에서 `BBB::Func1`이 불렸다면 이미 파괴된 `name_`을 출력하려 했을 것이다. 그래서 `BBB` 부분이 정리되고 나면 이 객체는 다시 `AAA`로 취급된다.

결국 생성자나 소멸자가 실행되는 동안 vptr은 그 생성자나 소멸자가 속한 클래스의 vtable을 가리킨다. `AAA` 생성자나 소멸자가 도는 동안에는 `AAA`의 vtable을, `BBB` 쪽이 도는 동안에는 `BBB`의 vtable을 가리킨다. 그래서 그 안에서 부르는 가상함수도 그 클래스의 버전이 불린다.

## 다중상속

처음에 본 메인 창 예제를 코드로 옮겨 보자. 이렇게 구현 없이 순수 가상함수만 있는 인터페이스를 여러 개 상속하는 게 다중상속에서 가장 많이 쓰는 형태다.

```cpp
class TabObserver {
 public:
  virtual void OnTabAdded() = 0;
};

class ThemeObserver {
 public:
  virtual void OnThemeChanged() = 0;
};

class MainWindow : public TabObserver, public ThemeObserver {
 public:
  void OnTabAdded() override { ++tab_count_; }
  void OnThemeChanged() override { /* 화면 다시 그리기 */ }
 private:
  int tab_count_ = 0;
};
```

탭 관리 코드는 `TabObserver*`만, 테마 관리 코드는 `ThemeObserver*`만 들고 있으면 된다. 둘 다 `MainWindow`가 뭔지 몰라도 된다.

### 같은 객체인데 포인터 값이 다르다

이 형태에서 꼭 알아야 할 게 하나 있다. `MainWindow` 객체가 `0x1000`에 있다고 하면(64비트 기준, 주소는 예시다) 메모리는 이렇다.

```
0x1000 ┌───────────────────────────┐
       │ vptr  (TabObserver 부분)  │
0x1008 ├───────────────────────────┤
       │ vptr  (ThemeObserver 부분)│
0x1010 ├───────────────────────────┤
       │ tab_count_                │
       └───────────────────────────┘
```

인터페이스마다 자기 vtable을 가리키는 vptr이 하나씩 있다. 이제 테마 쪽 코드를 보자.

```cpp
void NotifyThemeChanged(ThemeObserver* o) {
  o->OnThemeChanged();
}
```

이 함수는 `ThemeObserver`밖에 모른다. `ThemeObserver` 객체라면 맨 앞에 vptr이 있으니, 받은 주소에서 바로 vptr을 읽어 `OnThemeChanged`를 찾는다. 그런데 `MainWindow`의 시작 주소 `0x1000`을 그대로 넘기면 맨 앞에 있는 건 `TabObserver`의 vptr이다. 엉뚱한 vtable을 보게 된다.

그래서 컴파일러는 `MainWindow*`를 `ThemeObserver*`로 바꿀 때 주소에 8을 더해 `ThemeObserver` 부분인 `0x1008`을 가리키게 만든다.

```cpp
MainWindow* b = new MainWindow();
TabObserver* tab = b;       // 0x1000
ThemeObserver* theme = b;   // 0x1008 ← 여기서 8이 더해진다
NotifyThemeChanged(theme);  // MainWindow::OnThemeChanged가 불린다
```

`TabObserver`는 맨 앞에 있어서 주소가 그대로다. 두 번째 이후의 인터페이스로 바꿀 때만 주소가 달라진다.

### void*가 끼면 생기는 사고

주소를 옮기는 건 컴파일러가 두 타입의 관계를 알 때만 해 준다. 중간에 `void*`를 거치면 그 정보가 사라진다.

```cpp
void* raw = b;                                         // 0x1000
ThemeObserver* wrong = static_cast<ThemeObserver*>(raw);   // 0x1000 그대로
NotifyThemeChanged(wrong);                             // ???
```

`void* raw = b;`는 객체나 vptr을 바꾸지 않고 주소를 `void*`에 담는다. 이후 `static_cast<ThemeObserver*>(raw)`에서 컴파일러가 보는 변환은 `MainWindow* → ThemeObserver*`가 아니라 `void* → ThemeObserver*`다. `static_cast`는 원래 객체의 타입을 찾아 주지 않으므로, `ThemeObserver` 부분으로 이동하는 주소 조정도 일어나지 않는다. 앞에서 가정한 배치에서는 `wrong`이 `0x1000`, 즉 `TabObserver` 부분의 시작 주소를 가리킨다. `NotifyThemeChanged`는 유효한 `ThemeObserver*`를 받았다고 전제하지만, 실제로는 그렇지 않으므로 이 호출은 정의되지 않은 동작이다. vtable 그림을 그대로 따라가면 `MainWindow::OnTabAdded`가 호출되어 탭 개수가 늘어나는 상황을 예상할 수 있지만, 그 결과가 보장되지는 않는다. `raw`가 살아 있는 `MainWindow` 객체의 포인터에서 만들어졌다면, `static_cast<MainWindow*>(raw)`로 원래 타입을 복원한 다음 `ThemeObserver*`로 변환해야 필요한 주소 조정이 이루어진다.

### 다이아몬드와 가상 상속

참고로 다중상속 하면 늘 나오는 다이아몬드 문제도 짧게 짚고 넘어가자.

```cpp
class Base { public: int value_ = 0; };
class MiddleOne : public Base {};
class MiddleTwo : public Base {};
class Last : public MiddleOne, public MiddleTwo {};   // Base가 두 개
```

`Last` 안에 `Base`가 두 벌 들어가서 `value_`가 어느 쪽인지 모호해진다. 중간 클래스를 `virtual public Base`로 상속하면(가상 상속) `Base`가 하나만 남는다. 대신 접근이 한 단계 느려지고 생성자 규칙도 까다로워진다.

다만 위처럼 인터페이스만 상속하면 이런 문제는 거의 생기지 않는다. 인터페이스에는 데이터가 없으니 두 벌이 생겨도 중복될 게 없기 때문이다. 그래서 실무에서 가상 상속을 볼 일은 생각보다 드물다.

## Chromium에서는

마지막으로 위 내용이 실제 큰 프로젝트에서 어떻게 보이는지 Chromium을 예로 짧게 살펴보자.

**인터페이스 다중상속이 기본이다.** Chromium 스타일 가이드(`styleguide/c++/c++.md`)는 다중상속과 가상 상속을 허용하지만 권장하지 않는다. 예외는 인터페이스를 여러 개 상속하는 형태다. 실제로 탭 화면을 담당하는 `WebContentsImpl`은 `WebContents`를 비롯해 `FrameTree::Delegate`, `NavigatorDelegate`, `ui::NativeThemeObserver` 같은 인터페이스를 16개나 상속한다. 대부분이 Delegate와 Observer다. 앞의 `MainWindow` 예제를 크게 키운 모양이고, 그만큼 객체 안에 vptr도 여러 개 들어 있다. 가상 상속은 테스트 코드를 중심으로 일부에서만 보인다.

**vptr을 지키는 빌드 옵션이 있다.** 가상 호출은 vptr을 따라가니, 공격자가 해제된 객체 자리에 가짜 vptr을 심으면 원하는 곳으로 점프시킬 수 있다. 소멸자 절에서 본 dangling pointer가 바로 그 통로다. Chromium은 Clang의 `-fsanitize=cfi-vcall`을 켜서 가상 호출 직전마다 vptr이 그 타입에 맞는 vtable을 가리키는지 검사한다.

**포인터 값이 달라지는 문제는 GC에서도 나온다.** 렌더링 엔진 Blink의 객체는 GC가 관리한다. GC가 객체를 추적하려면 객체가 어디서 시작하는지 알아야 한다. 그런데 앞의 `ThemeObserver*`처럼 두 번째 이후의 기초 클래스 포인터는 객체 시작보다 뒤쪽을 가리킨다. 그래서 Blink에서는 추가로 상속하는 인터페이스를 `GarbageCollectedMixin`으로 만들게 한다. 그러면 GC가 실제 객체의 시작을 찾아 객체 전체를 추적할 수 있다.

**`override`와 `final`을 적극적으로 쓴다.** 오버라이딩한 함수에는 `override`를 붙이도록 하고, 더 상속할 일이 없는 클래스에는 `final`을 붙이는 경우가 많다. vtable의 어느 칸을 바꾸는지 명확히 하고, 앞에서 본 devirtualization의 이점도 얻기 위해서다.

## 마치며

`virtual`과 다중상속은 문법으로는 간단하지만 공짜가 아니다. 객체마다 vptr이 들어가고, 가상 호출마다 vtable을 한 번 거치고, 다중상속을 하면 같은 객체를 가리키는 포인터 값이 달라진다. 생성자와 소멸자가 도는 동안에는 vptr이 단계마다 바뀐다는 것도 봤다. 평소에는 컴파일러가 다 알아서 해 주지만, 이 그림을 머릿속에 갖고 있으면 `void*` 형변환이 왜 위험한지, 생성자에서 가상함수를 부르면 왜 이상하게 동작하는지 같은 질문에 바로 답할 수 있다.
