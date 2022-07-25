* package.json 과 같은 디렉토리에 .env 파일 생성
* gitignore 에 .env 추가
* env 파일 수정 시, npm 다시 start 해야 적용


```
// 값들은 모두 REACT_APP_ 으로 시작
// process.env.REACT_APP_LOCAL_URL 형식으로 사용

REACT_APP_LOCAL_URI = http://localhost:3000

REACT_APP_PRODUCT_SERVER_URI = 상품 서버 주소
REACT_APP_ORDER_SERVER_URI = 주문 서버 주소
REACT_APP_IMAGE_URI = 이미지 서버 주소

REACT_APP_PRODUCT_SERVICE_API_URI = 상품 서버 주소/product
REACT_APP_ORDER_SERVICE_API_URI = 주문 서버 주소/order
```
