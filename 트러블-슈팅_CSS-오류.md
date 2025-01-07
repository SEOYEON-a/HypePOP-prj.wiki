## CSS 오류
#### 1. 문제 발생
수정 페이지에서 관리하기 세 버튼을 눌렀을 때 리스트가 출력되도록 AllList <div>을 만들었는데 
이때 기존 수정을 위한 form과 이전이미지 영역은 숨겨져야 했다.
따라서 Controller에서 관리하기 활성 method 영역의 하단에 
```
const form = document.querySelector('form');
    const beforeImg1 = document.querySelector('#beforeImg1');
    const beforeImg2 = document.querySelector('#beforeImg2');
    const beforeImg = document.querySelector('#beforeImg');
    
    if (form && beforeImg1 && beforeImg2 && beforeImg) {
        form.style.display = 'none';
        beforeImg1.style.display = 'none';
        beforeImg2.style.display = 'none';
        beforeImg.style.display = 'none'; 
    } 
```
이렇게 작성하고 실행해보니 실행이 잘 안됐다.

![문제 발생](https://github.com/user-attachments/assets/60bce995-15ee-4129-95e7-910cfad9d3ad)

<br>

#### 2. 문제 해결

![문제 발생 해결2](https://github.com/user-attachments/assets/0148781a-fc01-4c55-8744-8bc0c35ab4b5)

배열을 이용해서 처리해보면 가능할 것이라는 것을 보고 
```
const form = document.querySelector('form');
    const beforeImg1 = document.querySelector('#beforeImg1');
    const beforeImg2 = document.querySelector('#beforeImg2');
    const beforeImg = document.querySelector('#beforeImg');

    const elements = [form, beforeImg1, beforeImg2, beforeImg];

    elements.forEach(element => {
        if (element) {
            element.style.display = 'none';
        }
    }); 
```
이렇게 작성하고 실행해보니 잘 되었다.

배열을 만든 후에 forEach로 돌리면 순차적으로 배열을 돌면서 querySelector로 반환된 요소들 중 하나라도 null이라면 
그 항목은 건너뛰고 정상적으로 display를 'none'으로 설정할 수 있다는 답변이었다 .