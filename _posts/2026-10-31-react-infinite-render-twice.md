---
title: React 무한 렌더를 두 번 만났다 — 둘 다 "상태를 동기화"하려다 났다
date: 2026-10-31 21:30:00 +09:00
categories: [Frontend, React]
tags: [react, typescript, troubleshooting]
description: 8개월 간격으로 같은 증상을 두 번 만났다. 한 번은 useEffect 의존성과 쿼리 결과 참조, 한 번은 에디터 제어. 그때 쓴 응급 처치와 지금 생각하는 제대로 된 해법.
---

브라우저가 멎고 콘솔에 이게 찍힌다.

```
Warning: Maximum update depth exceeded. This can happen when a component
calls setState inside useEffect, but useEffect either doesn't have a
dependency array, or one of the dependencies changes on every render.
```

또는 프로덕션 빌드에서는 이렇게 나온다.

```
Minified React error #185
```

8개월 간격으로 두 번 만났다. 원인은 달랐는데 **형태는 똑같았다.** 둘 다 **"바깥 데이터를 내 상태로 베껴 넣으려다"** 생긴 루프였다.

## 루프의 구조

먼저 왜 도는지부터. 전형적인 모양이 이렇다.

```
렌더 → useEffect 실행 → setState → 렌더 → useEffect 실행 → setState → ...
```

`useEffect`가 매 렌더마다 실행되고, 그 안에서 상태를 바꾸면 다시 렌더가 돌고, 또 effect가 실행된다. 의존성 배열이 있어도 **그 의존성이 매 렌더마다 새 값이면** 똑같다.

자바스크립트의 객체·배열·함수는 **내용이 같아도 참조가 다르면 다른 값**이다. `useEffect`는 `Object.is`로 비교하므로, 매 렌더마다 새로 만들어지는 객체가 의존성에 있으면 effect는 항상 실행된다.

```ts
const options = { page: 1 }              // 매 렌더마다 새 객체
useEffect(() => { ... }, [options])      // → 매번 실행
```

## 첫 번째 — 쿼리 결과를 폼 상태로 복사했다

점검 결과 입력 화면이었다. 서버에서 받은 행 목록을 편집 가능한 상태로 옮겨 담는 구조.

```tsx
const { data: rows, isLoading, isError } = useInspectionRows(filters)
const [editedRows, setEditedRows] = useState<Row[]>([])

useEffect(() => {
  if (!isLoading && !isError && equipLocation && rows) {
    setEditedRows(
      rows.map((row) => ({
        ...row,
        result: row.result ?? '-',     // DB 가 null 이면 화면 기본값
        remark: row.remark ?? '',
      }))
    )
    setNcrDesc(rows[0]?.ncrDesc ?? '')
    setActDesc(rows[0]?.actDesc ?? '')
  } else {
    setEditedRows([])
    setNcrDesc('')
    setActDesc('')
  }
}, [equipLocation, isLoading, isError, rows])
```

의도는 명확하다. 필터가 바뀌어 새 데이터가 오면 편집 상태를 갈아끼운다.

문제는 `rows`였다. 상황에 따라 **렌더마다 새 참조**가 되고, 그러면 effect가 돌고, `setEditedRows`가 호출되고, 렌더가 돌고, 다시 effect가 돈다. `else` 가지도 똑같다. 데이터가 없으면 **이미 빈 배열인데 또 빈 배열로 setState**한다. `[] !== []`이므로 React는 상태가 바뀌었다고 본다.

### 그때 쓴 처치

```tsx
useEffect(() => {
  if (isLoading || isError) return

  if (rows && rows.length > 0) {
    const next = rows.map((row) => ({
      ...row,
      result: row.result ?? '-',
      remark: row.remark ?? '',
    }))

    // [중요] 현재 상태와 새 데이터의 '내용'이 다를 때만 업데이트
    if (JSON.stringify(editedRows) !== JSON.stringify(next)) {
      setEditedRows(next)
      setNcrDesc(rows[0].ncrDesc ?? '')
      setActDesc(rows[0].actDesc ?? '')
    }
  } else if (editedRows.length > 0) {
    setEditedRows([])
    setNcrDesc('')
    setActDesc('')
  }
}, [rows, isLoading, isError])
```

