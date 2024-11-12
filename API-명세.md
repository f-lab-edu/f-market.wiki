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

> Request
```
{
  "login_id": "testUser",
  "password": "1234",
  "name": "김도윤",
  "email": "test@example.com",
  "phone_number": "010-1234-5678"
}
```



* 회원 정보 수정: `PUT` /api/v1/user/update

> Request
```
{
  "user_id": 1,
  "name": "김지성",
  "email": "updateTest@example.com",
  "phone_number": "010-9876-5432"
}
```


# 회원관리(판매자)
* 판매 회원가입: `POST` /api/v1/seller/signup
> Request

```
{
  "login_id": "storeUser",
  "password": "4321",
  "name": "jisung",
  "email": "asdf@example.com",
  "phone_number": "010-1122-3344",
  "store_name": "이상상점",
  "business_number": "123-45-67890",
  "logo_url": "https://naver.com/logo.png",
  "description": "상점 설명입니다"
}

```


* 판매자 스토어 정보 수정: `PUT` /api/v1/seller/update
> Request
```
{
  "user_id": 2,
  "store_name": "상점명 수정 테스트",
  "business_number": "987-65-43210",
  "logo_url": "https://naver.com/new-logo.png",
  "description": "상점 디스크립션 수정"
}
```

# 로그인
* 개인 회원 로그인: `POST` /api/v1/user/login
> Request
```
{
  "login_id": "testUser",
  "password": "1234"
}
```


* 사업자 로그인: `POST` /api/v1/seller/login
> Request
```
{
  "login_id": "storeUser",
  "password": "1234"
}
```

# 상품검색
* 키워드 검색: `GET` /api/v1/products/search

> Request
```
GET /api/v1/products/search?query=electronics&page=1&size=10
```

> Response
```
{
  "page": 1,
  "size": 10,
  "total_pages": 5,
  "total_products": 1,
  "products": [
    {
      "id": 1,
      "description": "새우깡",
      "thumbnail": "https://naver.com/images/product1.png",
      "created_at": "2024-11-11T10:00:00Z",
      "updated_at": "2024-11-11T11:00:00Z",
      "options": [
        {
          "id": 1001,
          "option_name": "1박스",
          "origin_price": 500.00,
          "sale_price": 450.00
        }
      ]
    }
  ]
}
```

* 카테고리 검색: `GET` /api/v1/products/category

> Request
```
GET /api/v1/products/category
```

> Response
```
{
  "categories": [
    {
      "category_id": 1,
      "category_name": "의류",
      "parent_id": null,
      "description": "의류",
      "created_at": "2024-11-11T10:00:00Z",
      "updated_at": "2024-11-11T11:00:00Z",
      "subcategories": [
        {
          "category_id": 2,
          "category_name": "브랜드 의류",
          "parent_id": 1,
          "description": "Smartphones and feature phones",
          "created_at": "2024-11-11T10:00:00Z",
          "updated_at": "2024-11-11T11:00:00Z"
        },
        {
          "category_id": 3,
          "category_name": "일반의",
          "parent_id": 1,
          "description": "Personal and gaming laptops",
          "created_at": "2024-11-11T10:00:00Z",
          "updated_at": "2024-11-11T11:00:00Z"
        }
      ]
    }
  ]
}
```

# 장바구니
* 장바구니 담기: `POST` /api/v1/cart/add
> Request
```
{
  "user_id": 1,
  "product_option_id": 1001,
  "quantity": 2
}
```

* 장바구니 제거: `DELETE` /api/v1/cart/remove/{cart_detail_id}
> Request
```
DELETE /api/v1/cart/remove/1
```

# 상품상세
* 상품 정보 가져오기: `GET` /api/v1/products/{productId}
> Request
```
GET /api/v1/products/101
```

> Response
```
{
  "id": 101,
  "description": "핸드폰",
  "thumbnail": "https://naver.com/images/product1.png",
  "catalog": " 카탈로그",
  "created_at": "2024-11-11T10:00:00Z",
  "updated_at": "2024-11-11T11:00:00Z",
  "options": [
    {
      "id": 1001,
      "option_name": "128GB",
      "origin_price": 500000.00,
      "sale_price": 450000.00
    },
    {
      "id": 1002,
      "option_name": "256GB",
      "origin_price": 600000.00,
      "sale_price": 550000.00
    }
  ],
  "reviews": [
    {
      "review_id": 1,
      "rating": 4,
      "review_text": "좋습니다",
      "user_id": 1,
      "created_at": "2024-11-11T13:00:00Z"
    }
  ]
}

```

