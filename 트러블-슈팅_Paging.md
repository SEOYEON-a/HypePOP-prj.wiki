## pagination이 null 발생
#### 1. 문제 발생
페이징 처리를 할 때 팝업스토어 관리하기를 클릭하면 
리스트가 adminMain.jsp 에 출력되는 기능이었는데
계속 pagination이 null로 떴다.

![문제 발생](https://github.com/user-attachments/assets/93434a92-e255-49b8-8adc-8851d2ee97ba)

<br>

#### 2. 문제 해결
팝업스토어 관리하기를 활성화 시 
```
function loadPopUpStores(page = 1, amount = 10) {
    fetch(`/admin/psList?pageNum=${page}&amount=${amount}`, {
        method: 'GET'
    })
    .then(response => {
        if (!response.ok) {
            throw new Error('리스트가 출력되지 않았습니다: ' + response.statusText);
        }
        return response.json();
    })
    .then(data => {
        console.log(data); // API 응답 로그 확인
        if (data.list && data.pageMaker) { // 데이터 구조 확인
            PopUpStoreLists(data.list);
            createPagination(data.pageMaker, data.total);
        } else {
        	console.log(200);
            throw new Error('잘못된 데이터 구조입니다. 데이터: ' + JSON.stringify(data));
        }
    })
    .catch(err => {
        console.log(err);
    });
} 
```
함수가 불러와지는데 이때 두번째 then에서 PopUpStoreLists 함수를 부르고 그 뒤에 
createPagination 함수를 부르는데 

내가 PopUpStoreLists 함수에서 
const adminMain = document.querySelector('.adminMain');
    adminMain.innerHTML = '';
admin전체를 선택하고 비웠기 때문에

그 이후에 createPagination 함수가 실행될때는
이미 admin div 자체가 없어져버렸기 때문에 그 안에 선언되어있는 
<div id="pagination">         
	    <span id="notice-page-numbers"></span>
	</div>

const paginationContainer = document.getElementById('pagination');  또한
없어져버려서 계속 null로 뜨니까 에러가 떴던 것....!


해결은 adminMain.jsp에 
```
<div id="popSList"></div>
```
를 추가로 생성해줘서

페이징은 
```
<div id="pagination">         
    <span id="notice-page-numbers"></span>
</div> 
```
여기에 생성되고 

리스트 출력은 popSlist에 출력되도록 하여 popSList만 비워지고 비워진 곳에 리스트가 출력되어서
페이징과 분리시켜 에러가 안나도록 수정했다.