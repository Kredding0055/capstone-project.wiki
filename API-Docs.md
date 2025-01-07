# **API ENDPOINTS**

### Motorcyles:

0.1 GET /api/motorcycles – Get All Motorcycles

0.2 GET /api/motorcycles/:id – Get Motorcycle Details

0.3 POST /api/motorcycles – Create a New Motorcycle

0.4 PUT /api/motorcycles/:id – Update a Motorcycle

0.5 DELETE /api/motorcycles/:id – Delete a Motorcycle


### REVIEWS:

1.1 GET /api/motorcycles/:id/reviews – Get Reviews for a Motorcycle

1.2 POST /api/motorcycles/:id/reviews – Add a Review

1.3 PUT /api/reviews/:id – Update a Review

1.4 DELETE /api/reviews/:id – Delete a Review


### MOTORCYCLE IMAGES:

2.1 GET /api/motorcycles/:id/images – Get Images for a Motorcycle

2.2 POST /api/motorcycles/:id/images – Add an Image

2.3 DELETE /api/images/:id – Delete an Image


### FAVORITES:

3.1 GET /api/favorites – Get Favorite Motorcycles

3.2 POST /api/favorites – Add a Favorite Motorcycle

3.3 DELETE /api/favorites/:id – Delete a Favorite Motorcycle


### SHOPPING CART:

4.1 GET /api/cart – Get Shopping Cart Items

4.2 POST /api/cart – Add a Motorcycle to Cart

4.3 PUT /api/cart/:id – Update Cart Item Quantity

4.4 DELETE /api/cart/:id – Delete a Cart Item


# **USER STORIES**

### **0. User Api** 

**0.1 GET /api/motorcycles – Get All Motorcycles**

Retrieve a list of all motorcycles.

REQ:

No Body

RES:

200 OK

json [{ "id": 1,

"ownerId": 1,

"year": 2022,

"make": "Honda",

"model": "CBR500R",

"color": "Red",

"price": 5500,

"miles": "1000",

"city": "New York",

"state": "NY",

"description": "Great bike!",

"createdAt": "12-17-2024" }]

Error Handling:500 Internal Server Error

json { "error": "An unexpected error occurred while fetching motorcycles." }

**0.2 GET /api/motorcycles/:id – Get Motorcycle Details**

REQ:

No Body

RES:

200 OK

json { "id": 1,

"ownerId": 1,

"year": 2022,

"make": "Honda",

"model": "CBR500R",

"color": "Red",

"price": 5500,

"miles": "1000",

"city": "New York",

"state": "NY",

"description": "Great bike!"}

404 Not Found

json { "error": "Motorcycle not found." }

**0.3 POST /api/motorcycles – Create a New Motorcycle**

REQ:

Headers:

Content-Type: application/json

Auth Required

Body:

json { "ownerId": 1,

"year": 2022,

"make": "Honda",

"model": "CBR500R",

"color": "Red",

"price": 5500,

"miles": "1000",

"city": "New York",

"state": "NY",

"description": "Great bike!" }

RES:

201 Created

json { "id": 1,

"ownerId": 1,

"year": 2022,

"make": "Honda",

"model": "CBR500R",

"color": "Red",

"price": 5500,

"miles": "1000",

"city": "New York",

"state": "NY",

"description": "Great bike!" }


**0.4 PUT /api/motorcycles/:id – Update a Motorcycle**

REQ:

Headers:

Content-Type: application/json

Auth Required

Body:

json { "year": 2023,

"price": 6000 }

RES:

200 OK

json { "id": 1,

"ownerId": 1,

"year": 2023,

"make": "Honda",

"model": "CBR500R",

"color": "Red",

"price": 6000,

"miles": "1000",

"city": "New York",

"state": "NY",

"description": "Great bike!" }


**0.5 DELETE /api/motorcycles/:id – Delete a Motorcycle**

REQ:

Headers:

Auth Required

RES:

200 OK

json { "message": "Motorcycle deleted successfully." }



### **1. Reviews API**

