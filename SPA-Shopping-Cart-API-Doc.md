## Fetch All Products
### GET /products
#### params
1. user_id: integer

#### example
`/products?user_id={ your id }`


## Fetch a Product
### GET /products/{product_id}
#### params
1. product_id: integer

#### example
`/products/308`

# 加分題區
## Checkout
### POST /products/checkout
#### params
1. products: object

##### example
1. path: `/products/checkout`
2. body:
```json
{
  "products":[
      {
        "id": 1,
        "quantity": 10
      },
      {
        "id": 2,
        "quantity": 5
      }
    ]
}
```

## Update Quantity
### POST products/{product_id}/update-quantity
#### params
1. product_id: integer
2. quantity: integer

#### example
1. path: `/products/308/update-quantity`
2. body
```json
{
  "quantity": 10
}
```