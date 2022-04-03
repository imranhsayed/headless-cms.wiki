### Add to Cart - POST Request
- `/wp-json/rae/v1/cart/items/`
<img width="547" alt="image" src="https://user-images.githubusercontent.com/11497423/161424955-a26f1d99-3695-4079-902f-b45b291e3848.png">
<img width="683" alt="image" src="https://user-images.githubusercontent.com/11497423/161424961-6a0776f3-ad26-453d-b8a5-3c31cf0fcbd1.png">

### Update Cart - PUT Request
- `/wp-json/rae/v1/cart/items/ef57c3ae349c35e2c4b213b1cbefede2`
- Here `ef57c3ae349c35e2c4b213b1cbefede2` is the cart key.
- Pass `quantity` in the body > form-data in postman

### Get Cart - GET Request
- `/wp-json/rae/v1/cart/items/ef57c3ae349c35e2c4b213b1cbefede2`

### Delete an Item From Cart - DELETE Request
- `/wp-json/rae/v1/cart/items/ef57c3ae349c35e2c4b213b1cbefede2`
- Here `ef57c3ae349c35e2c4b213b1cbefede2` is the cart key.

### Delete All Items from Cart - DELETE Request
- `/wp-json/rae/v1/cart/items/`