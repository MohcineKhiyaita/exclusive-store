```mermaid
classDiagram
    class User {
        +id
        +name
        +email
        +password
        +phone
        +role : client|admin
    }
    class Address {
        +id
        +user_id
        +full_name
        +street
        +city
        +postal_code
        +country
        +phone
        +is_default
    }
    class Category {
        +id
        +name
        +slug
        +description
        +image
    }
    class Product {
        +id
        +category_id
        +name
        +slug
        +description
        +price
        +discount_price
        +stock
        +sold_count
        +is_active
    }
    class ProductImage {
        +id
        +product_id
        +path
        +is_main
    }
    class Cart {
        +id
        +user_id
        +coupon_id
    }
    class CartItem {
        +id
        +cart_id
        +product_id
        +quantity
    }
    class Wishlist {
        +id
        +user_id
    }
    class WishlistItem {
        +id
        +wishlist_id
        +product_id
    }
    class Order {
        +id
        +user_id
        +address_id
        +coupon_id
        +subtotal
        +discount_amount
        +total
        +status
    }
    class OrderItem {
        +id
        +order_id
        +product_id
        +product_name
        +unit_price
        +quantity
    }
    class Payment {
        +id
        +order_id
        +method
        +provider_reference
        +amount
        +status
    }
    class Shipment {
        +id
        +order_id
        +carrier
        +tracking_number
        +status
        +shipped_at
        +delivered_at
    }
    class Review {
        +id
        +user_id
        +product_id
        +rating
        +comment
    }
    class Coupon {
        +id
        +code
        +type : percent|fixed
        +value
        +min_order_amount
        +max_uses
        +expires_at
        +is_active
    }
    class CouponUsage {
        +id
        +coupon_id
        +user_id
        +order_id
    }

    User "1" --> "0..*" Address
    User "1" --> "0..*" Order
    User "1" --> "0..*" Review
    User "1" --> "1" Cart
    User "1" --> "1" Wishlist
    Category "1" --> "0..*" Product
    Product "1" --> "1..*" ProductImage
    Product "1" --> "0..*" Review
    Cart "1" --> "0..*" CartItem
    CartItem "0..*" --> "1" Product
    Wishlist "1" --> "0..*" WishlistItem
    WishlistItem "0..*" --> "1" Product
    Order "1" --> "1..*" OrderItem
    OrderItem "0..*" --> "1" Product
    Order "0..*" --> "1" Address
    Order "1" --> "0..*" Payment
    Order "1" --> "0..1" Shipment
    Coupon "1" --> "0..*" CouponUsage
    CouponUsage "0..*" --> "1" User
    CouponUsage "0..*" --> "1" Order
    Order "0..*" --> "0..1" Coupon
```