[issue#6](https://github.com/SEMINSEMINSEMIN/open-market/issues/6)을 해결하는 과정에서, 제품 상세 페이지의 URL 구조를 "/item/:id" 구조로 하기로 했습니다. 그런데 브라우저 주소창에 직접 "localhost:포트번호/item/:id" 을 입력하거나 그 주소인 상태에서 새로고침을 하면 번들링한 결과물이 제대로 불러와지지 않는 문제가 있었습니다.

<div style="text-align : center;">
<img width="500" alt="스크린샷 2023-02-22 오후 7 24 31" src="https://user-images.githubusercontent.com/104843477/220592872-92df6519-bc96-48ca-aec6-830ef6fd5cbe.png">
</div>