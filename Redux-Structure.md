# Actions
```
CHANGE_PLAN: 요금제 변경
CHANGE_DISCOUNT: 할인 유형 변경
CHANGE_BRAND: 제조사 변경
CHANGE_STORAGE: 저장용량 변경
CHANGE_PRODUCT_SORT: 상품 정렬 변경
CHANGE_OPTIONS: options 변경
SELECT_DETAIL: 상세 페이지 선택 값 변경
RESET_DATA: Redux 값 초기화
```

# Reducers
## changeOptionReducer
### 선택한 옵션값 저장
```
data: {
      planValue: '0',
      discountValue: '0',
      brandValue: '0',
      storageValue: '0',
      sortValue: '0'
}
```


## orderReducer
### 주문 상태 저장 (상품 상세 페이지 -> 주문 페이지)
```
data: {
      phone: {
        code: data.phone.code,
        name: data.phone.name,
        imgThumbnail: data.phone.imgThumbnail,
        storage: data.phone.storage,
        color: data.phone.color,
        price: data.phone.price,
      },
      plan: {
        code: data.plan.code,
        name: data.plan.name,
        price: data.plan.price,
      },
      discountType: data.discountType,
      monthPrice: data.monthPrice,
      payPeriod: data.payPeriod,
}
```