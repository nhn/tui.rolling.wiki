### 컴포넌트 필요 파일들을 로드
```html
...
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-calendar.js"></script>
...
```

### 서비스페이지에서 롤링 생성 코드를 작성

* 아래와 같은 옵션값이 적용 가능하다.

   * options : 롤링에 사용되는 옵션값 모음
   * element : 루트 엘리먼트 혹은 엘리먼트 아이디 값
   * isVariable : 가변성이 있는 데이터 인지여부. (기본값은 false)
   * isCircular : 순환하는 롤링인지 여부.
   * isAuto : 자동롤링 할 것인지 여부(기본값 false)
   * delayTime : 자동롤링 간격(기본값 3초)
   * direction : 패널 이동방향(기본값은 horizontal)
   * duration : 패널의 이동속도
   * initNum : 초기 이동페이지
   * motion : 패널 이동효과(기본값은 noeffect)
   * unit : 롤링을 하는 단위를 설정한다
   * flow : 롤링의 방향을 결정한다. (좌에서 우로, 우에서 좌로이 이동중에 선택, 기본값 next)
   * wrapperTag : 패널의 래퍼에 사용되는 태그, .으로 클래스 연결(기본값 ul)
   * panelTag : 패널에 사용되는 태그, .으로 클래스를 연결(기본값 li)
   * data : 롤링 데이터값

```html
<div id="rolling" class="rolling">
    <ul>
         <li class="panel"></li>
    </ul>
</div>
```

```javascript
// HTML 데이터
    var htmlData = [
        '<span>첫번째판 1</span><span>첫번째판 2</span><span>첫번째판 3</span><span>첫번째판 4</span><span>첫번째판 5</span>',
        '<span>두번째판 1</span><span>두번째판 2</span><span>두번째판 3</span><span>두번째판 4</span><span>두번째판 5</span>',
        '<span>세번째판 1</span><span>세번째판 2</span><span>세번째판 3</span><span>세번째판 4</span><span>세번째판 5</span>',
        '<span>네번째판 1</span><span>네번째판 2</span><span>네번째판 3</span><span>네번째판 4</span><span>네번째판 5</span>',
        '<span>다섯번째판 1</span><span>다섯번째판 2</span><span>다섯번째판 3</span><span>다섯번째판 4</span><span>다섯번째판 5</span>',
        '<span>여섯번째판 1</span><span>여섯번째판 2</span><span>여섯번째판 3</span><span>여섯번째판 4</span><span>여섯번째판 5</span>'
    ];
// 생성
    var rolling1 = new tui.component.Rolling({
        element: document.getElementById('rolling'),
        direction: 'horizontal',
        isVariable: false,
        duration: 400,
        motion:'linear',
        isAuto: true,
        initNum: 3,
        isCircular: false
    }, htmlData);

```

* 위와 같은 값을 적용하면 3개의 값이 생성되며, 3번 값을 기본으로 보여준다.

### 롤링 제어

* 아래와 같은 코드를 추가하여 롤링을 제어할수 있다.

```html
<div class="btn-group" id="control">
    <button class="stop">멈춤</button>
    <button class="play">롤링</button>
</div>
<div class="btn-group" id="control2">
     <button class="left">전</button>
     <button class="right">후</button>
</div>
```

```javascript
// 이벤트 등록
    var control = document.getElementById('control');
    control.onclick = function(e) {
        var e = e || window.event,
                target = e.target || e.srcElement,
                value;
        if (target.tagName.toLowerCase() !== 'button') {
            return;
        }
        className = target.className;
        if (className.indexOf('stop') > -1) {
            rolling1.stop();
        } else {
            rolling1.auto();
        }
    };
    var control = document.getElementById('control2');
    control.onclick = function(e) {
        var e = e || window.event,
                target = e.target || e.srcElement,
                value;
        if (target.tagName.toLowerCase() !== 'button') {
            return;
        }
        className = target.className;
        if (className.indexOf('left') > -1) {
            rolling1.roll(null, 'prev');
        } else if (className.indexOf('right') > -1) {
            rolling1.roll(null, 'next');
        }
    };
```

* 위와같이 이벤트를 등록한 버튼들을 사용하여 롤링을 제어할 수 있다.

### 사용자이벤트를 추가

* 롤링이 동작하기 전과 후에 사용자 이벤트를 등록할 수있다.
```javascript
// !선행작업 : 상태를 보여줄 statusElement 를 하나 추가한다.

var statusElement = document.getElementById('status');
roll.on('beforeMove', function() {
    statusElement.style.backgroundColor = 'yellow';
    statusElement.innerHTML = '상태 : 무브';
});
roll.on('afterMove', function() {
    statusElement.style.backgroundColor = 'green';
    statusElement.innerHTML = '상태 : 무브끝';
});
```

* 위와같이 적용하면 롤링이 시작되기 직전에 추가된 앨리먼트의 내용이 '상태 : 무프'로 변경된다.
* 롤링이 종료되면 추가된 엘리먼트 내용이 '상태 : 무브끝'으로 변경된다.

### 적용시 주의사항
* isVariable이 true일 경우는 isCircular속성은 무시된다.