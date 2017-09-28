## 개요
웹 개발시 동적으로 데이터를 추가해주어야할때 나는 지금까지 문자열 html을 만들어주어서 append 시키는 방법을 사용해왔다.

하지만 그렇게 문자열로 계속 코드를 생성하게 된다면 자바스크립트 가독성도 떨어지고, 제대로 태그를 만들어줬는지도 헷갈릴때가 많다.

그래서 Handlebars.js 라이브러리를 사용해보았다.

## 사용법
먼저 http://handlebarsjs.com/ 에서 js파일을 다운로드 해주고 jsp 파일에서 스크립트 경로 설정을 해준다.

ex) <script src="/js/handlebars.js"></script>

그 다음 반복적으로 덧붙여야 하거나 생성해야 할 태그들의 템플릿을 만들어준다.

ex) 
`<script id="template" type="text/x-handlebars-template">

    {{#each .}}

    <tr>

        <td>{{id}}</td>

        <td>{{name}}</td>

        <td>{{birth}}</td>

    </tr>

    {{/each}}

</script>`

두개의 중괄호 사이에 내가 넣고자 하는 변수 명을 적어두면 된다.

#each . 이라고 명시해준다면 데이터 배열의 크기만큼 반복하게된다.

이제 템플릿을 사용하는 스크립트 코드를 보자.

`var source= $("#template").html();

  var template= Handlebars.compile(source);

  $("#tableBody").html(template(data));`

위에서 명시해준 템플릿 코드의 html만 가져와서 컴파일을 시켜준다.

컴파일 시킨 템플릿 안에 바인딩 시켜줄 데이터를 넣어주고 상황에 따라 .append() 혹은 .html()로 코드를 생성해주면 된다.

핸들바에는 데이터를 접근할 수 있는 다양한 방법이 있다. 필요하다면 찾아보고 상황에 맞게 사용하면 될 것 같다.