* 상품 리뷰 작성하기: `POST` /api/v1/products/{productId}/reviews

> Request
```
{
  "product_id": 101,
  "rating": 4,
  "review_text": "좋은 제품입니다!",
  "created_at": "2024-11-11T11:00:00Z"
}
```

# 주문 내역 관리
* 주문 내역 리스트 보기: `GET` /api/v1/orders
> Request
```
GET /api/v1/orders
```

> Response
```
[
  {
    "id": 1001,
    "user_id": 1,
    "order_date": "2024-11-11T12:00:00Z",
    "status": "PENDING",
    "total_amount": 150000.00,
    "created_at": "2024-11-11T12:00:00Z",
    "updated_at": "2024-11-11T12:00:00Z"
  },
  {
    "id": 1002,
    "user_id": 1,
    "order_date": "2024-11-10T09:00:00Z",
    "status": "COMPLETED",
    "total_amount": 200000.00,
    "created_at": "2024-11-10T09:00:00Z",
    "updated_at": "2024-11-10T11:00:00Z"
  }
]
```

* 주문 취소하기: `POST` /api/v1/orders/{orderId}/cancel
> Request
```
POST /api/v1/orders/1001/cancel
```

* 주문 확정하기: `POST` /api/v1/orders/{orderId}/confirm
> Request
```
POST /api/v1/orders/1001/confirm
```


* 주문 상세 내역 조회: `GET` /api/v1/orders/{orderId}

> Request
```
GET /api/v1/orders/1001
```

> Response
```
{
  "id": 1001,
  "user_id": 1,
  "order_date": "2024-11-11T12:00:00Z",
  "status": "PENDING",
  "total_amount": 150000.00,
  "created_at": "2024-11-11T12:00:00Z",
  "updated_at": "2024-11-11T12:00:00Z",
  "order_details": [
    {
      "id": 2001,
      "product_option_id": 3001,
      "quantity": 2,
      "price": 5000.00,
      "created_at": "2024-11-12T11:00:00Z",
      "updated_at": "2024-11-12T11:00:00Z"
    },
    {
      "id": 2002,
      "product_option_id": 3002,
      "quantity": 1,
      "price": 5000.00,
      "created_at": "2024-11-12T12:00:00Z",
      "updated_at": "2024-11-12T12:00:00Z"
    }
  ]
}
```


# 주문하기
* 주문하기: `POST` /api/v1/orders
> Request
```
{
  "user_id": 1,
  "order_items": [
    {
      "product_option_id": 3001,
      "quantity": 2
    },
    {
      "product_option_id": 3002,
      "quantity": 1
    }
  ]
}
```

* 결제 처리: `POST` /api/v1/orders/{orderId}/payment
> Request
```
POST /api/v1/orders/1001/payment

{
  "user_id": 1,
  "amount": 150000.00,
  "payment_method": "CARD",
  "transaction_id": "TRANS123456789"
}
```




# 상품 등록 및 관리
* 상품 리스트 조회: `GET` /api/v1/seller/products
> Request
```
GET /api/v1/seller/products?page=1&size=10
```

>Response
```
{
  "page": 1,
  "size": 10,
  "total_pages": 5,
  "total_products": 1,
  "products": [
    {
      "id": 1,
      "description": "제품1",
      "thumbnail": "http://naver.com/thumbnail.jpg",
      "created_at": "2024-11-11T12:00:00Z",
      "updated_at": "2024-11-11T12:00:00Z"
    },
    {
      "id": 2,
      "description": "제품2",
      "thumbnail": "http://naver.com/thumbnail2.jpg",
      "created_at": "2024-11-10T12:00:00Z",
      "updated_at": "2024-11-11T12:00:00Z"
    }
  ]
}
```