`JSON.stringify`로 내용을 비교해서 **같으면 setState를 안 한다.** 루프가 끊겼다. `else`도 `editedRows.length > 0`일 때만 비우도록 가드를 뒀다.

### 왜 좋은 해법이 아닌가

이 코드는 **증상을 막지 원인을 없애지 않는다.**

- `JSON.stringify`는 **매 렌더마다 전체 배열을 직렬화**한다. 행이 수백 개면 그 자체가 비용이다
- 키 순서가 다르면 내용이 같아도 다른 문자열이 된다. `undefined`는 아예 빠진다
- 사용자가 편집한 뒤에는 `editedRows`와 `rows`가 당연히 달라서, **그 뒤로는 비교가 항상 "다름"**이다. 서버 데이터가 재검증될 때마다 사용자 입력이 덮일 위험이 남는다
- **의존성 배열에서 `editedRows`를 뺐다.** effect 안에서 읽는데 의존성에 없으니 lint가 경고한다. 넣으면 다시 루프가 돈다

지금 생각하는 제대로 된 접근은 셋이다.

**① 참조를 안정화한다.** 데이터 레이어에서 같은 내용이면 같은 참조를 유지하게 한다. TanStack Query는 기본적으로 구조적 공유(structural sharing)를 해서 내용이 같으면 같은 참조를 돌려준다. 그게 안 먹는다면 `select`가 매번 새 객체를 만들고 있을 가능성이 높다.

```ts
// ❌ select 가 매 렌더마다 새 배열을 만든다 → 참조가 항상 바뀐다
useQuery({ queryKey, queryFn, select: (d) => d.items.map(toRow) })

// ✅ select 함수를 바깥에 두면 참조가 안정된다
const selectRows = (d: ApiData) => d.items.map(toRow)
useQuery({ queryKey, queryFn, select: selectRows })
```

**② 동기화 대신 파생시킨다.** 가장 근본적인 해법이다. 서버 데이터를 상태로 **복사하지 말고**, 사용자가 고친 것만 따로 들고 렌더 시점에 합친다.

```tsx
const { data: rows } = useInspectionRows(filters)
const [edits, setEdits] = useState<Record<string, Partial<Row>>>({})

// effect 없음 — 렌더 중에 계산한다
const displayRows = useMemo(
  () => (rows ?? []).map((row) => ({
    ...row,
    result: row.result ?? '-',
    remark: row.remark ?? '',
    ...edits[row.id],          // 사용자가 고친 값만 덮는다
  })),
  [rows, edits],
)
```

이러면 **effect도 없고 루프도 없다.** 사용자 편집과 서버 데이터가 섞이지도 않는다. 어느 행이 수정됐는지도 `edits`를 보면 바로 안다. "서버 데이터를 상태로 복사하는 effect"를 발견하면 이 모양으로 바꿀 수 있는지 먼저 보는 게 맞다.

**③ 꼭 리셋해야 한다면 `key`로.** 필터가 바뀔 때 입력을 통째로 초기화하는 게 목적이라면, effect 대신 컴포넌트를 갈아끼우는 게 깔끔하다.

```tsx
<InspectionForm key={`${equipCd}-${equipLocation}`} rows={rows} />
```

`key`가 바뀌면 React가 그 컴포넌트를 버리고 새로 만든다. 내부 상태도 같이 초기화된다. effect로 상태를 비우는 코드가 통째로 사라진다.

## 두 번째 — 에디터를 제어하려다 났다

8개월 뒤. 리치 텍스트 에디터(TipTap)를 폼 필드로 감싼 컴포넌트에서 났다. 증상은 **종합 평가를 삭제하는 순간** 프로덕션에서 React error #185.

