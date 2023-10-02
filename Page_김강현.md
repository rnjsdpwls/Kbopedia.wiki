# React JS 강좌 기초

1강~8강까지는 기존에 알고 있던 내용

9강 map() 함수

'BrowserRouter' 의 헤더 부분은 모든 페이지에 공통으로 노출되게 만들 수 있음.

<img width="287" alt="image" src="https://github.com/rnjsdpwls/Testgit23/assets/115526953/0f286d45-8f66-4ec7-a827-70ec4d6307ce">

react-router-dom 패키지 내부의 Switch 라이브러리가 v6 이후부터는 Routes 로 변경됨.
이에 따라 component 도 element 로 변경됨.

useEffect 에서는 의존성 배열을 통해 필요한 함수만을 호출해야 함. ( 매개변수 값에 빈 배열을 전달하면 렌더링 직후 1회만 적용됨.)

useEffect, fetch 를 활용한 커스텀 훅을 만들 수 있음.

JSON.stringify() 를 통해 json 데이터를 받아올 수 있음.

react-router 패키지 내부의 useHistory 라이브러리가 v6 이후부터는 useNavigate 로 변경됨. => history.push(), history.goBack() 등이 navigate() 로 변경됨. 