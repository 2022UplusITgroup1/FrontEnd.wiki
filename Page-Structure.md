# Main
- 메인 페이지
```
📂MainContainer            
 ┣ 📂MainImg               # 메인 화면 이미지
```





# List
- 상품 리스트 페이지
```
📂ListContainer
 ┣ 📂ListContents          
 ┃ ┣ 📂ListTitle           # 타이틀 (5G 휴대폰 / 4G 휴대폰)
 ┃ ┣ 📂List                
 ┃ ┃ ┣ 📂ListOption        # 요금제/할인 유형/제조사/저장용량 옵션
 ┃ ┃ ┣ 📂ListItems         # 상품 리스트
 ┃ ┃ ┣ 📂RecentlyViewed    # 최근 본 상품
```

**[props]**
```
category: 5G/4G
```

<br/>

**[API GET]**
```
products: 상품 리스트 전체
plans: 요금 리스트 전체
latestProducts: 최근 본 상품 (예정)
```

**[함수]**
```
getProducts: 상품 리스트 전체 가져오기
getPlans: 요금 리스트 전체 가져오기
```

---

## Option
- 요금제/할인 유형/제조사/저장용량 옵션



## ProductList
- 상품 리스트
```
📂Container
 ┣ 📂Header                # Header
 ┃ ┣ 📂TotalCount          # 상품 전체 개수
 ┃ ┃ ┣ 📂TotalCountTxt     
 ┃ ┣ 📂SelectSort          # 상품 정렬 Select
 ┃ ┣ 📂ProductList         # 상품 리스트
```

**[states]**
```
isSelect: 정렬 조건 선택 값 (0 ~ 5 String..)
```

### Product
- 상품 정보 Box
```
📂Container
 ┣ 📂BoxTop                # 상품 이미지 & 이름 부분
 ┃ ┣ 📂ImgBox              # 상품 이미지
 ┃ ┃ ┣ 📂ProductImg              
 ┃ ┣ 📂ProductTitle        # 상품 이름
 ┃ ┣ 📂ProductSubTitle     # 요금제 정보
 ┣ 📂BoxBottom             # 상품 정보 부분
 ┃ ┣ 📂Price               # 상품 가격
 ┃ ┣ 📂Button              # 비교하기 & 주문하기 버튼
```

**[props]**
```
product: 1개의 상품 정보
```

**[states]**
```
productData: price에 천 단위 ',' 를 적용한 1개의 상품 정보

DETAIL_URL: 상세 페이지 URL
```


# Detail
- 상품 상세 페이지





# Order
- 상품 주문 페이지





# Inquiry
- 주문 조회 페이지





# Search
- 검색 페이지