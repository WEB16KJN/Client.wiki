<div align="center">
<h3>💖 김서진 💖 남주영 💖 정세연 💖</h3>
</div>


<h1>브랜치 전략</h1>
<a href="https://techblog.woowahan.com/2553/">깃 플로우</a>
+이슈도 빡세게 써봅시다!!!

<h1>코딩 컨벤션</h1>

## 컴포넌트 선언

최상위는 function ~

아래 함수는 const ~

```jsx
function Component() {
  
  const handleaaaa = () => {
    
  }
  
}
```



## 핸들러 함수

기능 기준으로 쓰되 (`modalOpen` 등),

정말 이 함수가 하는 일이 특정 이벤트 전용이라면 `handle[이벤트당한요소][이벤트]` (`handleInputChange` 등)



## 컴포넌트 이름

1. `buttonSearch`

2. `searchButton` ✅

3. `btnSearch`

4. `searchBtn`



### style 붙인 거

스타일만을 위해서 만든 컴포넌트는 styled를 붙이자

❌  `StyledDiv`

`StyledTitle`

`StyledWrapper`

`StyledImage`



## export , import

export한 친구의 이름 바꿔서 쓰지 말기!

안 그래도 되도록 변수/함수 이름은 자세하게 쓰기

<h1>역할 분담</h1>

### 공통 - 헤더, 푸터

미정

### 메인 페이지

**정세연**

### 1:1 문의 페이지

(1) 공통

- 상단 헤더 (프로필 및 문의 일정) - **남주영**

- 왼쪽 네비게이션 바 - **김서진**

(2) 글 목록

**김서진**

(3) 글 쓰기

**남주영**
