# 공통 응답 객체

| 필드명      | 타입          | 설명              |
| ----------- | ------------- | ---------------- |
| success     | `boolean`     | 요청 성공 여부    |
| data        | `T`           | 응답 데이터      |
| message     | `String`      | 메시지           |
| statusCode  | `int`         | HTTP 상태 코드   |

***

# 회원관리(개인)
* 개인 회원가입: `POST` /api/v1/user/signup
* 회원 정보 수정: `PUT` /api/v1/user/update

# 회원관리(판매자)
* 판매 회원가입: `POST` /api/v1/seller/signup
* 판매자 스토어 정보 수정: `PUT` /api/v1/seller/update


# 로그인
* 개인 회원 로그인: `POST` /api/v1/user/login
* 사업자 로그인: `POST` /api/v1/seller/login

# 상품검색
* 키워드 검색: `GET` /api/v1/products/search
* 카테고리 검색: `GET` /api/v1/products/category

# 장바구니
* 장바구니 담기: `POST` /api/v1/cart/add
* 장바구니 제거: `DELETE` /api/v1/cart/remove

# 상품상세
* 상품 정보 가져오기: `GET` /api/v1/products/{productId}
* 상품 리뷰 작성하기: `POST` /api/v1/products/{productId}/reviews

# 주문 내역 관리
* 주문 내역 리스트 보기: `GET` /api/v1/orders
* 주문 취소하기: `POST` /api/v1/orders/{orderId}/cancel
* 주문 확정하기: `POST` /api/v1/orders/{orderId}/confirm
* 주문 상세 내역 조회: `GET` /api/v1/orders/{orderId}

# 주문하기
* 주문하기: `POST` /api/v1/orders/place
* 결제 처리: `POST` /api/v1/orders/{orderId}/payment

# 상품 등록 및 관리
* 상품 리스트 조회: `GET` /api/v1/seller/products
* 상품 등록하기: `POST` /api/v1/seller/products
* 상품 수정하기: `PUT` /api/v1/seller/products/{productId}
* 상품 상세 조회하기: `GET` /api/v1/seller/products/{productId}

# 재고관리
* 상품별 재고 관리 조회: `GET` /api/v1/seller/products/{productId}/inventory
* 상품별 재고 관리 수정: `PUT` /api/v1/seller/products/{productId}/inventory

# 판매자 주문 관리
* 주문 리스트 조회: `GET` /api/v1/seller/orders
* 주문 상태 업데이트: `PUT` /api/v1/seller/orders/{orderId}/status