제어 컴포넌트의 전형적인 모양이었다.

```tsx
const editor = useEditor({
  extensions: [...],
  onUpdate: ({ editor }) => {
    onChange(editor.getHTML())      // 에디터 → 부모
  },
})

useEffect(() => {
  editor?.setEditable(!disabled)    // 부모 → 에디터
}, [disabled, editor])

useEffect(() => {
  if (!editor) return
  if (editor.getHTML() !== value) {
    editor.commands.setContent(value)   // 부모 → 에디터
  }
}, [value, editor])
```

양방향이다. **부모가 에디터를 바꾸고, 에디터는 부모에게 알린다.**

문제는 `setEditable`과 `setContent`가 **`onUpdate`를 발생시킨다**는 것이다.

```
부모가 value 변경
  → setContent 호출
    → onUpdate 발생
      → onChange(에디터 내용) 호출
        → 부모 setState
          → value 변경
            → setContent 호출 → ...
```

삭제 직후에 특히 잘 터졌다. 초안을 비우는 것과 에디터 언마운트가 겹치면서 루프를 탔다.

### 고친 방법

**동기화 중에는 `onUpdate`를 무시**하도록 플래그를 뒀다.

```tsx
/** setEditable/setContent 가 onUpdate 를 내면 부모 setState 와 무한 루프가 된다. */
const isSyncingRef = useRef(false)

const editor = useEditor({
  extensions: [...],
  onUpdate: ({ editor: currentEditor }) => {
    if (isSyncingRef.current) {
      return                          // ← 우리가 건드린 결과는 흘려보낸다
    }
    if (currentEditor.getText().length > maxTextLength) {
      currentEditor.commands.undo()
      return
    }
    onChange(normalize(currentEditor.getHTML()))
  },
})

useEffect(() => {
  if (!editor) return
  const nextEditable = !disabled
  if (editor.isEditable === nextEditable) {
    return                            // ← 이미 같으면 아무것도 안 한다
  }
  isSyncingRef.current = true
  editor.setEditable(nextEditable, false)   // 두 번째 인자: emitUpdate = false
  isSyncingRef.current = false
}, [disabled, editor])

useEffect(() => {
  if (!editor) return
  const incoming = toEditorHtml(value)
  if (normalize(editor.getHTML()) === normalize(incoming)) {
    return                            // ← 내용이 같으면 건드리지 않는다
  }
  isSyncingRef.current = true
  editor.commands.setContent(incoming, { emitUpdate: false })
  isSyncingRef.current = false
}, [value, editor])
```

네 겹으로 막았다.

**① `isSyncingRef`로 출처를 구분한다.** `onUpdate`가 "사용자 입력 때문인지"와 "우리가 프로그램으로 바꿔서인지"를 가른다. `useRef`를 쓴 건 **값이 바뀌어도 리렌더를 안 일으키기** 때문이다. `useState`로 하면 플래그 변경 자체가 렌더를 돌린다.

**② 라이브러리가 주는 `emitUpdate: false`를 쓴다.** TipTap은 `setEditable(editable, emitUpdate)`과 `setContent(content, { emitUpdate })`로 이벤트 발생을 끌 수 있다. 플래그만 믿지 않고 **라이브러리 수준에서도** 막는다. 비슷한 옵션이 있는지 먼저 찾아보는 게 순서다.

**③ 값이 같으면 아무것도 안 한다.** `editor.isEditable === nextEditable`이면 `setEditable`을 호출하지 않는다. 호출 자체를 줄이는 게 가장 확실하다.

**④ 정규화해서 비교한다.** 에디터는 `<p></p>`와 `<p><br></p>`를 오가고, 빈 값을 `''`이나 `<p></p>`로 표현한다. 문자열을 날것으로 비교하면 **내용이 같은데 다르다고 판단**해서 또 루프가 돈다. 정규화 함수를 양쪽에 거는 게 필요했다.

