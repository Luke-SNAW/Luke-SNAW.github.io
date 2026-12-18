---
id: a8bz4eukph5jzrxg8jjkes2
title: '2026'
desc: ''
updated: 1797582119671
created: 1797582116867
---

## TypeScript의 `satisfies`로 가짜 API 응답 검사하기

Playwright의 `route.fulfill({ json })`은 제품 등록 API의 응답 형식을 검사하지 않는다. 그래서 [제품 등록 테스트](../tests/registration-fixtures.ts)에서는 정상 응답 데이터를 만들 때 `satisfies`로 필수 필드와 허용 값을 검사한다.

```ts
type Identity = {
  name: string
  birthday: string
  gender: "여성" | "남성"
}

const a: Identity = { name: "김가상", birthday: "20071117", gender: "여성" }
const b = {
  name: "김가상",
  birthday: "20071117",
  gender: "여성",
} satisfies Identity
```

두 선언 모두 `birthday`를 빠뜨리거나 `gender`에 `'여자'`를 넣으면 타입 오류가 난다. 차이는 **처음에 넣은 `'여성'`을 `'남성'`으로 바꿀 때** 드러난다.

```ts
a.gender = "남성" // 통과
b.gender = "남성" // 타입 오류
```

- `a: Identity`로 선언하면 `a.gender`의 타입은 `'여성' | '남성'`이다. 두 값 중 어느 쪽이든 대입할 수 있다.
- `satisfies Identity`는 객체가 `Identity`에 맞는지 검사하고 추론된 타입을 유지한다. 여기서 `b.gender`의 타입은 `'여성'`이므로 `'남성'`을 대입할 수 없다.

`satisfies`가 모든 속성의 값을 고정하지는 않는다. `b.name`은 `string`으로 추론되므로 다른 이름을 대입할 수 있다.

`satisfies`는 타입 검사 시점에만 적용된다. 예를 들어 `birthday`에 `'잘못된 날짜'`를 넣어도 문자열이므로 통과한다. 실제 서버 응답의 날짜 형식은 실행 중에 별도로 검사해야 한다.

## HTML의 `inert`로 동의서 제출 중 약관과 서명 변경 막기

[제품 등록 동의서](../app/components/registration/ConsentForm.vue#L146)에서는 재인증이나 제출이 진행되는 동안 약관 동의와 전자서명을 잠근다. 사용자가 기다리는 사이에 내용을 바꾸면 화면에 보이는 값과 이미 제출한 값이 달라질 수 있기 때문이다.

전자서명을 그리는 `canvas`는 `disabled`를 지원하지 않는다. 그래서 약관과 서명을 감싸는 `div`에 `inert`를 적용해 두 영역을 함께 잠근다.

```vue
<div :inert="isPending">
  <RegistrationTerms />
  <InputSignature />
</div>
```

`isPending`이 `true`이면 해당 영역은 화면에 그대로 보이지만 클릭하거나 터치로 서명할 수 없다. Tab 키로 포커스를 옮길 수도 없다. `false`가 되면 다시 조작할 수 있다.

`inert`가 적용된 영역은 접근성 트리에서도 제외된다. 스크린 리더 사용자가 들어야 하는 진행 안내는 잠긴 영역 밖에 둔다. [MDN의 inert 설명](https://developer.mozilla.org/ko/docs/Web/HTML/Reference/Global_attributes/inert)

## JavaScript의 `void`로 Promise를 기다리지 않는 의도 나타내기

[제품 인증키 입력 화면](../app/components/registration/verifySN.vue#L69)에서는 미리 받은 인증키가 있으면 화면이 열릴 때 자동으로 확인한다.

```ts
onMounted(() => {
  if (props.serialNumber) void checkSerialNumber()
})
```

`checkSerialNumber()`는 `Promise<void>`를 반환하는 비동기 함수다. 인증키가 유효하면 다음 단계로 이동하도록 알리고, 확인에 실패하면 안내 문구를 설정한다. `onMounted` 콜백에는 확인이 끝난 뒤 할 일이 없어서 **반환된 Promise를 의도적으로 사용하지 않는다는 뜻으로** `void`를 붙였다.

`void` 연산자는 오른쪽 표현식을 실행한 뒤 결과를 버리고 `undefined`를 반환한다. 위 코드에서 `void`를 빼도 인증키 확인은 똑같이 시작되고 콜백은 완료를 기다리지 않는다.

**`void`는 Promise의 거부를 처리하지 않는다.** 예상하지 못한 오류로 Promise가 거부되면 함수 안에서 `try...catch`로 처리하거나 호출할 때 `.catch()`를 붙여야 한다.
