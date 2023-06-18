# Welcome to the shopping-cart-go wiki!

Endpoints: 
 POST `/register` will accept username, password, role in request body and will register the user with the given role.

 POST `/login` will accept username and password in the request body and return access token in the response header.

 Please use the access token as request header to access the other endpoints.
 ## Admin control panel
 Accepts only admin's access tokens as request header.

 POST `/admins/suspend_user` will accept user_id in request body.

 POST `/admins/add_items` will accept item_name, quantity in request body.

 ## User panel
 Accepts only user's access tokens as request header.

 GET `/items` response with list of available items.

 GET `/users/cart` response with list of cart items.

 POST `/users/cart/add` will accept item_id, quantity in request body.

 DELETE `/users/cart/:item_id` will accept the item id in the path params

 
 