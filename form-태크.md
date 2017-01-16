### **form 태그**
폼요소는 블록 레벨 요소로서 문서 전체를 폼으로 지정하거나 한 문서 내에 여러 개의 폼을 지정할 수도 있다. 

1) action속성을 갖는다.: action이 걸려 있는 페이지로 이동  
2) method 속성을 갖는다.: get(모든 정보가 공개) or post(정보 보안)으로 입력 

```<form action="http://www.example.com/form.html/" method="post">```

3) name: 스트립트에서 폼을 참조할 때 필요하다. 

### **fieldset 요소** 
form 내에서 관련 컨트롤을 하나의 그룹으로 묶은 것을 말한다. 

1) form을 효과적으로 계층화할 수 있다. 

2) legend요소를 함께 사용해야 한다. 

form 속성은 해당 fieldset 요소가 속해 있는 form을 지정한다. 이 속성을 지정하면 특정 form과 fieldset요소의 관계를 
명시적으로 연결할 수 있다. 이렇게 연결하면 브라우저는 두 요소 사이의 상호작용이 좀 더 쉽게 이루저일 수 있도록 도울 수 있으며 
fieldset 요소가 form요소 밖에 있더라도 둘 사이의 관계를 유지할 수 있다. 특히 하나의 fieldset 요소가 복수의 form요소와의 관계를 
맺어야 할 때 효과적인 속성이다. 

```<form id="user">
   </form>
   <p> The fieldset below is outside the form element, but still part of the form</p>
   <fieldset form="uset">
    <legend> 법인등록 </legend>
   </fieldset>```
 

### **legend 요소 **
fieldset요소의 제목을 표시한다. fieldset요소를 이용하여 여러 개의 컨트롤을 묶었으면 이 묶음이 어떤 성격 또는 용도인지 
알려줄 필요가 있으며 이때 legend요소를 사용한다. 

```<form>
     <fieldset>
      <legend> 개인정보 </legend>
      <label> 이름: <input type="text"></label><br>
      <label> 주소: <input type="text"></label><br>
     </fiedlset>
   </form>```