**1.1 GET /api/motorcycles/:id/reviews – Get Reviews for a Motorcycle**

REQ:

No Body

RES:

200 OK

json [{ "id": 1,

"motorcycleId": 1,

"userId": 1,

"reviewText": "Great bike!",

"stars": 5,

"createdAt": "12-17-2024" }]

**1.2 POST /api/motorcycles/:id/reviews – Add a Review**

REQ:

Headers:

Content-Type: application/json

Auth Required

Body:

json { "reviewText": "Great bike!",
"stars": 5 }

RES:

201 Created

json { "id": 1,

"motorcycleId": 1,

"userId": 1,

"reviewText": "Great bike!",

"stars": 5,

"createdAt": "12-17-2024" }

**1.3 PUT /api/reviews/:id – Update a Review**

REQ:

Headers:

Auth Required

Body:

json { "reviewText": "Amazing bike!",
"stars": 4 }

RES:

200 OK

json { "id": 1,

"motorcycleId": 1,

"userId": 1,

"reviewText": "Amazing bike!",

"stars": 4,

"createdAt": "12-17-2024" }

**1.4 DELETE /api/reviews/:id – Delete a Review**

REQ:

Headers:

Auth Required

RES:

200 OK

json { "message": "Review deleted successfully." }

### **2. MOTORCYCLE IMAGES API**

**2.1 GET /api/motorcycles/:id/images – Get Images for a Motorcycle**

REQ:

No Body

RES:

200 OK

json [{ "id": 1,

"motorcycleId": 1,

"imageUrl": "(link unavailable)",

"createdAt": "12-17-2024" }]

**2.2 POST /api/motorcycles/:id/images – Add an Image**

REQ:

Headers:

Content-Type: application/json

Authorization: Bearer

Body:

json { "imageUrl": "(link unavailable)" }

RES:

201 Created

json { "id": 1,

"motorcycleId": 1,

"imageUrl": "(link unavailable)",

"createdAt": "12-17-2024" }

**2.3 DELETE /api/images/:id – Delete an Image**

REQ:

Headers:

Auth Required

RES:

200 OK

json { "message": "Image deleted successfully." }

### **FAVORITES API**

**3.1 GET /api/favorites – Get Favorite Motorcycles**

REQ:

No Body

RES:

200 OK

json [{ "id": 1,

"motorcycleId": 1,

"userId": 1,

"createdAt": "12-17-2024" }]

**3.2 POST /api/favorites – Add a Favorite Motorcycle**

REQ:

Headers:

Content-Type: application/json

Auth Required

Body:

json { "motorcycleId": 1 }

RES:

201 Created

json { "id": 1,

"motorcycleId": 1,

"userId": 1,

"createdAt": "12-17-2024" }

**3.3 DELETE /api/favorites/:id – Delete a Favorite Motorcycle**

REQ:

Headers:

Auth Required

RES:

200 OK

json { "message": "Favorite deleted successfully." }

### **SHOPPING CART API**

**4.1 GET /api/cart – Get Shopping Cart Items**

REQ:

No Body

RES:

200 OK

json [{ "id": 1,

"motorcycleId": 1,

"userId": 1,

"quantity": 2,

"createdAt": "12-17-2024" }]

**4.2 POST /api/cart – Add a Motorcycle to Cart**

REQ:

Headers:

Content-Type: application/json

Auth Required

Body:

json { "motorcycleId": 1,

"quantity": 2 }

RES:

201 Created

json { "id": 1,

"motorcycleId": 1,

"userId": 1,

"quantity": 2,

"createdAt": "12-17-2024" }

**4.3 PUT /api/cart/:id – Update Cart Item Quantity**

REQ:

Headers:

Auth Required

Body:

json {"quantity": 3}

RES:

200 OK

json { "id": 1,

"motorcycleId": 1,

"userId": 1,

"quantity": 3,

"createdAt": "12-17-2024" }

**4.4 DELETE /api/cart/:id – Delete a Cart Item**

REQ:

Headers:

Auth Required

RES:

200 OK

json { "message": "Item deleted from cart successfully." }