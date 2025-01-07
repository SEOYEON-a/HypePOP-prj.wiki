## Mapping 안됨
#### 1. 문제 발생
mapping이 계속 안돼서 test할 때 에러가 났었다.

<br>

#### 2. 문제 해결
jsp에서 만든 input의 name명과 popStoreVO, pCatVO,
pImgVO의 필드명이 일치하지 않았기 때문이었다

초반에도 헷갈렸는데 input의 id명과 일치해야되는 줄 알고
반대로 mapping명을 일치시키고 있으니 당연히 set,get할 때 vo에 있는 
필드와 맞는 값을 가져올 때 name을 보고 일치하는 값을 가져오는데 
그걸 못찾으니 에러가 날 수 밖에... 

input에 id를 설정해 놓은 것은 js에서 함수나, 어떤 이벤트 등 코드를 짤 때 
선택하기 위한 단순 이름일 뿐이다!!