# SecureAuth

금융 앱에서 자주 쓰이는 **보안 키패드**와 **휴대폰 본인인증** 화면을 구현한 개인 연습용 Android 프로젝트입니다.

## 주요 기능

### 1. 보안 키패드 (PIN 입력)
- 숫자 배열이 매번 무작위로 섞이는 커스텀 키패드 (`ShuffleNumberKeyboard`)
- 6자리 PIN 입력 및 검증
  - 같은 숫자 3자리 이상 반복 금지 (예: `111`)
  - 연속된 숫자 3자리 금지 (예: `123`)
- `ViewModel` + `LiveData` + DataBinding으로 입력 상태 관리

### 2. 휴대폰 본인인증
- 이름 → 생년월일 → 성별 → 통신사 → 전화번호 순으로 입력 필드가 단계적으로 노출되는 폼
- 정규 표현식 기반 입력값 검증 및 `TextInputLayout` 에러 표시
- 3분 입력 제한 타이머 (`CountDownTimer`)
- SMS Retriever API를 이용한 인증번호 자동 입력 (SMS 읽기 권한 불필요)

> 인증번호 발송/검증 서버는 포함되어 있지 않습니다. 클라이언트 UI와 SMS 자동 입력 흐름만 구현했습니다.

## 기술 스택
- Kotlin, Android SDK (minSdk 28 / targetSdk 33)
- [DataBinding](https://developer.android.com/topic/libraries/data-binding) / [BindingAdapter](https://developer.android.com/topic/libraries/data-binding/binding-adapters)
- [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel), [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)
- [GridLayout](https://developer.android.com/reference/android/widget/GridLayout)
- [TextInputLayout](https://developer.android.com/reference/com/google/android/material/textfield/TextInputLayout), Material Chip
- [CountDownTimer](https://developer.android.com/reference/android/os/CountDownTimer)
- [SMS Retriever API](https://developers.google.com/identity/sms-retriever/overview)

## SMS 자동 입력 테스트
1. 앱 실행 시 Logcat의 `hash` 태그에 출력되는 11자리 앱 해시를 확인합니다.
2. 인증번호 입력 화면에서 에뮬레이터 **Extended Controls → Phone → SMS message**로 아래 형식의 문자를 보냅니다 (한 줄).

```
<#> [Sample] 인증번호 [123456] 입니다. <앱 해시>
```

## 실행 환경
- Android Studio, Gradle JDK 17
- Android Gradle Plugin 7.3.1 / Gradle 7.4
