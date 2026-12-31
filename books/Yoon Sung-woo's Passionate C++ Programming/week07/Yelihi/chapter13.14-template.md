# 13·14장 | Chromium 코드에서 살펴본 C++ 템플릿

교재 13·14장에서 C++ 템플릿 문법을 익힌 뒤, 실제 코드에서 어떤 문제를 해결하는 데 쓰이는지 살펴봤다.

## 왜 Chromium 사례를 살펴봤나?

TypeScript 제네릭을 써 봐서 타입을 인자로 받는 발상은 익숙했다. C++을 배우며 더 궁금했던 것은 비슷한 코드 중 무엇을 템플릿으로 묶을지 판단하는 일이었다. 그래서 AI에 Chromium의 사례를 찾아 달라고 요청했다.

## 사례별로 무엇을 볼까?

각 사례는 Chromium 코드의 문제에서 출발한다. 템플릿으로 어떤 규칙을 공유하고 무엇을 호출부에 남겼는지 살핀 뒤, 다른 코드나 언어에도 적용할 수 있는 판단 기준을 정리한다.

활용 기준은 인용한 Chromium 코드와 문서에서 도출한 해석이다.

문법과 배경 용어는 보충 상자에서 확인할 수 있다.

## 1. 켜기·끄기 설정의 순서를 바꿔도 컴파일된다 - `StrongAlias`

> 같은 `bool`을 쓰는 설정에도 용도별로 다른 타입을 지정해, 인자를 뒤바꿔 전달하면 컴파일 오류가 나게 한다.

비밀번호 추천 화면에 켜기·끄기 설정이 두 개 있다고 하자. 두 설정을 모두 `bool`로 받으면 두 값의 순서를 바꿔도 컴파일은 된다.

| 화면에서 정할 일 | 원래 의도 | 순서가 바뀐 경우 |
| --- | --- | --- |
| 새 비밀번호 만들기를 제안한다 | 끔 | 켬 |
| 저장된 비밀번호를 추천한다 | 켬 | 끔 |

컴파일러가 보는 것은 두 인자의 타입이다. **새 비밀번호 제안 여부**와 **저장된 비밀번호 추천 여부**를 서로 다른 타입으로 표현하면 순서가 뒤바뀐 호출을 컴파일 단계에서 잡을 수 있다.

### ① Chromium 템플릿 원문

`StrongAlias<TagType, UnderlyingType>`은 저장 타입이 같아도 태그가 다르면 다른 클래스 타입이 된다. 두 비밀번호 옵션에서 Chromium은 `UnderlyingType`을 모두 `bool`로 두고, `TagType`을 달리해 용도를 구분한다.

