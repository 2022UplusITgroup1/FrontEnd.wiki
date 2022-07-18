## FrontEnd
```
📦FrontEnd
 ┣ 📂public                # 정적 파일
 ┣ 📂src
 ┃ ┣ 📂actions             # Redux Actions
 ┃ ┣ 📂components          # 컴포넌트
 ┃ ┣ 📂pages               # 페이지
 ┃ ┣ 📂reducer             # Redux Reducer
 ┃ ┣ 📂utils               # 함수들 (ex. 가격 계산)
 ┃ ┣ 📜App.js              # 기본 페이지 (라우팅)
 ┃ ┣ 📜index.js            # 리액트 렌더링 파일
 ┃ ┣ 📜setupProxy.js       # Proxy 설정
 ┃ ┣ 📜Store.js            # Redux Store
```

---

## Components
```
📂components
 ┣ 📂Compare               # 비교하기
 ┣ 📂Layout                # 레이아웃
 ┃ ┣ 📂Layout              # 기본 (헤더 + 섹션 + 푸터)
 ┃ ┣ 📂Header              # 헤더
 ┃ ┣ 📂Footer              # 푸터
 ┣ 📂Option                # 상품 조건 검색 아코디언
 ┣ 📂OrderDetail           # 주문 페이지 상품 정보 Box
 ┣ 📂PlanBox               # 요금제 더보기 모달 (모달 따로 분리 예정..)
 ┣ 📂ProductDetail         # 상세 페이지 상품 정보 Box
 ┣ 📂ProductList           # 상품 리스트
 ┃ ┣ 📜ProductList.js      # 상품 리스트 섹션
 ┃ ┣ 📜Product.js          # 상품 정보 Box
 ┣ 📂RecentlyViewed        # 최근 본 상품
```

---

## Pages
```
📂pages
 ┣ 📂Detail                # 상품 상세 페이지
 ┣ 📂Inquiry               # 주문 조회 페이지
 ┃ ┣ 📜Inquiry.js          # 주문 조회
 ┃ ┣ 📜InquiryResult.js    # 주문 조회 결과
 ┣ 📂List                  # 상품 리스트 페이지
 ┣ 📂Main                  # 메인 페이지
 ┣ 📂Order                 # 상품 주문 페이지
 ┃ ┣ 📜Order.js            # 주문
 ┃ ┣ 📜OrderResult.js      # 주문 완료
 ┣ 📂Search                # 상품 검색 결과 페이지
```

---

## Redux
### Actions
```
📂actions
 ┣ 📜index.js              # action type & 함수 모음
```

### Reducer
```
📂reducer
 ┣ 📜changeOptionReducer.js # 옵션 선택 시, 발생하는 reducer
 ┣ 📜index.js               # reducer combine
```

---

## Utils
```
📂utils
 ┣ 📜calcDiscountPrice.js # 할인 유형에 따른 가격 계산 함수
 ┣ 📜CalcMonthPrice.js    # 기종 & 요금제에 따른 월별 요금 계산 (정상가, 공시지원금, 선택약정 모든 경우)
 ┣ 📜convertNumber.js     # 숫자 천 단위마다 ',' 추가
 ┣ 📜mapBrandName.js      # 제조사 type 과 이름 mapping
 ┣ 📜mapDiscountType.js   # 할인유형 type 과 이름 mapping
```
