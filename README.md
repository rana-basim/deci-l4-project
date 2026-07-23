# PROJECT #

## TITLE AND DESCRIPTION
 This is an ecommerce api; you can get and add products to a cart, and check out. The main file is app.js and it also contains server functions / opens ports, which you have to run. There is also a seed.js file that you run **seperately**.

*cd "MONGO\mongocontrollerCopy\product-api"*

```text
product-api/
├── models/                 # [Mongoose] Database schemas
├── controllers/            # [JavaScript] Endpoint business logic
├── routes/                 # [Express] API route definitions
├── config/                 # Database connection settings
├── middleware/             # Express middleware (error handling, etc.)
├── utils/                  # Helper functions
├── .env                    # Environment variables
├── package.json            # Dependencies and scripts
├── seed.js                 # Database initialization script
|── app.js                  # Express server entry point AND is the main
└── .gitignore              # Specifies files/folders ignored by Git
```
### API ENDPOINTS ###

**categories:**

http://localhost:3000/api/categories ---> GET & POST
http://localhost:3000/api/categories/:id ---> GET & PUT & PATCH & DELETE


**cart**
http://localhost:3000/api/cart --> GET & DELETE
http://localhost:3000/api/cart/items --> POST
http://localhost:3000/api/cart/items/:productId -->PATCH & DELETE

**order**
http://localhost:3000/api/order --> GET & POST
http://localhost:3000//api/order/:id --> GET
http://localhost:3000//api/order/:status --> PATCH

**products**

http://localhost:3000/api/products --> GET & POST
http://localhost:3000/api/products/:id --> GET, PUT & DELETE

#### Some Postman Inputs ####

POST category:
{
  "categoryname": "electronics",
  "description": "Electronic devices"
}

GET product:
{
  "name": "Laptop",
  "price": 1000,
  "category": "you should put category id here from the previous one's result"
}

GET cart:
{
  "productId": "you should put product id here from the previous one's result",
  "quantity": 1,
  "price":1000
}

GET order:
{
  "shippingAddress": "123 Main Street, New York, NY 10001",
  "paymentMethod": "Cash on Delivery",
  "phone": "+1234567890"
}

## PRE REQUISITES##

 I am working on local mongo database. You need to  install mongo please because it's local , I didn't use Atlas. Make sure you have installed node to run the main file and have installed postman to test endpoints. 

## INSTALLATION##
First, do cd to change directory to the project directory then run the app.js file using node server.js. REMEMBER TO SAY
I ran the commands npm install dotenv mongoose express.
