users(id PK, name, email U, email_verified_at, password, phone, role, remember_token, timestamps)
addresses(id PK, #user_id, full_name, phone, street, city, postal_code, country, is_default, timestamps)
categories(id PK, name, slug U, description, image, timestamps)
products(id PK, #category_id, name, slug U, description, price, discount_price, stock, sold_count, is_active, timestamps, deleted_at)
product_images(id PK, #product_id, path, is_main, sort_order, timestamps)
carts(id PK, #user_id U, #coupon_id, timestamps)
cart_items(id PK, #cart_id, #product_id, quantity, timestamps)            U(cart_id, product_id)
wishlists(id PK, #user_id U, timestamps)
wishlist_items(id PK, #wishlist_id, #product_id, timestamps)              U(wishlist_id, product_id)
coupons(id PK, code U, type, value, min_order_amount, max_uses, expires_at, is_active, timestamps)
orders(id PK, order_number U, #user_id, #address_id, #coupon_id,
       shipping_full_name, shipping_phone, shipping_street, shipping_city,
       shipping_postal_code, shipping_country,
       subtotal, discount_amount, shipping_fee, total, status, timestamps)
order_items(id PK, #order_id, #product_id, product_name, unit_price, quantity, timestamps)
payments(id PK, #order_id, method, provider_reference, amount, status, timestamps)
shipments(id PK, #order_id U, carrier, tracking_number, status, shipped_at, delivered_at, timestamps)
reviews(id PK, #user_id, #product_id, rating, comment, timestamps)        U(user_id, product_id)
coupon_usages(id PK, #coupon_id, #user_id, #order_id U, timestamps)