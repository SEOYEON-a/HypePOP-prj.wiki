## json 데이터 camelCase 적용 안됨
#### 1. 문제 발생
버튼 클릭 시 리스트를 출력하는 코드 작성 중
출력했을때 날짜만 출력되고 나머지는 undefined가 떴다.

![문제 발생 -1](https://github.com/user-attachments/assets/72fa1713-d4b1-4766-aabc-02601f57b651)
![문제 발생 -2](https://github.com/user-attachments/assets/64a01e1c-ea5f-46fb-aa41-4dd2957fceff)

<br>

#### 2. 문제 해결
json의 데이터는 camelCase가 적용이 되지 않아서 
계속 VO랑 매칭이 안됐던 것이었다...

나는 erd 테이블 명세서를 보고 vo와 service, serviceimpl, mapper, xml까지
쭉 짰는데 erd 테이블에는 camelCase가 적용되어있었고, 
테이블을 생성하지 않았던 나는 oracle에서 select 했을때의 필드명만
봤기 때문에 전부다 대문자로 적힌 필드명을 보고 camelCase가 되었겠거니 하고 개발했는데 
계속 undefined가 떠서 결국 json 데이터를 받아올 때 then()에서 
콘솔을 출력해서 개발자도구에서 확인해 본 결과
내가 스프링의 파일들에서 작성한 gNo, gPrice... 가 아닌 
gno, gname, gprice로 되어있었다...

앞으로 콘솔창에 출력해보는 버릇을 들여보자.....
