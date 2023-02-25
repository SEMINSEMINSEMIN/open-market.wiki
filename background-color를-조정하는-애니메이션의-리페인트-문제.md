# 문제 상황
![chrome-capture-2023-1-25](https://user-images.githubusercontent.com/104843477/221353662-ab663285-7b7c-4b45-aa3c-a415ba79e71d.gif)

위와 같은 로딩 인디케이터를 구현하고자 했습니다. HTML을 아래와 같은 구조로 짠 뒤, 각각의 작은 원에 background-color를 바꾸는 애니메이션을 적용했습니다. [📎 해당 코드 링크](https://github.com/SEMINSEMINSEMIN/open-market/commit/8576cbffea1329d563e26e6dbf5636e783a1b744)
```html
<div id="floatingCirclesG">
	<div class="f_circleG" id="frotateG_01"></div>
	<div class="f_circleG" id="frotateG_02"></div>
	<div class="f_circleG" id="frotateG_03"></div>
	<div class="f_circleG" id="frotateG_04"></div>
	<div class="f_circleG" id="frotateG_05"></div>
	<div class="f_circleG" id="frotateG_06"></div>
	<div class="f_circleG" id="frotateG_07"></div>
	<div class="f_circleG" id="frotateG_08"></div>
</div>
```
그런데 Lighthouse로 성능 평가를 해보니 합성 작업을 거치치 않은 애니메이션으로 인해 성능이 낮아졌다는 것을 알았습니다.
# 문제 원인
background-color를 바꾸면 리페인트가 일어나기 때문에, 웹페이지의 성능이 저하된다는 것을 알았습니다.
# 해결
> [📎 참고 사이트](https://openclassrooms.com/en/courses/5625816-create-modern-css-animations/5995831-create-more-peformant-color-animations-using-the-css-opacity-property)

background-color를 바꾸는 대신, opacity를 조정하는 접근 방법을 사용했습니다. opacity란 요소의 불투명도로, 0과 1 사이의 값을 가지며 0에 가까울 수록 투명합니다. opaicty를 변경하면 리페인트가 발생하지 않습니다.

우선 각각의 원의 HTML 구조를 다음과 같이 작성합니다. div.f_circleG 내 div.f_circleBg를 넣은 이유는 각각의 원에 레이어를 두 개 만들기 위함입니다. div.f_circleG는 background-color를 흰색으로 가지고 있는 레이어입니다. div.f_circleBg는 background-color를 초록색으로 가지고 있는 레이어이며, 이 요소에 opacity를 조정하는 애니메이션을 걸 것입니다.
```html
<div class="f_circleG" id="frotateG_01">
    <div class="f_circleBg" id="circleBg_01"></div>
</div>
```
그리고 css를 아래와 같이 적용합니다. [📎 더 자세히 코드 보기](https://github.com/SEMINSEMINSEMIN/open-market/commit/c3bfbb1284b0ce358caecf3a8a3374ea2610e160)
```css
.f_circleG{
    position: absolute;
    background-color: rgba(240,240,240,0.85);
    opacity: 1;
    z-index: -1;
    height: 22px;
    width: 22px;
    border-radius: 11px;
}

.f_circleBg {
    position: absolute;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    background-color: rgb(33, 191, 72);
    opacity: 0;
    z-index: 1;
    border-radius: 11px;
    animation-name: f_fadeG;
    animation-duration: 1.2s;
    animation-iteration-count: infinite;
    animation-direction: normal;
}

@keyframes f_fadeG{
    0%{
        opacity: 1;
    }

    100%{
        opacity: 0;
    }
}
```