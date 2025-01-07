## Encoding  오류
#### 1. 문제 발생
```
// 서버에서 파일명을 가져옴 (popStore 객체에서 가져오는 방식)
const fileName1 = document.querySelector('input[name="beforeFileName1"]').value;
const fileName2 = document.querySelector('input[name="beforeFileName2"]').value;
   
// fetchImage 함수 호출하여 두 이미지를 각각 불러오기
fetchImage(category1, fileName1, "beforeImg1");
fetchImage(category2, fileName2, "beforeImg2");
console.log(fileName1, fileName2);
```
이렇게 하고 실행시켜보니 
이전 이미지가 불러와지지 않았다.

![문제 발생](https://github.com/user-attachments/assets/41ff1c75-cbff-4a24-8ee2-a1fdc0810573)

<br>

#### 2. 문제 해결

![문제 발생 해결](https://github.com/user-attachments/assets/d007072b-349c-4190-b020-d2ef0f0bfb30)

특수문자와 공백이 url 인코딩 되지 않아서 발생한 에러였다 

JavaScript 코드에서 파일 이름을 URL 인코딩하여 서버로 요청을 보내도록 수정하면 끝. 
이때 encodeURIComponent 함수를 사용하면 파일 이름을 인코딩한 후 요청 URL을 생성할 수 있다.
```
window.onload = function() {
    const category1 = "goodsBanner"; // 굿즈 배너 이미지
    const category2 = "goodsDetail"; // 굿즈 상세 이미지
    
    const fileName1Element = document.querySelector('input[name="beforeFileName1"]');
    const fileName2Element = document.querySelector('input[name="beforeFileName2"]');
    
    const fileName1 = fileName1Element ? fileName1Element.value : null;
    const fileName2 = fileName2Element ? fileName2Element.value : null;

    if (fileName1) {
        fetchImage(category1, fileName1, "beforeImg1");
    }
    if (fileName2) {
        fetchImage(category2, fileName2, "beforeImg2");
    }
};

function fetchImage(category, fileName, imgElementId) {
    // 파일 이름을 URL 인코딩
    const encodedFileName = encodeURIComponent(fileName);
    const imageUrl = `/admin/getImages/${encodedFileName}/${category}/`;

    fetch(imageUrl)
        .then(response => {
            if (response.ok) {
                return response.blob();
            } else {
                throw new Error('이미지를 불러오는 데 실패했습니다.');
            }
        })
        .then(blob => {
            const imageObjectURL = URL.createObjectURL(blob);
            document.getElementById(imgElementId).src = imageObjectURL;
        })
        .catch(error => {
            console.error('이미지 로딩 실패:', error);
        });
}
```
 이렇게 수정하고 Controller도 
```
// 이미지 경로
        String imagePath = uploadFolder + File.separator + fileName;
        Path path = Paths.get(imagePath);

        // 파일 존재 여부 확인
        if (!Files.exists(path)) {
            throw new RuntimeException("파일이 없습니다: " + fileName);
        }

        // 파일 읽기 가능 여부 확인
        if (!Files.isReadable(path)) {
            throw new RuntimeException("파일을 읽을 수 없습니다: " + fileName);
        }

        // 리소스를 파일로 변환하여 반환
        Resource file = new FileSystemResource(path.toFile());
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, "inline; filename=\"" + fileName + "\"")
                .body(file); 이렇게 작성되어있던거를 

 try {
        // fileName을 디코딩
        String decodedFileName = URLDecoder.decode(fileName, StandardCharsets.UTF_8.toString());
        
        // 이미지 경로
        String imagePath = uploadFolder + File.separator + decodedFileName;
        Path path = Paths.get(imagePath);

        // 파일 존재 여부 확인
        if (!Files.exists(path)) {
            throw new RuntimeException("파일이 없습니다: " + decodedFileName);
        }

        // 파일 읽기 가능 여부 확인
        if (!Files.isReadable(path)) {
            throw new RuntimeException("파일을 읽을 수 없습니다: " + decodedFileName);
        }

        // 리소스를 파일로 변환하여 반환
        Resource file = new FileSystemResource(path.toFile());
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, "inline; filename=\"" + decodedFileName + "\"")
                .body(file);
                
    } catch (Exception e) {
        throw new RuntimeException("파일 이름을 디코딩하는 데 문제가 발생했습니다: " + e.getMessage());
    } 
```
이렇게 수정했다.