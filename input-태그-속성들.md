### **input **
1. 사용자로부터 정보를 입력 받는 태그 
2. 20여가지의 종류가 있으나 가장 많이 사용하는 8가지 정도만 잘 익혀 두면 된다. 
3. html5에서 새롭게 적용되는 속성들은 호환성이 약하기 때문에 각 브라우저에서 제대로 구동이 되지 않는 경우가 많다. 

1) text 

```<input type="text">```
```<input type="text" placeholder="">```
* placeholder: 보여지는 창에 흐릿한 글씨로 작성된다. 

2) password

```<input type="password">```
```<input type="password" placeholder="">```
* ****로 보여진다. 

3) radio: 단일 선택, 둘 중에 하나 선택할 경우 ex) 남 or 녀 

```<input type="radio">```
```<input type="radio" name="gender" value="female" checked="checked" or "abled">남
   <input type="radio" nami="gender" value="male"> 녀```
* checked : 체크가 된 상태로 화면에 보여진다. 

4) checkbox: 다중입력 ex) 한번에 여러가지 선택 
             체크박스는 중복선택을 위한 컨트롤이므로 여러 개의 체크박스로 구성할 수 있다. 
             체크박스는 서로 관련되어 있는 체크박스라는 사실을 브라우저에 알려주기 위해서는 name 속성이 필요하다. checked 속성을
             이용하면 선택된 상태가 된다. 
 
```<input type="checkbox" name="nation" value="korea" checked="checked"> 한국
   <input type="checkbox" name="nation" value="japan"> 일본```

5) file : 본인 사진이나 컨텐츠 내용에 대한 정보를 올릴 때 사용
          속성값은 file로 지정하면 파일 업로드 컨트롤이 만들어진다. 파일 업로드 컨트롤은 로컬 컴퓨터에 있는 파일을 선택하기 위한 
          컨트롤이며 파일명이 입력되는 텍스트 필드와 파일탐색기를 호출하기 위한 버튼으로 구성된다. 
          accept속성을 사용하면 브라우저가 지정된 파일 형식만을 찾을 수 있도록 파일 업로드 컨트롤을 구성할 수도 있다. 

```<input type="file" accept="image/ jpeg">```
 
6) button : 범용버튼 링크가 아닌때 사용, 다양한 용도로 사용되기에 기본 기능은 없으며 기능 실행을 위해서는 자바스크립트와 같은 
            클라이언트 사이드 스크립트가 필요하다. value 속성으로 입력된 텍스트는 버튼 이름이며 이 이름은 실제 버튼 위에 나타난다. 

```<input type="button" value="click me">```

7) reset : 잘 사용하지 않으나 초기화 시킬때 사용

```<input type="reset" value="reset">```

8) required : 필수적으로 요구되는 항목에 사용한다. 작성하지 않으면 다음 작업이 진행되지 않는다. 
              html5에서만 동작 

```<input type="required">```

9) checked : 창에 체크되어 있는 상태로 보여진다. 

10) submit : input에 작성된 내용을 전송할 때 사용하는 버튼과는 다른다. 

```<input type="submit" value="전송">```

11) textarea : text가 한 줄 이라면 textarea는 여러줄을 작성(default 상태에서는 용량제한이 없음)
               maxlength라는 속성값으로 글자 수 제한이 가능 
```<textarea> </textarea>```

12) select : 이메일을 작성할 때 @이하 선택할 때나 전화번호 앞자리를 선택할 때 주로 사용한다. 
 
```<select> 
     <option> </option>
     <option> </option>
   </select>```

 
  