> 제어 컴포넌트로 감쌀 라이브러리를 고를 때는 **"프로그램으로 바꿀 때 변경 이벤트를 끌 수 있는가"**를 확인하자. 없으면 플래그로 막아야 하고, 그러면 엣지 케이스가 계속 나온다.
{: .prompt-tip }

## 두 번의 공통점

원인은 달랐다. 하나는 참조 동일성, 하나는 양방향 바인딩. 그런데 **코드의 모양은 같았다.**

```
바깥 데이터  →  내 상태로 복사  →  내가 바꾸면 바깥에 알림  →  바깥 데이터 변경  →  ...
```

이 구조는 **고리를 끊는 장치가 반드시 필요**하고, 그 장치는 대개 "비교해서 같으면 멈추기"다. 그런데 비교가 정확해야 하고(`JSON.stringify`, HTML 정규화), 비교 비용도 든다. 엣지 케이스가 계속 나온다.

그래서 요즘은 순서를 이렇게 본다.

1. **복사하지 않고 파생시킬 수 있는가?** `useMemo`로 렌더 중에 계산. effect도 루프도 없다
2. **참조를 안정화할 수 있는가?** `select` 함수를 바깥으로, 객체 의존성을 원시값으로 분해
3. **리셋이 목적이면 `key`로 갈아끼울 수 있는가?**
4. 여기까지 안 되면 — **라이브러리가 이벤트를 끌 수 있는가?** (`emitUpdate: false`)
5. 마지막으로 플래그와 비교 가드

첫 번째 사례는 1번으로 풀 수 있었는데 5번으로 풀었다. 급해서였다. 두 번째는 라이브러리를 쓰는 이상 4·5번이 불가피했다.

## 디버깅할 때 쓴 것들

**프로덕션의 minified error는 번호로 찾는다.** `Minified React error #185`는 React 공식 디코더 페이지에서 원문을 볼 수 있다. 번호만 알면 된다.

**개발 모드에서 `Maximum update depth exceeded`가 뜨면 스택을 본다.** 어느 컴포넌트의 어느 effect인지가 대개 거기 찍힌다.

**의존성을 하나씩 로그로 찍어서 무엇이 매번 바뀌는지 본다.** 간단하지만 제일 빠르다.

```tsx
useEffect(() => {
  console.log('[effect] rows ref changed', rows)
}, [rows])
```

**`eslint-plugin-react-hooks`의 경고를 끄지 않는다.** 첫 번째 사례에서 의존성 배열에서 `editedRows`를 뺐는데, lint는 그걸 정확히 지적하고 있었다. 경고를 주석으로 눌러 끄는 순간, **그 코드가 왜 위험한지에 대한 유일한 신호**가 사라진다. 끄는 대신 "왜 뺐는지"를 적거나 구조를 바꿔야 한다.

## 정리

- 무한 렌더는 대개 **`useEffect`에서 `setState`를 하는데 의존성이 매 렌더 바뀔 때** 난다
- 객체·배열·함수는 내용이 같아도 참조가 다르면 다른 값이다
- 제어 컴포넌트에서 **라이브러리를 프로그램으로 조작하면 변경 이벤트가 되돌아온다.** 양방향 고리가 생긴다
- 응급 처치는 비교 가드와 플래그. 동작하지만 비용과 엣지 케이스가 남는다
- 근본 해법은 **복사하지 말고 파생시키는 것.** `useMemo`로 렌더 중에 합치면 effect가 아예 필요 없다
- 리셋이 목적이면 **`key`로 컴포넌트를 갈아끼우는 쪽**이 깔끔하다
- lint 경고를 끄기 전에 왜 경고하는지 읽는다

같은 증상을 8개월 간격으로 두 번 만났다는 게 이 글을 쓴 이유다. 첫 번째 때 "비교해서 끊었다"로 끝내지 않고 **왜 그 구조가 루프를 만드는지**까지 정리해 뒀다면, 두 번째는 훨씬 빨리 끝났을 것 같다.