* 상품 등록하기: `POST` /api/v1/seller/products
```
POST /api/v1/seller/products

{
  "description": "제품 설명",
  "thumbnail": "http://naver.com/thumbnail.jpg",
  "catalog": "카탈로그 데이터",
  "options": [
    {
      "option_name": "64GB",
      "origin_price": 500000.00,
      "sale_price": 450000.00
    },
    {
      "option_name": "128GB",
      "origin_price": 600000.00,
      "sale_price": 550000.00
    }
  ]
}

```


* 상품 수정하기: `PUT` /api/v1/seller/products/{productId}
```
PUT /api/v1/seller/products/3

{
  "description": "제품 설명 수정",
  "thumbnail": "http://naver.com/thumbnail.jpg",
  "catalog": "카탈로그 수정",
  "options": [
    {
      "option_name": "64GB",
      "origin_price": 600000.00,
      "sale_price": 550000.00
    },
    {
      "option_name": "128GB",
      "origin_price": 500000.00,
      "sale_price": 350000.00
    }
  ]
}
```

* 상품 상세 조회하기: `GET` /api/v1/seller/products/{productId}

> Request
```
GET /api/v1/seller/products/3
```
> Response

```
{
  "description": "제품 설명 수정",
  "thumbnail": "http://naver.com/thumbnail.jpg",
  "catalog": "카탈로그 수정",
  "options": [
    {
      "option_name": "64GB",
      "origin_price": 600000.00,
      "sale_price": 550000.00
    },
    {
      "option_name": "128GB",
      "origin_price": 500000.00,
      "sale_price": 350000.00
    }
  ]
}

```

# 재고관리

* 상품별 재고 관리 조회: `GET` /api/v1/seller/products/{productId}/inventory

> Request
```
GET /api/v1/seller/products/3/inventory
```

> Response
```
{
  "productId": 3,
  "inventory": {
    "id": 1,
    "quantity": 150,
    "created_at": "2024-11-12T12:00:00Z",
    "updated_at": "2024-11-12T12:00:00Z",
    "deleted_at": null
  }
}
```

* 상품별 재고 관리 수정: `PUT` /api/v1/seller/products/{productId}/inventory

> Request

```
PUT /api/v1/seller/products/3/inventory
```


# 판매자 주문 관리

* 주문 리스트 조회: `GET` /api/v1/seller/orders
> Request
```
GET /api/v1/seller/orders?status=PENDING&page=1&pageSize=10
```

> Response

```
{
  "page": 1,
  "size": 10,
  "total_pages": 5,
  "total_orders": 50,
  "orders": [
    {
      "id": 1,
      "userId": 101,
      "orderDate": "2024-11-12T12:34:56Z",
      "status": "PENDING",
      "totalAmount": 150.75,
      "createdAt": "2024-11-12T12:34:56Z",
      "updatedAt": "2024-11-12T12:34:56Z",
      "orderDetails": [
        {
          "id": 1001,
          "productOptionId": 201,
          "quantity": 2,
          "price": 50.25,
          "createdAt": "2024-11-12T12:34:56Z",
          "updatedAt": "2024-11-12T12:34:56Z"
        },
        {
          "id": 1002,
          "productOptionId": 202,
          "quantity": 1,
          "price": 50.25,
          "createdAt": "2024-11-12T12:34:56Z",
          "updatedAt": "2024-11-12T12:34:56Z"
        }
      ]
    },
    {
      "id": 2,
      "userId": 102,
      "orderDate": "2024-11-12T14:56:23Z",
      "status": "COMPLETED",
      "totalAmount": 250.00,
      "createdAt": "2024-11-12T14:56:23Z",
      "updatedAt": "2024-11-12T15:00:00Z",
      "orderDetails": [
        {
          "id": 1003,
          "productOptionId": 203,
          "quantity": 5,
          "price": 50.00,
          "createdAt": "2024-11-12T14:56:23Z",
          "updatedAt": "2024-11-12T14:56:23Z"
        }
      ]
    }
  ]
}
```


* 주문 상태 업데이트: `PUT` /api/v1/seller/orders/{orderId}/status

> request
```
PUT /api/v1/seller/orders/1/status

{
  "status": "COMPLETED"
}

```
