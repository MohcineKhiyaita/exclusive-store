```mermaid
erDiagram
    USERS ||--o{ ADDRESSES : possède
    USERS ||--o{ ORDERS : passe
    USERS ||--o{ REVIEWS : écrit
    USERS ||--|| CARTS : a
    USERS ||--|| WISHLISTS : a
    CATEGORIES ||--o{ PRODUCTS : contient
    PRODUCTS ||--|{ PRODUCT_IMAGES : illustré_par
    PRODUCTS ||--o{ REVIEWS : reçoit
    CARTS ||--o{ CART_ITEMS : contient
    PRODUCTS ||--o{ CART_ITEMS : ajouté_dans
    WISHLISTS ||--o{ WISHLIST_ITEMS : contient
    PRODUCTS ||--o{ WISHLIST_ITEMS : favori_dans
    ORDERS ||--|{ ORDER_ITEMS : contient
    PRODUCTS ||--o{ ORDER_ITEMS : vendu_dans
    ORDERS ||--o{ PAYMENTS : réglée_par
    ORDERS ||--o| SHIPMENTS : livrée_par
    ADDRESSES ||--o{ ORDERS : sert_à_livrer
    COUPONS |o--o{ ORDERS : appliqué_à
    COUPONS ||--o{ COUPON_USAGES : utilisé
    USERS ||--o{ COUPON_USAGES : utilise
    ORDERS ||--o| COUPON_USAGES : enregistre
```