**StrongAlias가 값을 보관하는 방법** · [strong_alias.h 77–136행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/types/strong_alias.h#L77-L136)

```cpp
template <typename TagType, typename UnderlyingType>
class StrongAlias {
 public:
  using underlying_type = UnderlyingType;
  StrongAlias() = default;
  // bool이 별칭 타입으로 암시적으로 변환되는 것을 막는다.
  constexpr explicit StrongAlias(const UnderlyingType& v) : value_(v) {}
  constexpr explicit StrongAlias(UnderlyingType&& v) noexcept
      : value_(std::move(v)) {}
  // … 생략 · 화살표 연산자와 역참조 연산자
  constexpr UnderlyingType& value() & { return value_; }
  constexpr const UnderlyingType& value() const& { return value_; }
  // … 생략 · 임시 객체용 value(), 비교, 해시, 추적 관련 코드
 protected:
  UnderlyingType value_;  // TagType은 별칭을 구분하는 데만 쓰이므로 저장 공간을 차지하지 않는다.
};
```

### ② Chromium에서 사용하는 방식

**비밀번호 추천 기능이 두 옵션을 구분하는 방법** · [password_suggestion_generator.h 26–29행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/components/password_manager/core/browser/password_suggestion_generator.h#L26-L29)

```cpp
using OffersGeneration = base::StrongAlias<class OffersGenerationTag, bool>;
  // … 생략 · 다른 옵션인 ShowAllPasswords
using ShowPasswordSuggestions =
    // 같은 bool을 감싸지만 새 태그를 사용한다.
    base::StrongAlias<class ShowPasswordSuggestionsTag, bool>;
```

**GetSuggestionsForDomain의 매개변수 중 두 자리** · [password_suggestion_generator.h 78–79행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/components/password_manager/core/browser/password_suggestion_generator.h#L78-L79)

```cpp
      OffersGeneration offers_generation,
      ShowPasswordSuggestions show_password_suggestions,
```

[실제 함수 선언](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/components/password_manager/core/browser/password_suggestion_generator.h#L73)에서 두 옵션은 나란히 놓이지만, 각각 `OffersGeneration`과 `ShowPasswordSuggestions`라는 다른 타입을 요구한다.

차이를 보기 위해 위의 두 인자만 받는 `ConfigureSuggestions` 함수를 가정해 보자.

```cpp
void ConfigureSuggestions(OffersGeneration generation,
                          ShowPasswordSuggestions suggestions);

OffersGeneration generation{false};
ShowPasswordSuggestions suggestions{true};

ConfigureSuggestions(generation, suggestions);  // 컴파일 성공
// ConfigureSuggestions(suggestions, generation);  // 주석을 해제하면 컴파일 오류
```

컴파일러는 두 인자를 뒤바꿔 넘긴 경우를 잡아 준다. `OffersGeneration{true}`처럼 올바른 타입에 의도와 다른 값을 넣는 경우는 호출하는 쪽에서 확인해야 한다.

### ③ 왜 이 범위까지 재사용했을까?

`StrongAlias`는 값을 보관하는 구현 하나를 여러 설정에 재사용한다. 새 설정을 추가할 때는 저장 로직을 다시 작성할 필요 없이 전용 태그를 지정하면 된다.

> [!NOTE]
> **보충 · 타입 별칭과 태그**
>
> `using OffersGeneration = bool;`의 두 이름은 같은 타입을 가리킨다. 예제에서 두 옵션의 타입이 달라지는 것은 `using`이 아니라 `StrongAlias`에 전달한 태그가 서로 다르기 때문이다.

- **함께 쓰는 규칙**　값의 용도를 구별한 채 저장하고 꺼낸다.
- **달라지는 부분**　어떤 설정인지 나타내는 태그와 실제 저장할 값의 타입이다.

### ④ 유사한 상황에서의 활용 방식

**표현은 같지만 서로 바꿔 쓰면 안 되는 값이라면, 인터페이스에서 용도를 구분할 가치가 있다.** 사용자 ID와 주문 ID가 둘 다 정수라면 받는 쪽의 선언만 보고는 둘의 차이를 알 수 없다. 서로 다른 타입으로 받으면 호출부에서 의도가 드러나고, 타입 검사가 가능한 언어에서는 뒤바뀐 인자를 실행 전에 검출할 수 있다.

Chromium의 비밀번호 옵션에서 값의 저장과 조회는 공통이고 달라지는 것은 각 값의 의미다. 템플릿으로 저장 구현을 공유하면 용도를 하나 더 구분할 때 같은 래퍼를 다시 작성할 필요가 없다. 이름이 있는 옵션 객체만으로도 호출의 의미가 충분히 드러난다면 전용 타입을 추가하는 이점은 작다.

## 2. 길이가 다른 바이너리 필드를 같은 방식으로 읽고 싶다 - `first<N>()`, `FromBigEndian<T>`

> 먼저 필요한 길이만큼 범위를 꺼낸 뒤, 결과 타입에 맞춰 숫자를 읽는다.

Chromium에는 2바이트 정수를 읽는 함수와 4바이트 정수를 읽는 함수가 있다. 두 함수는 입력 길이와 결과 타입이 다르지만, 바이트를 숫자로 조립하는 순서는 같다. 그 공통 계산을 `FromBigEndian<T>`로 묶는다.

> [!NOTE]
> **보충 · 포트 번호 443과 빅 엔디언**
>
> `01 BB`는 HTTPS에서 흔히 쓰는 포트 번호 443을 16진수 바이트 두 개로 나타낸 값이다.
>
> 빅 엔디언은 큰 자리부터 나열하는 바이트 순서다. `01 BB`에서 첫 바이트 `01`은 256의 묶음 1개, 둘째 바이트 `BB`는 나머지 187을 뜻한다.
>
> | 첫 바이트 | 둘째 바이트 | 합치면 |
> | --- | --- | --- |
> | 1 | 187 | 1 × 256 + 187 = **443** |

### ① Chromium 템플릿 원문

#### 결과 타입이 필요한 바이트 수를 정한다

**읽을 숫자의 종류를 고르면 필요한 길이도 따라 정해진다.** `T`에 `uint16_t`를 넣으면 16비트, 즉 2바이트를 읽는다. `uint32_t`를 넣으면 그 두 배인 4바이트를 읽는다.

`FromBigEndian<T>`는 반환 타입과 입력 길이를 같은 템플릿 인자로 정한다. 반환값은 `T`이고, 입력은 `sizeof(T)`바이트를 가리키는 범위다.

**FromBigEndian 함수 전체** · [byte_conversions.h 46–50행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/numerics/byte_conversions.h#L46-L50)

```cpp
template <typename T>
  requires(ByteConvertible<T>)
// 결과 타입 T의 크기가 입력 바이트 수를 결정한다.
constexpr T FromBigEndian(std::span<const uint8_t, sizeof(T)> bytes) {
  return numerics_internal::FromEndian<std::endian::big, T>(bytes);
}
```

> [!NOTE]
> **보충 · 코드에 나오는 span과 requires**
>
> `std::span`은 데이터를 복사하지 않고 원본의 범위를 가리키는 뷰다. 이 예의 두 번째 템플릿 인자는 뷰의 길이다.
>
> `requires`는 템플릿을 사용할 수 있는 조건을 붙이는 문법이다. 여기서는 [`ByteConvertible`](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/numerics/byte_conversions.h#L23-L25)이 바이트 단위로 안전하게 변환할 수 있는 타입을 고른다.

#### 필요한 바이트만 꺼내 길이까지 전달한다

`first<2>()`는 앞의 두 원소를 가리키고, 길이 2가 타입에 기록된 뷰를 만든다. Chromium의 포트 변환 함수에는 이 길이 정보가 필요하다.

`first(2u)`도 앞의 두 원소를 가리킬 수 있지만, 결과 타입에는 길이를 기록하지 않는다.

`first<2>()`의 범위 검사 시점은 원본의 길이가 타입에 기록되어 있는지에 따라 달라진다. 고정 길이 원본에는 컴파일할 때 검사하고, 아래 예제처럼 동적 길이 원본에는 실행 중에 검사한다.

**동적 길이 `span`에서 앞부분을 꺼내는 두 방식** · [span.h 1186–1201행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/containers/span.h#L1186-L1201)

```cpp
  template <size_t Count>
  constexpr auto first() const {
    SPAN_BOUNDS_CHECK(Count <= size());
    // 원본의 시작 위치를 그대로 쓰고, 길이 Count를 타입에 적는다.
    return UNSAFE_BUFFERS(span<element_type, Count>(unchecked, data(), Count));
  }
  constexpr auto first(StrictNumeric<size_t> count) const {
    SPAN_BOUNDS_CHECK(size_type{count} <= size());
    // 길이는 실행 중에 확인할 수 있다. 타입에는 개수를 적지 않는다.
    return UNSAFE_BUFFERS(span<element_type>(unchecked, data(), count));
  }
```

> [!NOTE]
> **보충 · `first<2>()`와 `first(2u)`의 문법**
>
> `first<2>()`의 `2`는 템플릿 인자다. `first(2u)`의 `2u`는 일반 함수 인자이며, `u`는 부호 없는 정수 리터럴이라는 뜻이다. 이렇게 같은 이름으로 호출 방식이 다른 함수를 제공하는 것을 **오버로딩**이라고 한다.
>
> | 원본 `span`의 길이 | `first<2>()`의 범위 검사 | `first(2u)`의 범위 검사 |
> | --- | --- | --- |
> | 고정 길이 `span<T, 5>` | 컴파일할 때 | 실행 중 |
> | 동적 길이 `span<T>` | 실행 중 | 실행 중 |
>
> 고정 길이 원본에 `first<N>()`을 호출하면 `requires(Count <= extent)`가 범위를 벗어나는 호출을 컴파일 단계에서 막는다. 동적 길이 원본에서는 위 코드처럼 `SPAN_BOUNDS_CHECK`로 현재 길이를 확인한다. [고정 길이 구현](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/containers/span.h#L722-L737) · [동적 길이 구현](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/containers/span.h#L1186-L1200)

### ② Chromium에서 사용하는 방식

#### 두 바이트와 네 바이트를 읽는 함수

**16비트와 32비트용 일반 함수** · [byte_conversions.h 361–373행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/numerics/byte_conversions.h#L361-L373)

```cpp
constexpr uint16_t U16FromBigEndian(std::span<const uint8_t, 2u> bytes) {
  return FromBigEndian<uint16_t>(bytes);
}
constexpr uint32_t U32FromBigEndian(std::span<const uint8_t, 4u> bytes) {
  return FromBigEndian<uint32_t>(bytes);
}
```

| 호출할 함수 | 입력 예시 | 안에서 선택하는 `T` | 결과 |
| --- | --- | --- | ---: |
| `U16FromBigEndian` | `01 BB` | `uint16_t` | 443 |
| `U32FromBigEndian` | `00 01 00 00` | `uint32_t` | 65,536 |

두 번째 예시의 1은 오른쪽에서 세 번째 자리에 있다. 한 자리마다 256배씩 커지므로 1 × 256 × 256이 된다.

#### 포트 번호를 읽을 때 두 템플릿이 만나는 지점

포트 번호 자리에 `01 BB FF`가 왔다고 하자. 맨 앞의 두 바이트만 보면 443이다. 마지막 `FF`를 조용히 버리면 겉보기에는 멀쩡한 숫자가 나온다.

하지만 이 자리는 정확히 두 바이트여야 한다. 그래서 Chromium은 두 질문을 따로 처리한다.

1. **입력이 올바른가?** 전체 길이가 정확히 2인지 검사한다.
2. **다음 함수에 무엇을 넘길까?** 위에서 본 `U16FromBigEndian`이 요구하는 두 바이트짜리 범위를 건넨다.

DNS 파서에서 포트 항목을 읽는 경로를 보면, 길이 검사를 통과한 입력에만 `first<2>()`를 적용한다.

> [!NOTE]
> **보충 · DNS와 파싱**
>
> DNS는 도메인 이름에 해당하는 서버의 연결 정보를 찾는 데 쓰인다. 그 응답에 들어 있는 데이터를 정해진 형식대로 읽어 의미를 꺼내는 일이 **파싱**이다.

**DNS의 HTTPS 레코드에서 포트 번호를 읽는 부분** · [https_record_rdata.cc 377–389행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/dns/https_record_rdata.cc#L377-L389)

```cpp
  std::optional<uint16_t> port;
  if (param_key == dns_protocol::kHttpsServiceParamKeyPort) {
    DCHECK(IsSupportedKey(param_key));
    if (param_value.size() != 2)
      return nullptr;  // 잘못된 길이이므로 이 연결 정보 전체를 거절한다.
    uint16_t port_val =
        base::U16FromBigEndian(base::as_byte_span(param_value).first<2>());
    port = port_val;
  // … 생략 · 다음 필드가 있으면 읽고 실패를 처리하는 부분
  }
```

> [!NOTE]
> **보충 · Chromium의 span과 표준 라이브러리의 span**
>
> `as_byte_span(...).first<2>()`는 Chromium의 `base::span`을 만든다. `U16FromBigEndian`에 넘기면 `std::span<const uint8_t, 2>`로 변환되며, 두 뷰는 원본의 같은 두 바이트를 가리킨다.

| 받은 내용 | 처리 결과 |
| --- | --- |
| 포트 항목이 없음 | 포트 번호를 따로 지정하지 않은 상태로 둔다. |
| `01 BB` | 443을 저장한다. |
| `01` 또는 `01 BB FF` | 길이가 틀려서 이 연결 정보를 거절한다. |

### ③ 왜 이 범위까지 재사용했을까?

`first<2>()`는 세 바이트 중에서도 앞의 두 바이트를 문제없이 꺼낼 수 있다. 따라서 이 함수만으로는 잘못된 `FF`를 알아낼 수 없다. **‘두 개 이상 있다’와 ‘정확히 두 개다’의 차이** 때문에 `if (param_value.size() != 2)`가 필요하다.

`U16FromBigEndian`과 `U32FromBigEndian`은 호출할 때 원하는 결과 타입을 이름으로 드러낸다. 내부에서는 두 함수 모두 `FromBigEndian<T>`에 변환을 맡긴다.

- **함께 쓰는 규칙**　필요한 범위만 가리킨 뒤, 큰 자릿수부터 읽어 숫자 하나로 합친다.
- **달라지는 부분**　`first<N>()`의 `N`은 꺼낼 개수이고 `FromBigEndian<T>`의 `T`는 만들 숫자의 타입이다.
- **입력을 받는 쪽이 맡을 일**　[DNS 파서](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/dns/https_record_rdata.cc#L377)에서처럼 ‘정확히 이 길이여야 한다’는 조건은 그 형식을 아는 코드에 남겨 둔다.

### ④ 유사한 상황에서의 활용 방식

**입력 타입이나 크기가 달라도 변환 규칙이 함께 바뀐다면, 그 계산을 한곳에 두는 편이 유지보수하기 쉽다.** 같은 바이트 순서로 해석하는 로직을 필드별로 복제하면 변환 오류를 고칠 때 여러 경로를 수정해야 한다. Chromium은 계산을 공유하면서 결과 타입과 필요한 입력 길이를 연결해, 두 조건의 관계를 함수 선언에서 읽을 수 있게 했다.

입력 형식이 요구하는 조건은 그 형식을 이해하는 코드에 둔다. 예를 들어 같은 변환 함수를 쓰는 파서라도, 스트림에 바이트가 덜 도착하면 기다리고 완성된 레코드의 길이가 틀리면 거절한다. 이 경계를 두면 한 입력 형식의 검증을 바꿔도 다른 형식이 공유하는 변환은 그대로 쓸 수 있다.

## 3. 알림을 등록하는 함수가 달라도 등록과 해제 절차는 같다 - `ScopedObservation`, `ScopedObservationTraits`

> 관찰을 등록하고 해제하는 절차를 공유한다. 대상과 관찰자의 타입에 맞춰 호출할 함수는 트레이트에서 정한다.

다운로드 목록에서 파일 A의 경고를 읽다가 파일 B를 선택했다. 그때 A의 다운로드가 끝났다. B의 화면에 A가 끝났다는 메시지가 뜬다면 혼란스러울 것이다.

화면은 B를 선택할 때 A의 관찰을 해제하고 B를 등록한다. 창을 닫을 때는 마지막으로 등록한 대상의 관찰을 해제한다.

파일 A와 B는 같은 다운로드 항목 타입으로 다룰 수 있다. Chromium은 등록과 해제 절차를 다운로드 항목뿐 아니라 웹페이지처럼 타입이 다른 대상에도 적용하기 위해 `ScopedObservation`을 쓴다.

### ① Chromium 템플릿 원문

#### 알림을 언제 신청하고 끊을까?

다운로드 항목처럼 상태가 바뀔 때 알림을 보내는 쪽이 `Source`이고, 화면처럼 알림을 받는 쪽이 **관찰자**(`Observer`)다. `ScopedObservation`은 이 관찰자가 현재 어느 대상에 등록되어 있는지 기억한다.

긴 코드에서 먼저 세 줄만 찾아보자.

- `Observe`는 “이제 이 파일의 소식을 받겠다”는 요청이다.
- `Reset`은 “지금 파일의 소식은 그만 받겠다”는 요청이다.
- `~ScopedObservation`은 관리 객체가 사라질 때 `Reset`을 호출한다.

> [!NOTE]
> **보충 · 소멸자와 nullptr**
>
> `~클래스이름`은 객체가 소멸할 때 실행되는 소멸자다. 이 코드에서 `source_ == nullptr`는 관찰 중인 대상이 없다는 뜻이다.

**ScopedObservation의 등록과 해제** · [scoped_observation.h 97–153행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/scoped_observation.h#L97-L153)

```cpp
template <class Source,
          class Observer,
          RawPtrTraits source_ptr_trait = RawPtrTraits::kEmpty>
class ScopedObservation {
 public:
  // … 생략 · 특정 포인터 옵션을 지정하는 별칭
  explicit ScopedObservation(Observer* observer) : observer_(observer) {}
  // 한 번 신청한 알림을 두 객체가 각각 취소하지 않도록 복사를 막는다.
  ScopedObservation(const ScopedObservation&) = delete;
  ScopedObservation& operator=(const ScopedObservation&) = delete;
  ~ScopedObservation() { Reset(); }  // 관리 객체가 사라질 때 남은 등록을 해제한다.
  void Observe(Source* source) {
    DCHECK_EQ(source_, nullptr);
    source_ = source;
    Traits::AddObserver(source_, observer_);  // 이 타입 조합에 맞는 등록 함수를 호출한다.
  }
  void Reset() {
    if (source_) {
      // 대상 주소를 먼저 비워 Reset을 다시 호출해도 중복 해제되지 않는다.
      Traits::RemoveObserver(std::exchange(source_, nullptr), observer_);
    }
  }
  // … 생략 · 상태 확인과 포인터 조회 함수
 private:
  using Traits = ScopedObservationTraits<Source, Observer>;
  const raw_ptr<Observer> observer_;
  raw_ptr<Source, source_ptr_trait> source_ = nullptr;
};
```

#### 도구마다 함수 이름이 다르면 무엇을 바꿀까?

위 코드에서 `Observe`는 `Traits::AddObserver`에 등록을 부탁했다. 여기서 `Traits`는 **이 대상에는 어떤 함수를 호출해야 하는지 모아 둔 코드**다. 먼저 대부분의 대상에 쓸 수 있는 기본 규칙을 보자.

**ScopedObservationTraits의 기본 동작** · [scoped_observation_traits.h 58–76행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/scoped_observation_traits.h#L58-L76)

```cpp
template <class Source, class Observer>
struct ScopedObservationTraits {
  // … 생략 · 두 메서드를 부를 수 있는지 확인하는 static_assert와 오류 안내
  static void AddObserver(Source* source, Observer* observer) {
    source->AddObserver(observer);
  }
  static void RemoveObserver(Source* source, Observer* observer) {
    source->RemoveObserver(observer);
  }
};
```

### ② Chromium에서 사용하는 방식

#### 다운로드 화면에서 알림 대상을 바꾸는 과정

다운로드 화면은 처음에 자신을 관찰자로 지정한다. 파일을 바꿔도 관찰자는 그대로이고, 알림을 보낼 다운로드 항목만 바뀐다.

**다운로드 경고 화면의 멤버 선언** · [download_bubble_security_view_info.h 183–185행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/chrome/browser/ui/download/download_bubble_security_view_info.h#L183-L185)

```cpp
  base::ScopedObservation<download::DownloadItem,
                          download::DownloadItem::Observer>
      download_item_observation_{this};
```

**다른 파일을 선택했을 때의 분기** · [download_bubble_security_view_info.cc 55–58행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/chrome/browser/ui/download/download_bubble_security_view_info.cc#L55-L58)

```cpp
  if (model.GetContentId() != content_id_) {
    Reset();  // 새 항목을 등록하기 전에 이전 항목의 관찰을 해제한다.
    download_item_observation_.Observe(model.GetDownloadItem());
  }
```

**위에서 호출한 화면 정보 객체의 Reset** · [download_bubble_security_view_info.cc 97–101행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/chrome/browser/ui/download/download_bubble_security_view_info.cc#L97-L101)

```cpp
void DownloadBubbleSecurityViewInfo::Reset() {
  content_id_.reset();
  title_text_ = std::u16string();
  download_item_observation_.Reset();
}
```

이름이 같은 `Reset()`이 두 개라서 헷갈릴 수 있다. 화면의 `Reset()`은 파일 이름과 ID를 지우고, 그 안에서 부르는 `download_item_observation_.Reset()`은 알림을 끊는다.

| 시점 | 화면이 알림을 받는 파일 |
| --- | --- |
| 파일 A를 보고 있다 | A |
| B를 선택하고 화면의 `Reset()`이 끝났다 | 없음 |
| `Observe`로 B를 등록했다 | B |
| 화면 정보 객체가 사라졌다 | 없음 |

#### 같은 절차를 웹페이지 알림에 적용하는 방법

페이지의 변화를 관찰하려면 `AddPageNodeObserver`라는 전용 함수를 써야 한다. 다음 예제는 이 함수와 대응하는 해제 함수를 트레이트에 연결한다. `Observe`와 `Reset`은 앞에서 본 구현을 그대로 쓴다.

Chromium은 성능을 관리하기 위해 페이지와 프로세스 등의 관계를 `Graph`라는 객체에 기록한다. 여기서는 그중 페이지에 변화가 생겼을 때만 알림을 받고 싶다.

이 예에서는 `Graph`와 `PageNodeObserver`의 조합에만 다른 등록 규칙을 적용한다. 템플릿 인자를 모두 지정해 한 조합의 구현을 따로 정의하는 **전체 특수화**를 사용한다.

**Graph와 PageNodeObserver 조합의 전체 특수화** · [graph.h 243–254행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/components/performance_manager/public/graph/graph.h#L243-L254)

```cpp
template <>
struct ScopedObservationTraits<performance_manager::Graph,
                               performance_manager::PageNodeObserver> {
  static void AddObserver(performance_manager::Graph* graph,
                          performance_manager::PageNodeObserver* observer) {
    graph->AddPageNodeObserver(observer);
  }
  static void RemoveObserver(performance_manager::Graph* graph,
                             performance_manager::PageNodeObserver* observer) {
    graph->RemovePageNodeObserver(observer);
  }
};
```

| 요청 | 보통의 대상 | `Graph`에서 페이지를 관찰할 때 |
| --- | --- | --- |
| 알림 신청 | `AddObserver` | `AddPageNodeObserver` |
| 알림 해제 | `RemoveObserver` | `RemovePageNodeObserver` |

같은 파일에서 [다른 관찰자 조합](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/components/performance_manager/public/graph/graph.h#L230)도 볼 수 있다. 각 조합에서 마지막으로 호출하는 함수 이름만 찾아보면 차이가 보인다.

### ③ 왜 이 범위까지 재사용했을까?

`ScopedObservation`은 관찰 중인 대상을 기억하고 등록 해제 절차를 한곳에서 관리한다. 화면은 파일 선택이 바뀌면 이 객체에 이전 등록 해제와 새 등록을 요청한다.

`ScopedObservationTraits`는 대상과 관찰자의 타입에 맞는 등록·해제 함수를 고른다. 이처럼 타입마다 달라지는 규칙을 담은 코드를 **트레이트**라고 한다.

화면 정보 객체가 사라지면 그 멤버인 `ScopedObservation`도 소멸하면서 남은 등록을 해제한다. 템플릿은 대상 타입이 달라져도 이 정리 절차를 재사용한다.

> [!NOTE]
> **보충 · RAII**
>
> 자원의 관리를 객체의 수명에 묶는 방식이다. 여기서 관리하는 자원은 알림 등록이다. 등록을 해제한 뒤에도 다운로드는 계속될 수 있다.

관찰하는 대상이 먼저 사라지는 경우에는 대상이 아직 유효할 때 `Reset()`을 호출해 등록을 해제해야 한다. 그래야 나중에 `ScopedObservation`이 소멸할 때 이미 사라진 대상에 접근하지 않는다.

- **함께 쓰는 규칙**　대상을 바꾸기 전에 이전 등록을 해제하고, 화면이 사라지면 남은 등록도 해제한다.
- **달라지는 부분**　알림을 보내고 받는 타입, 그리고 두 타입의 조합에 따라 호출할 등록·해제 함수다.
- **화면이 맡을 일**　선택한 파일이 실제로 바뀌었는지 판단하고 이전 제목을 지운다.

### ④ 유사한 상황에서의 활용 방식

**여러 대상이 같은 등록·해제 절차를 따르고 실제 호출만 다르다면, 절차와 대상별 연결을 분리할 가치가 있다.** 여러 화면이 각각 해제 시점을 관리하면 화면을 추가하거나 닫는 흐름을 바꿀 때 해제 누락이 생기기 쉽다. 공통 관리 객체가 등록 상태를 보관하고 정리를 맡으면 그 규칙을 한곳에서 확인할 수 있다.

Chromium의 트레이트는 대상 타입에 맞는 함수만 연결한다. 다른 언어에서도 같은 역할을 인터페이스나 작은 어댑터로 표현할 수 있다. 대상에 따라 취소 토큰을 보관해야 하는 등 절차 자체가 달라진다면, 공통으로 묶을 범위를 다시 살펴야 한다. [Chromium의 관찰 등록과 트레이트 설명](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/scoped_observation.h#L83-L89)

## 4. 탭마다 필요한 정보만 따로 저장하고 싶다 - `WebContentsUserData<T>`

> 각 `WebContents`에 정보를 저장하고, 정보의 타입에 연결된 키로 같은 항목을 찾아 꺼낸다.

탭 A는 사용자가 직접 소리를 껐고, 탭 B는 확장 프로그램이 소리를 껐다고 하자. 두 탭 모두 조용하지만 이유는 다르다. 나중에 어느 탭을 확인하든 그 탭에 맞는 사유가 나와야 한다.

음소거 사유처럼 탭에 붙는 정보가 늘어나도 특정 탭에서 항목을 찾아 없으면 만드는 절차는 같다. Chromium의 `WebContentsUserData<T>`는 이 절차를 정보 타입에 관계없이 재사용한다.

### ① Chromium 템플릿 원문

각 탭에 기록장이 하나씩 있다고 생각해 보자. 두 기록장 모두 ‘음소거 사유’라는 항목이 있어도 내용은 서로 다를 수 있다.

| 코드에서 하는 선택 | 기록장으로 생각하면 | 실제 코드 |
| --- | --- | --- |
| 어느 탭인가? | A와 B 중 어느 기록장을 펼칠까? | `contents` |
| 무슨 정보인가? | 어느 항목을 찾을까? | `T`에 해당하는 키 |
| 무엇을 기록했나? | 그 항목에 적힌 내용은 무엇일까? | `metadata->reason` |

Chromium은 탭의 웹 콘텐츠를 관리하는 `WebContents`에 정보의 저장소를 둔다. 따라서 데이터의 수명은 현재 문서보다 `WebContents`의 수명에 맞춰진다.

`T`는 그 저장소 안에서 어느 종류의 정보를 다룰지 정한다. `CreateForWebContents`는 해당 항목이 없을 때만 만들고, `FromWebContents`는 같은 키로 항목을 찾는다.

**WebContentsUserData의 생성, 조회, 키 선택** · [web_contents_user_data.h 47–104행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/content/public/browser/web_contents_user_data.h#L47-L104)

```cpp
template <typename T>
class WebContentsUserData : public base::SupportsUserData::Data {
 public:
  // … 생략 · 연결된 WebContents의 주소를 저장하는 생성자
  template <typename... Args>
  static void CreateForWebContents(WebContents* contents, Args&&... args) {
    DCHECK(contents);
    if (!FromWebContents(contents)) {  // 이 타입의 객체가 없을 때만 새로 만든다.
      contents->SetUserData(
          UserDataKey(),
          base::WrapUnique(new T(contents, std::forward<Args>(args)...)));
    }
  }
  // … 생략 · 생성과 조회를 한 번에 처리하는 GetOrCreateForWebContents
  static T* FromWebContents(WebContents* contents) {
    DCHECK(contents);
    // 같은 키로 찾은 객체를 T 포인터로 되돌린다.
    return static_cast<T*>(contents->GetUserData(UserDataKey()));
  }
  // … 생략 · 읽기 전용 객체를 받는 조회 함수
  // T의 정적 멤버 주소를 저장과 조회에 공통 키로 쓴다.
  static const void* UserDataKey() { return &T::kUserDataKey; }
  // … 생략 · 연결된 WebContents 조회 함수와 내부 포인터
};
```

### ② Chromium에서 사용하는 방식

음소거 사유를 보관하는 타입은 `LastMuteMetadata`다. 이 타입은 `WebContentsUserData`를 상속하면서 자기 자신을 템플릿 인자로 넘긴다. 그래서 앞에서 본 `T* FromWebContents(...)`의 반환 타입이 여기서는 `LastMuteMetadata*`가 된다.

**음소거 사유를 담는 타입** · [tab_muted_utils.h 17–28행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/chrome/browser/ui/tabs/tab_muted_utils.h#L17-L28)

```cpp
struct LastMuteMetadata
    // 자기 타입을 T로 넣어 조회 결과도 LastMuteMetadata*가 되게 한다.
    : public content::WebContentsUserData<LastMuteMetadata> {
  // … 생략 · 소멸자, 사유와 확장 프로그램 ID를 담는 필드
 private:
  explicit LastMuteMetadata(content::WebContents* contents);
  // friend로 지정한 이 클래스는 비공개 생성자를 호출할 수 있다.
  friend class content::WebContentsUserData<LastMuteMetadata>;
  WEB_CONTENTS_USER_DATA_KEY_DECL();
};
```

**SetTabAudioMuted에서 사유를 먼저 기록하는 부분** · [tab_muted_utils.cc 27–38행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/chrome/browser/ui/tabs/tab_muted_utils.cc#L27-L38)

```cpp
  LastMuteMetadata::CreateForWebContents(contents);
  LastMuteMetadata* const metadata =
      LastMuteMetadata::FromWebContents(contents);
  metadata->reason = reason;
  // … 생략 · 확장 프로그램 ID 갱신
  contents->SetAudioMuted(mute);
```

**먼저 사유를 기록하고, 그다음 음소거 상태를 바꾼다.** 3절의 관찰자처럼 상태 변경 알림을 받는 코드가 곧바로 사유를 조회할 수 있기 때문이다. 순서가 바뀌면 새 음소거 상태와 이전 사유가 함께 표시될 수 있다. [원문의 설명](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/chrome/browser/ui/tabs/tab_muted_utils.cc#L24)에도 이 순서를 택한 이유가 적혀 있다.

### ③ 왜 이 범위까지 재사용했을까?

`contents`는 어느 탭의 저장소를 볼지 지정한다. 두 탭에 `LastMuteMetadata`가 있어도 각각 자기 탭의 음소거 사유를 돌려준다.

`T`는 저장소 안의 항목을 구분한다. `UserDataKey()`는 이 타입에 선언된 정적 멤버의 주소를 키로 쓰므로, 저장과 조회에서 같은 항목을 가리킬 수 있다.

- **함께 쓰는 규칙**　같은 탭에서 같은 정보를 다시 요청하면 기존 항목을 돌려준다.
- **달라지는 부분**　정보의 종류가 달라질 때는 `T`를, 탭만 바뀔 때는 `contents`를 바꾼다.
- **음소거 기능이 맡을 일**　사유를 언제 갱신할지 정한다.

### ④ 유사한 상황에서의 활용 방식

**여러 기능이 같은 객체에 각자의 상태를 붙인다면, 공통 저장 방식이 유용한 기준은 그 상태들이 객체와 수명을 공유하느냐다.** 기능마다 별도 저장소를 만들면 소유 객체가 사라질 때 데이터를 언제 정리하는지 여러 곳을 확인해야 한다. 객체에 저장소를 두면 어느 객체가 상태를 소유하는지 분명해진다.

Chromium은 정보 타입을 키에 연결해 기능별 생성·조회 절차를 공유한다. 새 정보를 추가해도 탭 클래스에 기능별 필드와 조회 메서드를 반복해서 넣을 필요가 없다. 수명이 다른 상태까지 같은 저장소에 넣으면 별도 초기화·정리 코드가 늘어난다. Chromium이 문서 수명의 데이터에 별도 도구를 안내하는 이유도 이 기준으로 설명할 수 있다. [Chromium의 저장 수명 안내](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/content/public/browser/web_contents_user_data.h#L13-L22)

## 5. 만드는 방법이 다른 버퍼를 같은 전송 코드에 넘기고 싶다 - `MakeRefCounted<T>`, `scoped_refptr<T>`

> 종류에 맞게 객체를 만들고, 공통 타입으로 변환할 수 있는 포인터를 넘긴다.

Chromium은 HTTP 요청을 보내기 전에 데이터를 담을 버퍼를 만든다. 어느 버퍼를 선택하느냐에 따라 생성자에 전달하는 값이 달라진다.

- 보낼 내용을 이제 채울 예정이라면 **얼마나 큰 공간이 필요한지** 알려 준다.
- 보낼 내용을 글자로 이미 만들어 두었다면 **그 문자열**을 넘긴다.

`MakeRefCounted<T>`는 버퍼 생성과 첫 참조 확보를 한곳에서 처리한다. 전송이 끝날 때까지 버퍼를 사용할 쪽은 반환된 `scoped_refptr<T>`로 참조를 보유한다.

전송 코드는 서로 다르게 만든 버퍼를 공통 타입인 `IOBuffer`로 받는다.

### ① Chromium 템플릿 원문

#### 만들 때는 버퍼마다 필요한 값을 전달한다

`scoped_refptr`는 버퍼를 가리키는 동시에 버퍼의 수명을 관리하는 스마트 포인터다. 버퍼를 계속 사용할 수 있도록 보유한 참조의 개수를 **참조 수**라고 한다. 마지막 참조를 놓아 참조 수가 0이 되면 버퍼가 정리된다.

`MakeRefCounted`에서 `T`는 만들 버퍼의 타입이다. 버퍼마다 생성자 인자의 개수와 타입이 다를 수 있으므로, 호출자가 제공한 인자를 선택한 `T`의 생성자에 전달한다.

**MakeRefCounted 함수 전체** · [scoped_refptr.h 149–153행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/memory/scoped_refptr.h#L149-L153)

```cpp
template <typename T, typename... Args>
scoped_refptr<T> MakeRefCounted(Args&&... args) {
  T* obj = new T(std::forward<Args>(args)...);
  // 객체를 만들 때 참조 수가 몇으로 시작하는지에 맞춰 처리한다.
  return subtle::AdoptRefIfNeeded(obj, subtle::GetRefCountPreference<T>());
}
```

> [!NOTE]
> **보충 · Args...와 std::forward**
>
> `Args...`는 인자 타입을 0개 이상 받는 가변 길이 목록이다. `std::forward`는 호출자가 값을 넘긴 방식을 생성자까지 유지한다. 예를 들어 문자열을 그대로 전달한 경우와 `std::move`로 이동해도 된다고 표시한 경우를 구분한다.

버퍼를 만든 뒤 처음 참조를 확보하는 방식도 타입에 따라 달라진다. `MakeRefCounted<T>()`를 호출하는 쪽은 그 차이를 직접 처리할 필요가 없다.

> [!NOTE]
> **보충 · 초기 참조 수가 0인 경우와 1인 경우**
>
> 참조 수가 0에서 시작하는 타입은 첫 포인터가 참조 수를 늘린다. 이미 1에서 시작하는 타입은 첫 포인터가 그 참조를 넘겨받는다.
>
> | 만들자마자 기록된 참조 수 | 첫 포인터가 할 일 | 결과 |
> | --- | --- | --- |
> | 0 | 하나를 더한다. | 1 |
> | 1 | 이미 기록된 하나를 넘겨받는다. | 1 |
>
> 이미 1인데 또 1을 더하면, 포인터를 하나만 만들고도 두 곳이 사용하는 것으로 기록된다. 마지막 사용자가 떠나도 숫자가 1이어서 객체가 계속 남을 수 있다.
>
> **시작 값에 따라 선택하는 두 함수** · [scoped_refptr.h 135–143행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/memory/scoped_refptr.h#L135-L143)
>
> ```cpp
> template <typename T>
> scoped_refptr<T> AdoptRefIfNeeded(T* obj, StartRefCountFromZeroTag) {
>   return scoped_refptr<T>(obj);  // 일반 생성자가 참조 수를 0에서 1로 올린다.
> }
> template <typename T>
> scoped_refptr<T> AdoptRefIfNeeded(T* obj, StartRefCountFromOneTag) {
>   return AdoptRef(obj);  // 숫자를 늘리지 않고 이미 기록된 참조를 넘겨받는다.
> }
> ```

#### 넘길 때는 공통 타입으로 바꿀 수 있는지 확인한다

`IOBuffer`는 두 버퍼가 공통으로 제공하는 기능을 묶은 클래스다. `StringIOBuffer`는 그 기능에 문자열을 보관하는 방법을 더한 버퍼다. 따라서 문자열 버퍼도 `IOBuffer`로 다룰 수 있다.

그런데 `StringIOBuffer*`를 `IOBuffer*`로 바꿀 수 있어도, 두 포인터를 각각 `scoped_refptr`로 감싼 뒤에는 그 변환이 저절로 따라오지 않는다. 이때 다른 타입의 포인터를 받아 새 포인터를 만드는 **변환 생성자**가 필요하다.

아래의 `U`와 `T`를 `StringIOBuffer`와 `IOBuffer`로 바꿔 읽어 보자. `U`는 **지금 가진 버퍼**, `T`는 **받는 쪽이 요구하는 버퍼**의 타입이다. 아래 `requires` 한 줄이 `U*`를 `T*`로 바꿀 수 있는지 확인한다.

포인터를 넘기는 방법은 두 가지다. 원래 쪽도 계속 사용하려면 **복사**하고, 새 쪽에 맡기고 원래 쪽은 비워도 된다면 **이동**한다. 여기서 복사하거나 옮기는 것은 **버퍼를 관리하는 포인터**다. 버퍼 안의 데이터는 그대로 한 곳에 남는다.

**scoped_refptr의 변환 생성자** · [scoped_refptr.h 231–385행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/memory/scoped_refptr.h#L231-L385)

```cpp
template <class T>
class TRIVIAL_ABI scoped_refptr {
 public:
  // … 생략 · 타입 별칭과 빈 포인터를 만드는 생성자
  scoped_refptr(T* p) : ptr_(p) {
    if (ptr_) {
      AddRef(ptr_);
    }
  }
  // … 생략 · 같은 타입끼리의 복사 생성자
  template <typename U>
    requires(std::convertible_to<U*, T*>)  // U*가 T*로 자동 변환될 수 있을 때만 이 생성자를 쓴다.
  // 원본의 주소를 위 생성자에 전달해 참조를 하나 더 얻는다.
  scoped_refptr(const scoped_refptr<U>& r) : scoped_refptr(r.ptr_) {}
  // … 생략 · 같은 타입끼리의 이동 생성자
  template <typename U>
    requires(std::convertible_to<U*, T*>)
  // 원본의 주소를 직접 가져온다. 참조를 더하지 않는다.
  scoped_refptr(scoped_refptr<U>&& r) noexcept : ptr_(r.ptr_) {
    r.ptr_ = nullptr;
  }
  // … 생략 · 소멸자와 대입 연산자 등 나머지 멤버
};
```

이 조건을 만족하므로 `scoped_refptr<StringIOBuffer>`를 `scoped_refptr<IOBuffer>`로 넘길 수 있다. 반대 방향은 자동 변환이 허용되지 않는다.

> [!NOTE]
> **보충 · 변환 생성자가 ptr_에 접근하는 이유**
>
> 서로 다른 타입을 감싼 `scoped_refptr`도 [`friend` 선언](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/memory/scoped_refptr.h#L348-L351) 덕분에 상대 포인터의 내부 주소를 읽을 수 있다.

### ② Chromium에서 사용하는 방식

#### 크기 또는 문자열로 버퍼 만들기

Chromium의 `SendRequest`는 헤더와 본문을 합칠 공간을 만드는 경로와 이미 만든 헤더 문자열을 넘기는 경로에서 각각 다른 버퍼 타입을 생성한다.

**SendRequest에서 본문과 헤더를 합치는 경로** · [http_stream_parser.cc 264–265행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L264-L265)

```cpp
    auto merged_request_headers_and_body =
        base::MakeRefCounted<IOBufferWithSize>(merged_size);
```

**같은 함수에서 헤더 문자열을 넘기는 경로** · [http_stream_parser.cc 298–300행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L298-L300)

```cpp
    size_t request_size = request.size();  // 문자열을 이동하기 전에 길이를 기록해 둔다.
    scoped_refptr<StringIOBuffer> headers_io_buf =
        base::MakeRefCounted<StringIOBuffer>(std::move(request));
```

첫 번째 호출에서 괄호 안에 들어가는 값은 **필요한 크기**다. 두 번째는 **이미 만든 문자열**이다. 두 경우 모두 `MakeRefCounted`를 쓰므로 요청을 만드는 쪽은 버퍼의 종류와 재료만 고르면 된다.

#### 두 버퍼를 같은 생성자에 넘기기

| 앞에서 만든 버퍼 | 넘기는 쪽의 타입 | 받는 쪽이 요구하는 타입 |
| --- | --- | --- |
| 크기를 지정한 버퍼 | `scoped_refptr<IOBufferWithSize>` | `scoped_refptr<IOBuffer>` |
| 문자열을 담은 버퍼 | `scoped_refptr<StringIOBuffer>` | `scoped_refptr<IOBuffer>` |

처음에 포인터 하나만 버퍼를 보관한다고 가정하자. 다른 포인터를 만들고 난 직후의 차이는 이렇다.

| 넘기는 방법 | 원래 포인터 | 새 포인터 | 같은 버퍼를 보관하는 참조 수 |
| --- | --- | --- | ---: |
| 복사 | 계속 사용 가능 | 같은 버퍼를 가리킴 | 2 |
| 이동 | 비어 있음 | 같은 버퍼를 가리킴 | 1 |

아래 첫 번째 호출은 원래 포인터도 계속 사용하므로 참조를 복사한다. 두 번째 호출은 `std::move`로 기존 참조를 넘긴다.

**두 경로가 DrainableIOBuffer를 만드는 부분** · [http_stream_parser.cc 268–302행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L268-L302)

```cpp
    request_headers_ = base::MakeRefCounted<DrainableIOBuffer>(
      // 원래 포인터를 계속 쓸 수 있게 같은 버퍼를 함께 보관한다.
        merged_request_headers_and_body, merged_size);
  // … 생략 · 본문을 채우는 처리와 다른 분기의 문자열 버퍼 생성
    request_headers_ = base::MakeRefCounted<DrainableIOBuffer>(
      // 문자열 버퍼를 관리할 책임을 새 포인터에 넘긴다.
        std::move(headers_io_buf), request_size);
```

**두 경우 모두 받는 쪽은 같은 생성자를 쓴다** · [io_buffer.cc 89–90행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/base/io_buffer.cc#L89-L90)

```cpp
DrainableIOBuffer::DrainableIOBuffer(scoped_refptr<IOBuffer> base, size_t size)
    // 보낼 구간은 따로 가리키고, base_가 원본을 계속 보관한다.
    : IOBuffer(base->first(size)), base_(std::move(base)) {}
```

위 생성자의 첫 번째 매개변수는 `scoped_refptr<IOBuffer> base`다. 두 호출 모두 이 자리에 맞춰 포인터가 변환된다. 그래서 받는 쪽은 원본이 어떤 종류의 버퍼였는지 다시 구별할 필요가 없다.

### ③ 왜 이 범위까지 재사용했을까?

`MakeRefCounted`가 공유하는 부분은 객체를 만든 뒤 첫 번째 참조를 확보하는 처리다. 객체의 종류와 생성에 필요한 인자는 호출할 때 정한다.

`scoped_refptr`의 변환 생성자가 공유하는 부분은 참조를 복사하거나 넘기는 처리다. 원본 타입의 포인터를 대상 타입의 포인터로 바꿀 수 있는 경우에만 이 처리를 적용한다.

- **함께 쓰는 규칙**　객체를 만든 뒤 수명을 관리할 포인터로 감싸고, 허용된 변환을 통해 그 포인터를 복사하거나 옮긴다.
- **달라지는 부분**　버퍼의 종류, 생성자에 전달할 값, 받는 쪽이 요구하는 타입이다.
- **HTTP 요청 코드가 맡을 일**　헤더와 본문을 합칠지 결정하고 전송한 양을 기록한다. 버퍼 종류와 관계없이 전송 처리에서는 `IOBuffer`가 제공하는 기능을 쓴다.

> [!NOTE]
> **보충 · 일부만 전송됐다면?**
>
> 100바이트 중 40바이트를 보냈을 때 [전송 코드](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L477)는 `DrainableIOBuffer`의 [DidConsume](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/base/io_buffer.cc#L92)에 40을 전달한다. 남은 60바이트를 추적하는 일은 어떤 버퍼를 받았든 똑같다. 바로 이 부분은 일반 함수 하나로 충분하다.

### ④ 유사한 상황에서의 활용 방식

**객체를 만드는 방법은 자주 달라지지만 사용하는 쪽이 요구하는 동작은 같다면, 구체 타입의 차이를 생성 경계에 두는 편이 유리하다.** Chromium의 전송 코드는 버퍼가 문자열에서 왔는지, 크기를 지정해 만들었는지 알 필요가 없다. 공통 인터페이스에만 의존하면 새로운 버퍼를 추가해도 그 버퍼를 실제로 사용하는 전송 코드까지 따라 바꿀 일이 줄어든다.

생성 쪽에서도 타입마다 같은 소유권 규칙을 지켜야 한다면 생성 도구를 공유할 이유가 있다. Chromium의 `MakeRefCounted<T>`는 생성자에 전달하는 값은 타입마다 다르게 받으면서, 객체를 만든 뒤 첫 참조를 확보하는 과정은 한곳에서 관리한다. 다른 언어의 팩터리에서도 같은 기준으로 생성 책임을 모을 수 있다.

## 6. 작업마다 결과는 달라도 완료는 최대 한 번만 알려야 한다 - `OnceCallback`

> 콜백이 받는 값이 달라도 최대 한 번만 실행하도록 한다.

Chromium 소켓은 데이터를 더 기다려야 할 때 읽기 결과를 콜백으로 전달한다. 한 번의 읽기 요청에 같은 완료 알림이 두 번 오면, 받은 데이터의 크기를 두 번 더할 수 있다.

소켓이 읽기 결과를 전달하는 콜백과 값 없이 완료만 알리는 콜백은 함수 타입이 다르다. `OnceCallback`은 결과 타입에 관계없이 최대 한 번 실행한다는 제약을 표현한다.

### ① Chromium 템플릿 원문

`OnceCallback`은 함수 타입을 템플릿 인자로 받는다. 부분 특수화로 반환 타입과 인자 목록을 나누므로, 결과를 전달하는 모양이 다른 콜백에 같은 구현을 적용할 수 있다.

일회용 실행 규칙은 함수 타입이 바뀌어도 같다. 콜백은 복사할 수 없으며, 실행할 때 원래 콜백을 먼저 비운다.

> [!NOTE]
> **보충 · void(int), = delete, Run(...) &&**
>
> `void(int)`는 정수 하나를 받고 값을 반환하지 않는 함수 타입이다. `void()`는 인자도 받지 않는다.
>
> `= delete`는 해당 복사 연산을 막는다. `Run` 뒤의 `&&` 때문에 이름이 있는 변수는 `std::move(callback).Run(...)`처럼 실행 상태를 넘기는 형태로 호출한다.

**OnceCallback이 두 번째 실행을 막는 방법** · [callback.h 73–277행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/functional/callback.h#L73-L277)

```cpp
template <typename R, typename... Args>
class TRIVIAL_ABI OnceCallback<R(Args...)> {
 public:
  using ResultType = R;
  using RunType = R(Args...);
  using PolymorphicInvoke = R (*)(internal::BindStateBase*,
                                  internal::PassingType<Args>...);
  // … 생략 · 빈 콜백을 만드는 생성자 등
  OnceCallback(const OnceCallback&) = delete;  // 복사본을 만들어 양쪽에서 한 번씩 실행하지 못하게 한다.
  OnceCallback& operator=(const OnceCallback&) = delete;
  OnceCallback(OnceCallback&&) noexcept = default;
  OnceCallback& operator=(OnceCallback&&) noexcept = default;
  // … 생략 · 소멸자, 상태 조회, 변환 생성자, 일반 객체에서 Run을 막는 오버로드
  R Run(Args... args) && {
    CHECK(!is_null());
    // 실행 정보는 함수 안으로 옮기고 원래 콜백은 먼저 비운다.
    internal::BindStateHolder holder = std::move(holder_);
    PolymorphicInvoke f =
        reinterpret_cast<PolymorphicInvoke>(holder.polymorphic_invoke());
    return f(holder.bind_state().get(), std::forward<Args>(args)...);
  }
  // … 생략 · 콜백을 연결하는 Then 등
 private:
  internal::BindStateHolder holder_;
};
```

실행 전에 콜백을 비우는 이유는 호출한 함수가 콜백을 보관하던 객체까지 없앨 수 있기 때문이다. 예를 들어 완료 알림을 받은 화면이 곧바로 닫히면, 그 화면의 멤버였던 콜백도 함께 사라질 수 있다. [원문 주석](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/functional/callback.h#L148)에서도 이 점을 설명한다.

> [!NOTE]
> **보충 · std::move와 실제 상태 이동**
>
> `std::move(holder_)`는 실행 상태를 옮겨도 된다고 표시한다. 실제 이동은 지역 변수 `holder`를 생성할 때 일어난다. 원래 콜백이 비워진 뒤에는 지역 변수에 남은 상태로 함수를 실행한다.

### ② Chromium에서 사용하는 방식

**네트워크 코드에서 쓰는 기존 타입 별칭** · [completion_once_callback.h 21–30행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/base/completion_once_callback.h#L21-L30)

```cpp
using CompletionOnceCallback = base::OnceCallback<void(int)>;
using Int64CompletionOnceCallback = base::OnceCallback<void(int64_t)>;
```

기존 네트워크 코드는 `OnceCallback<void(int)>`에 `CompletionOnceCallback`이라는 이름을 붙여 쓴다.

> [!NOTE]
> **보충 · 기존 별칭의 사용 범위**
>
> 새 코드에서는 읽은 양과 오류를 구별할 수 있도록 결과의 의미가 드러나는 타입을 사용한다. [Chromium의 기존 별칭 안내](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/base/completion_once_callback.h#L15)

**네트워크 연결을 통해 데이터를 읽는 함수** · [socket.h 38–40행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/socket/socket.h#L38-L40)

```cpp
  virtual int Read(IOBuffer* buf,
                   int buf_len,
                   CompletionOnceCallback callback) = 0;
```

**HTTP 응답을 해석하는 쪽에서 완료를 알리는 부분** · [http_stream_parser.cc 381–383행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L381-L383)

```cpp
  // 더 기다릴 작업이 없고 통지할 콜백이 있을 때만 진입한다.
  if (result != ERR_IO_PENDING && !callback_.is_null()) {
    std::move(callback_).Run(result);
  }
```

같은 일회용 콜백을 쓰더라도 소켓과 HTTP 파서가 완료를 판단하는 범위는 다르다.

- 소켓은 “이번에 요청한 읽기가 끝났다”고 알린다.
- HTTP 파서는 “필요한 내용을 모두 읽고 해석했다”고 알린다.

> [!NOTE]
> **보충 · 소켓에서 결과를 돌려주는 두 방식**
>
> [소켓의 약속](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/socket/socket.h#L27)을 보면 바로 읽을 수 있을 때는 함수가 곧바로 결과를 돌려준다. 더 기다려야 하면 `ERR_IO_PENDING`을 돌려주고 나중에 콜백으로 알린다. 기다리던 중 연결을 해제하면 콜백이 불리지 않을 수도 있다.

### ③ 왜 이 범위까지 재사용했을까?

알림에 전달할 값이 달라도 중복 실행을 막는 규칙은 같다. `OnceCallback`에 이 규칙을 두면 기능마다 일회용 콜백을 별도로 구현할 필요가 없다.

이미 비운 콜백을 다시 실행하면 `CHECK`에서 중단된다. 호출부는 완료로 판단할 때 콜백을 한 번만 넘겨 실행한다.

- **함께 쓰는 규칙**　복사를 막고 실행할 때 원래 콜백을 먼저 비운다.
- **달라지는 부분**　알릴 때 받는 값과 돌려주는 값의 종류다.
- **기능이 맡을 일**　언제 완료로 판단할지, 무슨 결과를 보낼지 정한다. 정수 하나를 알릴 뿐이라면 기존 `OnceCallback<void(int)>`를 그대로 쓸 수 있다.

### ④ 유사한 상황에서의 활용 방식

**중복 완료가 상태를 두 번 바꾸고, 여러 기능이 같은 실행 횟수 제약을 지켜야 한다면 그 제약을 콜백의 계약에 넣을 가치가 있다.** 완료 함수가 두 번 호출되면 결과를 중복 기록하거나 같은 자원을 두 번 정리할 수 있다. 이런 제약이 타입이나 일회용 래퍼에 드러나면 호출자는 함수 본문을 열어 보지 않고도 허용되는 사용 방식을 알 수 있다.

Chromium은 콜백이 전달하는 값의 타입과 관계없이, 한 번 실행한 콜백을 다시 실행할 수 없도록 구현한다. 결과 타입이 달라져도 이 규칙을 다시 구현할 필요가 없다. 작업의 성공·실패·취소 중 어느 경로가 최종 결과를 확정하는지는 작업의 정책이므로 그 작업을 관리하는 코드에 남긴다. [Chromium의 일회용 콜백 안내](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/docs/callback.md#L515-L523)

## 7. 읽기 결과가 도착하기 전에 호출 대상이 사라질 수 있다 - `BindRepeating`, `WeakPtr`

> 호출할 함수와 약한 포인터를 묶어 두고, 실행 시점에 포인터가 무효라면 호출을 건너뛴다.

HTTP 응답의 헤더가 두 조각으로 나뉘어 오면 Chromium의 파서는 추가 읽기를 요청한다. 기다리는 동안 파서가 사라져도 소켓에 건넨 콜백이 호출될 수 있다.

Chromium은 실행할 멤버 함수와 파서의 약한 포인터를 함께 묶는다. 이 방식이면 콜백 실행 시점에 대상의 유효성을 확인하는 절차를 다른 멤버 함수에도 재사용할 수 있다.

### ① Chromium에서 사용하는 방식

**약한 포인터**(`WeakPtr`)는 객체의 수명을 늘리지 않으면서, 나중에 그 객체에 접근할 수 있는지 확인할 수 있게 한다. 5절의 `scoped_refptr`는 참조를 보유하는 동안 객체를 살아 있게 했다. 여기서는 파서가 먼저 사라져도 되므로 약한 포인터를 사용한다.

**HTTP 파서가 생성자에서 콜백을 만들어 두는 부분** · [http_stream_parser.cc 206–207행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L206-L207)

```cpp
  io_callback_ = base::BindRepeating(&HttpStreamParser::OnIOComplete,
      // 파서의 수명을 연장하지 않는 약한 포인터를 함께 저장한다.
                                     weak_ptr_factory_.GetWeakPtr());
```

이 호출은 `OnIOComplete`와 어느 파서에서 그 함수를 실행할지를 미리 묶는다.

함수에 넘길 정수는 읽기 결과이므로, 실제 읽기가 끝났을 때 소켓이 전달한다.

### ② Chromium 템플릿 원문

**BindRepeating 함수 템플릿 전체** · [bind.h 64–68행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/functional/bind.h#L64-L68)

```cpp
template <typename Functor, typename... Args>
[[nodiscard]] inline auto BindRepeating(Functor&& functor, Args&&... args) {
  return internal::BindHelper<RepeatingCallback>::Bind(
      std::forward<Functor>(functor), std::forward<Args>(args)...);
}  // 여기서 콜백을 만들며 아직 메서드를 실행하지 않는다.
```

`BindRepeating`은 나중에 쓸 콜백을 만든다. **콜백을 만들 때 객체가 있어도 실행할 때는 사라질 수 있으므로**, 약한 포인터는 콜백이 실행되는 시점에 확인한다.

이 실행 전 검사를 콜백 내부에서 공통으로 처리하므로, 화면이나 파서마다 대상이 유효한지 확인하는 코드를 반복해서 작성할 필요가 없다.

> [!NOTE]
> **보충 · 약한 포인터의 유효성을 확인하는 내부 코드**
>
> 이 경로에서는 약한 포인터로 호출 대상의 유효성을 확인한다. `if (!target)`에서 반환하면 아래의 `Traits::Invoke`에는 도달하지 않는다.
>
> **실제로 부르기 직전에 대상을 확인하는 부분** · [bind_internal.h 939–961행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/functional/bind_internal.h#L939-L961)
>
> ```cpp
> template <typename Traits,
>           typename ReturnType,
>           size_t index_target,
>           size_t... index_tail>
> // true는 약한 포인터를 확인해야 하는 경우를 뜻한다.
> struct InvokeHelper<true, Traits, ReturnType, index_target, index_tail...> {
>   template <typename Functor, typename BoundArgsTuple, typename... RunArgs>
>   static inline void MakeItSo(Functor&& functor,
>                               BoundArgsTuple&& bound,
>                               RunArgs&&... args) {
>     static_assert(index_target == 0);
>     const auto& target = Unwrap(std::get<0>(bound));
>     if (!target) {
>       return;  // 약한 포인터가 무효라면 호출을 건너뛴다.
>     }
>     Traits::Invoke(
>         Unwrap(std::forward<Functor>(functor)), target,
>         Unwrap(std::get<index_tail>(std::forward<BoundArgsTuple>(bound)))...,
>         std::forward<RunArgs>(args)...);
>   }
> };
> ```

### ③ 읽을 때마다 콜백을 전달하는 방식

**헤더를 더 읽을 때마다 같은 콜백을 전달하는 부분** · [http_stream_parser.cc 598–599행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L598-L599)

```cpp
  return stream_socket_->Read(read_buf_.get(), read_buf_->RemainingCapacity(),
                              io_callback_);
```

6절에서는 소켓이 일회용 콜백을 받는다고 했다. 그런데 파서는 같은 `io_callback_`을 여러 번 넘긴다. 이 두 가지가 어떻게 동시에 가능할까?

**반복 콜백을 받아 이번 읽기 전용 콜백을 만드는 부분** · [callback.h 102–103행](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/functional/callback.h#L102-L103)

```cpp
  OnceCallback(RepeatingCallback<RunType> other)
      : holder_(std::move(other.holder_)) {}  // 받은 객체의 상태를 일회용 콜백으로 옮긴다.
```

파서는 원래의 반복 콜백을 보관한다. 읽기를 요청할 때마다 복사본으로 일회용 콜백을 만들기 때문에, 한 읽기가 끝난 뒤에도 같은 반복 콜백을 다음 요청에 쓸 수 있다.

두 조각을 모두 기다렸다가 따로 받는 상황에서 소켓과 파서의 알림 횟수를 세어 보자.

| 단계 | 소켓이 읽기를 마친 횟수 | 파서가 헤더 전체의 완료를 알린 횟수 |
| --- | ---: | ---: |
| [첫 읽기를 기다린다](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L344) | 0 | 0 |
| [헤더가 덜 와서 다시 읽는다](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L940) | 1 | 0 |
| [두 번째 조각까지 받아 헤더가 완성된다](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/net/http/http_stream_parser.cc#L376) | 2 | 1 |

첫 번째 조각을 받은 뒤 파서가 사라졌다면, 다음 콜백은 `if (!target)`에서 반환하므로 파서의 메서드를 호출하지 않는다.

### ④ 왜 이 범위까지 재사용했을까?

6절의 질문은 ‘이 콜백을 몇 번까지 실행할 수 있을까?’였다. 7절의 질문은 ‘실행할 때도 호출 대상이 유효할까?’다. 두 질문은 서로 독립적이다. **한 번만 부를 콜백이라도, 대상을 먼저 확인해야 하는 경우가 있다.**

- **함께 쓰는 규칙**　[BindRepeating](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/base/functional/bind.h)으로 함수와 약한 포인터를 묶고, 실행할 때 대상이 없으면 호출을 건너뛴다.
- **달라지는 부분**　호출할 객체와 함수의 종류, 그리고 그 함수가 받을 값이다.
- **HTTP 파서가 맡을 일**　헤더가 끝났는지 확인하고, 더 읽을지 결정한다.

### ⑤ 유사한 상황에서의 활용 방식

**비동기 작업과 결과를 받는 객체의 수명이 다르고, 그 객체가 사라지면 호출을 생략해도 될 때 유효성 검사를 호출 경계에 둘 수 있다.** 결과를 처리하는 메서드마다 대상을 확인하게 하면 새 콜백 하나에 검사를 빠뜨리기 쉽다. 호출을 연결하는 도구가 실행 직전에 검사하면 호출 대상이 달라져도 같은 안전 규칙이 적용된다.

Chromium의 바인딩은 함수와 대상은 바꿔 받되 약한 포인터 검사 절차는 공유한다. 이 검사는 대상에 접근할 수 있는지만 판단한다. 대상이 사라져도 반드시 저장해야 하는 결과는 더 오래 살아 있는 처리 주체가 맡고, 살아 있는 대상에 도착한 이전 요청의 응답은 요청 상태를 아는 코드가 가려낸다. [Chromium의 약한 포인터 바인딩 안내](https://github.com/chromium/chromium/blob/54b14950d9e61fa77de360ff0ee8a57856e54c16/docs/callback.md#L535-L578)

## 그래서 내 코드에도 같은 설계를 적용할까?

비슷한 코드가 생겼을 때는 **한쪽의 규칙이 바뀌면 다른 쪽도 같은 이유로 바뀌어야 하는지**를 본다. 같은 이유로 바뀌는 규칙을 한곳에 두면 수정할 범위가 줄어든다. 반대로 타입이나 기능마다 변경 이유가 다른 판단은 그 맥락에 남겨 두는 편이 각 코드를 읽기 쉽다.

호출하는 사람이 반드시 알아야 할 제약이라면 인터페이스에 드러낼 가치가 있다. Chromium의 사례에서는 값의 용도, 입력 길이, 호출 횟수, 객체 수명 같은 제약을 이름과 타입으로 드러낸다. 템플릿은 타입이 달라져도 그 제약을 적용하는 구현을 공유하는 수단이다.

| 절 | 반복되는 문제 | 공통으로 둘 규칙 | 판단 근거 | 각 코드에 남길 판단 |
| --- | --- | --- | --- | --- |
| 1절 · `StrongAlias` | 표현이 같은 값의 용도를 혼동한다 | 타입으로 값의 용도를 구분한다 | 비밀번호 옵션 두 개는 모두 `bool`로 저장하므로 저장 코드는 공유할 수 있다. 태그가 다르면 순서를 바꾼 호출을 컴파일 단계에서 잡을 수 있다. | 개별 값이 의도에 맞는지 확인한다 |
| 2절 · 바이트 변환 | 입력 길이마다 변환을 따로 구현한다 | 결과 타입에 맞춰 같은 변환을 재사용한다 | 16비트와 32비트 변환은 바이트를 조립하는 순서가 같다. 포트 필드 전체가 정확히 두 바이트여야 한다는 제약은 DNS 파서에만 해당한다. | 입력 형식의 조건과 오류 처리 방식을 정한다 |
| 3절 · 관찰 등록 | 여러 곳에서 등록 해제를 빠뜨리기 쉽다 | 등록 상태와 해제 절차를 함께 관리한다 | 다운로드 항목과 `Graph`는 등록에 쓰는 함수 이름이 달라도 등록을 기억하고 해제하는 절차가 같다. | 대상을 바꾸는 시점과 대상별 등록 함수를 정한다 |
| 4절 · 탭별 상태 | 기능마다 탭 상태를 저장하고 조회하는 코드를 작성한다 | 소유 객체의 수명에 맞춰 저장소를 공유한다 | 음소거 사유는 현재 문서보다 탭의 수명을 따른다. 같은 탭에서 정보의 종류만 달라지면 타입별 키로 생성과 조회를 재사용할 수 있다. | 어떤 정보를 어느 수명에 맞춰 저장하고 언제 갱신할지 정한다 |
| 5절 · 버퍼 생성과 전달 | 구체 타입이 늘어날 때 사용하는 코드도 바뀐다 | 생성 방식의 차이를 생성 쪽에 두고 공통 타입으로 받는다 | 크기로 만든 버퍼와 문자열로 만든 버퍼는 생성 인자가 다르지만, 전송에 필요한 동작은 둘 다 `IOBuffer`로 제공한다. | 구체 타입, 생성 인자, 참조를 넘기는 방식을 정한다 |
| 6절 · `OnceCallback` | 중복 완료가 상태를 두 번 바꾼다 | 실행 횟수 제약을 콜백 타입에 표현한다 | 결과를 전달하는 함수 타입과 관계없이, 한 번 실행한 콜백을 다시 쓸 수 없게 하는 규칙은 같다. | 성공·실패·취소 중 어느 경로에서 완료를 확정할지 정한다 |
| 7절 · `WeakPtr` | 비동기 호출이 대상의 수명보다 늦게 도착한다 | 호출 직전 대상의 유효성 검사를 공유한다 | 파서는 콜백을 등록한 뒤에도 사라질 수 있다. 실행 직전의 유효성 검사는 어떤 메서드를 부르는지와 관계없이 같다. | 대상이 사라져도 결과를 처리해야 하는지 정한다 |
