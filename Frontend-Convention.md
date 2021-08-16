## 1. Code Convention

### 모듈

- export default 는 맨 아래서 수행한다.
- 단순 export 는 선언과 동시에 수행한다.
- 동일한 도메인으로 묶이는 여러개의 모듈은 해당 모듈 폴더의 index.ts 를 통해 import 해야 한다.

### 정적 파일 import

- .png, .jpg 와 같은 일반 이미지는 src 링크만을 import 해서 image 태그에 붙여서 사용한다.
    - 불가피한 경우를 제외하고는 .jpg 가 아닌 .png 이미지를 사용하길 권장한다.
- svg 는 웹팩 svgr 플러그인을 활용하여 생성된 svg 리액트 컴포넌트만을 사용한다.
- 

### CSS

- 크기 단위
    - px
        - border-radius
        - border-width
        - box-shadow
    - rem
        - font-size
        - width
        - height
        - padding
        - margin
        - grid-gap

### 비동기 요청

- 비동기 요청은 fetch 가 아닌 axios 만을 활용한다.
- 개발이 완료되지 않은 API 요청은 MSW 를 이용하여 mocking 한다.
    - 개발이 완료된 API 는 이슈 트래킹을 위해 mocking 하지 않고 실제 API 를 사용한다.
    - mocking 하지 않을 API 에 관한 handler 들은 적용을 해제하되, handler 자체는 테스트를 위해 남겨둔다.
- 비동기 요청에 대한 예외 처리는 해당 요청을 사용하는 컴포넌트 상에서 수행한다.
- API 요청은 해당 요청에 대한 응답 값을 반환하는 모듈 함수를 만들어서 수행한다.
    - 해당 모듈 함수에서 예외 케이스에 대한 validation 과 throw 를 수행한다.
- 비동기 요청 데이터의 조회, 수정, 삭제는 모두 react-query 를 기반으로 수행한다.
    - 특히 데이터를 변경하는 요청을 보낼 때 react-query 의 Mutation 기능을 활용한다.
- 데이터를 변경하는 비동기 요청(Mutation)의 예외 처리는 mutate 메서드의 onSuccess, onFailed 조건을 걸어주는 것이 아니라 useMutation 의 반환값 중 하나인 mutateAsync 메서드를 통해 일반적인 try & catch 문으로 수행한다.

### 타이핑(Typing)

- Any out!!
    - ???: 애니는 스마트폰으로 봐라
- 전역 Typing 은 불가피한 경우를 제외하고는 지양하고, 항상 상의 후에 적용한다.
- react 관련 타입 사용시
    - React.타입명

        ex) React.ChangeEventHandler

- 여러 파일에서 자주 사용되는 타입에 대한 선언은 '@types' 폴더 안의 파일에서만 수행한다.
- 함수 typing 에서 리턴값에 대한 typing 은 되도록 타입스크립트의 추론에 의지한다.
- 한번이 아닌 여러번 쓰이는 type 은 따로 '@types' 폴더 안의 ts 파일 내에서 정의하고 이를 import 하여 사용한다.
- 특정 객체의 속성을 매개변수로 받는 경우 혹은 일반 변수에 담는 경우, 해당 변수의 타입은 특정 객체의 타입 속성으로 지정한다.

### 상수화

- 모든 숫자, 문자열은 그대로 사용하는 것을 지양하고 constants/ 폴더에 도메인 별로 파일과 객체를 만들어 export 후, 그것을 import 해서 사용하는 것을 지향한다
    - 단순히 문자열, 숫자, boolean 등과 같은 원시값 뿐만 아니라 매개변수를 받아서 특정한 문자열, 숫자 등을 리턴하는 메서드 또한 이곳에 넣을 수 있다.
- Error 를 throw 하는 경우도 에러 메세지는 상수화해야 한다.

- Z-Index

    ```tsx
    <수정 전>
    backdrop default - under_root
    header - root 
    modal - middle
    message modal - highest

    <수정 후>
    backdrop default - under_root
    tabIndicator - lower
    header - low
    modal - middle
    snackbar- high
    message modal - highest

    const Z_INDEX = {
    	HIGHEST: 1200,
      HIGH: 900,
      MIDDLE: 600,
      LOW: 300,
      ROOT: 0,
      UNDER_ROOT: -1,
    };
    ```

### Context 관리

context와 context provider를 한 모듈에서 관리

```tsx
const SomeContext = createContext<SomeValueType>(defaultValue)

export SomeContextProvider = ({ children }: HTMLElement) => {
	// state logics

	return (
		<SomeContext.Provider value={someValue}>{children}</SomeContext.Provider>
	);
};

export default SomeContext;
```

### 디렉터리 구조

#### components/

- @shared/
    - 다른 컴포넌트에서 사용될 domain free 컴포넌트
- @layout/
    - 어플리케이션에 페이지와 상관없이 들어갈 컴포넌트
- @styled/
    - 다른 스타일드 컴포넌트에서 상속해서 사용할 수 있는 유틸 스타일드 컴포넌트
- 컴포넌트 이름/
    - 컴포넌트.tsx
    - 컴포넌트.style.tsx
    - 컴포넌트.stories.tsx

#### pages/

- 페이지.tsx

#### constants/

- 상수 카테고리.tsx

#### contexts/

- context.tsx

#### services/

#### hooks/

- layout/
    - 특정 domain 과 연관 없이 오직 layout 을 위한 컴포넌트에 사용되는 hook.tsx
- use훅.ts

#### queries/

- 리액트 쿼리 hook.ts

#### request/

- request.ts

#### utils/

- 유틸 함수 카테고리.ts

#### src/

- App.tsx
- App.style.tsx
    - theme 객체
    - GlobalStyle

#### types/

- 타입 카테고리.ts

#### mocks/

- 핸들러 메서드를 모아놓는 handler.ts
- 핸들러를 바탕으로 worker 를 생성하는 browser.ts
- 생성된 worker 를 등록하는 index.ts

### 네이밍 컨벤션

#### API 요청 함수

```tsx
request + rest + resource

rest {

	get => get
	
	post => add
	
	put => set
	
	patch => update
	
	delete => delete
	
}

**EX) requestGetProfile**
```

<br>

## 2. Tech Stack

### 2.1. Language

* TypeScript

### 2.2. Framework

* React

### 2.3. Styling

* Styled Component
* SASS
* Emotion

### 2.4. State Management

* React Query
  * 요청 로딩 상태, 요청 데이터, 에러 여부, status, 에러 데이터 등, 직접 구현해야하는 상태 로직을 리액트 쿼리를 통해 더 생산적으로 구현하기 위해서
  * 세밀한 비동기 데이터 캐싱 전략을 적용하는데 도움을 받기 위해서
* Recoil
  * Redux와의 비교
    * Redux가 강제가 하는 형식을 지켜주기 위해서 발생하는 비용이 큼
    * 비동기 로직을 관리하기 위해서 적용해야 하는 외부 라이브러리 or 직접 작성해야 하는 코드 때문에 프로젝트의 복잡성이 커짐

### 2.5. Bundling

* Webpack (w/o CRA)

### 2.6. Test

* E2E Cypress (feat. Testing Library)

### 2.7. ETC

* Story Book
