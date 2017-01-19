height 요소의 높이를 설정할 때 사용한다. 인라인 요소 tr_table row, thead, tfoot, tbody를 제외하고 모든 요소에 적용 가능 
height는 content의 영역의 높이만을 의미하므로 margin, padding, border를 포함하지 않는다. 
min-height와 max-height는 height속성을 무시한다.(즉, height와 min-height 속성이 동시에 설정될 경우 min-height 값이 적용된다.)

auto_기본값, 브라우저가 높이를 계산함. 요소에 아무설정을 하지 않으면 auto값이 적용된다. 
길이값_em, px, in 등의 단위 사용
%_포함되어 있는 블록에 비례한 높이(ex_부모 요소가 300px일 때 높이가 50%라면 150px)
부모요소에 높이값을 따로 명시하지 않으면 auto값이 적용되는데 
그 안의 내용(자식요소)의 높이만큼 커진다. 내용이 아무 높이가 없다면 부모도 높이를 지니지 않음. 
