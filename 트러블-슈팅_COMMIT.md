## COMMIT 오류
#### 1. 문제 발생
팝업스토어 삭제를 위해 임의의 데이터를 db에서 insert한 뒤 삭제를 해봤는데 
너무 오래 걸렸다 3분이 지나도 무한 로딩만 되어서 보니까 commit를 안했다.
 
<br>

#### 2. 문제 해결

![문제 발생 해결](https://github.com/user-attachments/assets/388a8ef2-5650-4c71-8161-65efaed715b2)

COMMIT하고 나서 다시 삭제해보니까 바로 삭제되었다.
까먹지 말고 하자...