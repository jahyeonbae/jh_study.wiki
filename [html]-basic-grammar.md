태그
1. 각 요소는 제대로 중첩되어야 한다. 
2. 요소 및 속성이름은 소문자여야 한다. 
3. 요소는 항상 닫아야 한다. 
**html에서 들여쓰기는 종속관계를 나타내준다. **
**들여쓰기를 사용하여 구분을 해야 오류가 발생했을때 수정이 쉽다. **

html구조
head 태그가 가지고 있는 정보 
body 보여지는 부분 

**```<p></p>```태그**
문단 나누기

**br태그**
줄 바꾸기

p태그와 br태그의 차이는 의미적인 grouping의 차이임. 
p태그는 전체적인 group라면 <br>은 group이라는 개념이 없음 


**list요소 **
**ul(unorder list, 메뉴) 태그**
  - li(list item) 태그 라는 구성요소를 가진다
  - rule: ul과 li 사이에는 어떤 태그도 들어갈 수가 없다. 

** ol(order list, 실시간 검색어, 라면 끓이는 방법) 태그**
  - li(list item) 태그 라는 구성요소를 가진다 
** dl(definition list, 정의를 내릴 경우) 태그 **
  - 반드시 <dt_difinition title>과 <dd_definition define>을 포함한다. 

```<pre><code><dl>
    <dt>라떼</dt>
    <dd>커피에 우유를 넣은 차</dd>
    <dd>커피에 우유를 넣은 차</dd>
    <dd>커피에 우유를 넣은 차</dd>
    <dt>라떼</dt>
      <li>아메리카노
      <!-- <h5> coffee </h5> -->
        <ol>
          <li>커피</li>
          <li>물</li>
        </ol>
      </li>
    <dd>커피에 우유를 넣은 차</dd>
    <dt>라떼</dt>
    <dd>커피에 우유를 넣은 차</dd>
  </dl>
</code></pre>
```

