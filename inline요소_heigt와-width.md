height 요소의 **높이를 설정할 때 사용**한다. 인라인 요소 tr_table row, thead, tfoot, tbody를 제외하고 모든 요소에 적용 가능 
height는 **content의 영역의 높이만을 의미**하므로 margin, padding, border를 포함하지 않는다. 
min-height와 max-height는 height속성을 무시한다.(즉, height와 min-height 속성이 동시에 설정될 경우 min-height 값이 적용된다.)

auto_기본값, 브라우저가 높이를 계산함. 요소에 아무설정을 하지 않으면 auto값이 적용된다. 
길이값_em, px, in 등의 단위 사용
%_포함되어 있는 블록에 비례한 높이(ex_부모 요소가 300px일 때 높이가 50%라면 150px)
부모요소에 높이값을 따로 명시하지 않으면 auto값이 적용되는데 
그 안의 내용(자식요소)의 높이만큼 커진다. 내용이 아무 높이가 없다면 부모도 높이를 지니지 않음. 

height값을 100% 주더라도 길게 직선으로만 보일 경우가 있는데 이런 것은 기본적으로 컨텐츠 영역의 높이만을 의미하기 때문에 
컨텐츠가 없다면 높이가 나오지 않는다. 
또한 컨텐츠가 없더라도 높이가 나오게 하기 위해서는 html과 body 값을 설정해주면 가능하다. 
``` /*html{height:100%}
           body{height:100%}*/``` 값을 설정해줘야 한다. 

```.box{width:200px; border: 1px #F00 solid;}```
``` <div class="box">
     aslaghlaghalhggagfahadhfadhad;hadfhhkalhajklahjflahladhfal
    </div>```
    띄어쓰기를 하지 않으면 한 단어로 인식을 하기 때문에 box 외부로 나가게 된다. 

```.box{width:200px; border: 1px #F00 solid;}```
``` <div class="box">
      agahaha ahahaha ahahah ahahahahafah hahfahah ahafha ahafhah
    </div>```
    띄어쓰기를 하게 되면 박스안에 들어가게 된다. 

```.box1{height:auto; border: 1px #F00 solid;}```
``` <div class="box1">
    <!-- height에 auto가 주어지면 height의 default 값은 0이기 때문에 긴 직선으로 보여진다 -->
            box <br>
            box <br>
            box <br>
            box <br>
            box <br>
    </div>```  
    컨텐츠의 값에 따라 height의 영역이 변경된다. 
```.box1{height:auto; border: 1px #F00 solid;}```
``` <div class="box1">
    <!-- height에 auto가 주어지면 height의 default 값은 0이기 때문에 긴 직선으로 보여진다 -->
            box <br>
            box <br>
    </div>```


