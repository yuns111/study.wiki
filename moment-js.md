자바스크립트에서 문자열을 날짜 포맷으로 손쉽게 바꿀 수 있는 방법으로 moment.js를 써보게 되었다.

moment.js를 통해 다양한 포맷의 날짜 형식을 표현할 수 있었다.

cdn을 이용하거나 혹은 npm install을 통해 moment를 사용해 볼 수 있다.

(moment.js 홈페이지 : https://momentjs.com/)

먼저 moment를 이용하여 현재 시간을 정해진 format대로 표현해보면,

moment().format("yyyy-MM-dd HH:mm");

위와같이 format함수의 매개변수에 날짜 포맷을 명시해준다.


현재시간이 아니라 원하는 날짜를 포맷팅하는 것도 가능하다.

moment("20180201").format("yyyy-MM-dd");

위와같이 파싱될 대상을 넣어주면 된다.


moment는 다양한 포맷 형식을 지원하며, 그 외에도 Date 타입의 여러 연산들을 지원한다.
