# Node.js Backend Documentation
## Introduction
* This Project follows Model-View-Controller (MVC) pattern. 
### Here's a breakdown of how the folders align with the MVC pattern:
* **Controller folder**: This folder contains the controller files. It
handle the logic for processing requests, interacting with models, and preparing the data to be sent back to the client. 
* **Model folder**: This folder contain the model files. Models represent the data structures or entities of your application.  
* **Routes folder:**: This folder contain the model files. Models represent the data structures or entities of your application. The routes folder contains the route files, which define the endpoints and their associated controllers. Routes handle the incoming requests and direct them to the appropriate controller method based on the URL and HTTP method. They serve as the entry point for requests and establish the mapping between URLs and controller actions. 

# Installation and Setup
To set up the backend locally, follow these steps:

1. **Clone the repository**
`git clone <repository-url>`

2. **Install dependencies**
Navigate to the project root directory and run the following command to install the required dependencies:
`npm install`
This will install all the dependencies listed in the `package.json` file.

3. **Configure environment variables** 
To configure environment variables when the `.env` file is located in the config folder, you can follow these steps:
* **Create the .env file**
Create a file named .env in the config folder of your project. create a folder named `config` and inside it create your `.env` file.
* **Define environment variables**
Inside the `.env` file, define the necessary environment variables. Here's an example:<br>
`DB_URI=<your-database-connection-string>`<br>
` JWT_SECRET=<your-jwt-secret-key><br>
`
`PORT = 4000`<br>
`JWT_EXPIRE = 5d`<br>
`COOKIE_EXPIRES = 5`<br>
`COOKIE_EXPIRES = 5`<br>
`MONGO_URL = <your_db_url>`<br>
`SMPT_MAIL=vetmedman501@gmail.com`<br>
`SMPT_PASSWORD =<password>`<br>
`SMPT_HOST=smpt.gmail.com`<br>
`FRONTEND_URL = "http://localhost:3000"`<br>

4. **Start the backend server** 
To start the backend server in development mode with automatic restart on file changes, run the following command:
`npm run dev`

***

# Directory Structure
```
 -backend
     /controllers 
         | - /categories
                |- animalController.js
                |- dailyEssentialController.js
                |- medicalTypeController.js
                |- TreatmentTypeController.js
         | - oderController.js
         | - productController.js
         | - userController.js
         | - varietyController.js
     /database-Connection
         | - database.js
     /middleware
         | - auth.js
         | - catchAsyncError.js
         | - error.js
     /models
         | - /categories
                |- animal.js
                |- dailyEssential.js
                |- medicalCareModel.js
                |- treatmentModel.js
         | - oderModel.js
         | - productModel.js
         | - userModel.js
         | - varietyModel.js
     /routes
         | - /categories
                |- animalTypeRoutes.js
                |- dailyEssentialRoutes.js
                |- medicalCareRoutes.js
                |- treatmentTypeRoutes.js
         | - oderRoutes.js
         | - productRoutes.js
         | - userRoutes.js
         | - varietyRoutes.js

     /utils
     .gitignore
      app.js
      server.js
-package.json
-package-lock.json
```

# Models 
### 1. userModel.js 
 The userModel.js file contains the definition of the User model, representing the user data structure in your application. It provides the schema and methods for working with user data in the database.
  - Schema Field
        `name`, `email`,`password`, `role`, `createdAt`, `resetPasswordToken` -Token used for password reset., `resetPasswordExpire` - Expiration date for the reset password token.
 **Hooks** 
       * `pre("save")` - This hook is executed before saving the user to 
         the database. It checks if the password field is modified and 
          hashes the password using bcrypt if it is.
 - **Methods** 
   * `getJWTToken()`: - his method generates and returns a JSON Web 
    Token (JWT) for the user. The JWT includes the user's ID as the payload.
   * `comparePassword(enteredPassword)` -  This method compares the entered password with the stored hashed password and returns a boolean indicating if they match.

   * `getResetPasswordToken` - This method generates a random token for password reset, hashes it, and adds it to the resetPasswordToken field. It also sets the expiration date for the token.

### 2.Product Model
The Product model represents a product in the application. It defines the schema for storing product-related information in the database.

**Note**:-  Go to product Model to see all the entities. Here lrt's discuss some important one 
```
  ratings:{
        type:Number,
        default:0
    },

//This is for whole ratings of a single product.
e.g - if 2 user added rating for a single product then ratings will show the avg of 2 user's rating.
```
```
 reviews:[
        {
            user:{
                type:ObjectId,  // ObjectId (reference to "User" collection, required)
                ref:"User",
                required:true
            },
            name:{
                type:String,
                required:true,
            },
            rating:{
                type:Number,
            },
            comment:{
                type:String,
            }

        }
    ],

// This is to include the review of a single user for a single product
// the rating in review is for a single user.
```

### 3.OrderModel

Schema Fields

-   shippingInfo: The shipping information for the order.

    -   Fields:
        -   `fname`: The first name of the shipping address.
            -   Type: String
            -   Required field
        -   `lname`: The last name of the shipping address.
            -   Type: String
            -   Required field
        -   `address`: The address for shipping.
            -   Type: String
            -   Required field
        -   `OptionalAddress`: Optional additional address information.
            -   Type: String
        -   `farmAddress`: Farm address.
            -   Type: String
        -   `city`: The city for shipping.
            -   Type: String
            -   Required field
        -   `state`: The state for shipping.
            -   Type: String
            -   Required field
        -   `country`: The country for shipping.
            -   Type: String
            -   Required field
        -   `pinCode`: The PIN code for shipping.
            -   Type: Number
            -   Required field
        -   `phoneNo`: The phone number for shipping.
            -   Type: Number
            -   Required field
-   billingInfo: The billing information for the order. It has the same structure as the `shippingInfo` field.

-   orderItems: The items included in the order.

    -   Type: Array of objects
    -   Fields:
        -   `name`: The name of the ordered item.
            -   Type: String
        -   `quantity`: The quantity of the ordered item.
            -   Type: Number
            -   Required field
        -   `image`: The image associated with the ordered item.
            -   Type: String
            -   Required field
        -   `product`: The reference to the "Product" collection representing the ordered product.
            -   Type: ObjectId
            -   Reference: "Product" collection
            -   Required field
        -   `varieties`: Array of strings representing the varieties of the ordered product.
-   user: The reference to the "User" collection representing the user who placed the order.

    -   Type: ObjectId
    -   Reference: "User" collection
    -   Required field
-   orderedAt: The timestamp indicating when the order was placed.

    -   Type: Date
    -   Required field
-   orderStatus: The status of the order.

    -   Type: String
    -   Required field
    -   Default: "Processing"
-   deliveredAt: The timestamp indicating when the order was delivered.

    -   Type: Date
-   createdAt: The timestamp indicating when the order was created.

    -   Type: Date
    -   Default: Current timestamp when the order is created.

### Export

The Order model is exported as a Mongoose model named "Order" for use in other parts of the application.


### 4.Variety Model
-------------

The Variety model represents the variations or options available for a product in the application. It defines the schema for storing variety-related information in the database.

### Schema Fields

-   subProduct: The sub-products or categories of the variety.

    -   Type: Array of strings
-   Length: The available length options for the product.

    -   Type: Array of strings
-   Coating: The available coating options for the product.

    -   Type: Array of strings
-   Sterility: The available sterility options for the product.

    -   Type: Array of strings
-   Quality: The available quality options for the product.

    -   Type: Array of strings
-   colors: The available colors for the product.

    -   Type: Array of strings
-   sizes: The available sizes for the product.

    -   Type: Array of strings

### Export

The Variety model is exported as a Mongoose model named "varieties" for use in other parts of the application.

### 5.categories/animal.js (Model)
 
The Animal Type model represents different types or categories of animals in the application. It defines the schema for storing animal type-related information in the database.

### Schema Fields

-   animalName: The name of the animal category.

    -   Type: String
    -   Trimming: Removes leading and trailing whitespace
    -   Required: Must be provided
    -   Maximum length: 30 characters
-   imageUrl: The URL of the image associated with the animal category.

    -   Type: String
-   user: The user who created or manages the animal category.

    -   Type: ObjectId
    -   Reference: "User" model
    -   Required: Must be provided

### Timestamps

The Animal Type schema includes timestamps, which automatically add the following fields to the documents:

-   createdAt: Indicates when the document was created.
-   updatedAt: Indicates the last time the document was updated.

### Export

The Animal Type model is exported as a Mongoose model named "Animal" for use in other parts of the application.

### 6.Essential Type Model
The Essential Type model represents different types or categories of essentials in the application. It defines the schema for storing essential type-related information in the database.

### 7.Medical Type Model
The Medical Type model represents different types or categories of medical care in the application. It defines the schema for storing medical care type-related information in the database.

### 8.Treatment Type Model
The Treatment Type model represents different types or categories of treatments in the application. It defines the schema for storing treatment type-related information in the database.


*** 

# Controllers 
## animalController
1.  **createAnimalType**: This function creates a new animal category. It checks if the `animalName` already exists in the database (case-insensitive). If it exists, it returns an error message. Otherwise, it creates a new animal category using the `Animal` model with the provided `animalName`, `imageUrl`, and `user` (from `req.user.id`). It responds with a success message and the created animal category.

2.  **allAnimalType**: This function retrieves all animal categories from the database using the `Animal` model. It responds with a success message and an array of animal categories.

3. **updateAnimalType** : This function updates an existing animal category. It finds the animal category by its ID (`type_id` parameter) and updates it with the data from `req.body`. The `{ new: true }` option ensures that the updated animal category is returned as the response. It responds with a success message and the updated animal category.

4.  **deleteAnimalType**: This function deletes an animal category. It finds the animal category by its ID (`type_id` parameter) and removes it from the database. It responds with a success message and the deleted animal category.

## EssentialController.js
1.  Create Essential Type: This function creates a new essential category. It checks if the `essentialName` already exists in the database (case-insensitive). If it exists, it returns an error message. Otherwise, it creates a new essential category using the `Essential` model with the provided `essentialName`, `imageUrl`, and `user` (from `req.user.id`). It responds with a success message and the created essential category.

2.  Get All Essential Types: This function retrieves all essential categories from the database using the `Essential` model. It responds with a success message and an array of essential categories.

3.  Update Essential Type: This function updates an existing essential category. It finds the essential category by its ID (`type_id` parameter) and updates it with the data from `req.body`. The `{ new: true }` option ensures that the updated essential category is returned as the response. It responds with a success message and the updated essential category.

4.  Delete Essential Type: This function deletes an essential category. It finds the essential category by its ID (`type_id` parameter) and removes it from the database. It responds with a success message and the deleted essential category.

## medicalController.js
1.  Create Medical Care Type: This function creates a new medical care category. It checks if the `medicalCareName` already exists in the database (case-insensitive). If it exists, it returns an error message. Otherwise, it creates a new medical care category using the `Medical` model with the provided `medicalCareName`, `imageUrl`, and `user` (from `req.user.id`). It responds with a success message and the created medical care category.

2.  Get All Medical Care Types: This function retrieves all medical care categories from the database using the `Medical` model. It responds with a success message and an array of medical care categories.

3.  Update Medical Care Type: This function updates an existing medical care category. It finds the medical care category by its ID (`type_id` parameter) and updates it with the data from `req.body`. The `{ new: true }` option ensures that the updated medical care category is returned as the response. It responds with a success message and the updated medical care category.

4.  Delete Medical Care Type: This function deletes a medical care category. It finds the medical care category by its ID (`type_id` parameter) and removes it from the database. It responds with a success message and the deleted medical care category.

## treatmentController.js

1.  Create Treatment Type: This function creates a new treatment category. It checks if the `TreatmentTypeName` already exists in the database (case-insensitive). If it exists, it returns an error message. Otherwise, it creates a new treatment category using the `Treatment` model with the provided `TreatmentTypeName`, `imageUrl`, and `user` (from `req.user.id`). It responds with a success message and the created treatment category.

2.  Get All Treatment Types: This function retrieves all treatment categories from the database using the `Treatment` model. It responds with a success message and an array of treatment categories.

3.  Update Treatment Type: This function updates an existing treatment category. It finds the treatment category by its ID (`type_id` parameter) and updates it with the data from `req.body`. The `{ new: true }` option ensures that the updated treatment category is returned as the response. If the treatment category is not found, it returns an error message. It responds with a success message and the updated treatment category.

4.  Delete Treatment Type: This function deletes a treatment category. It finds the treatment category by its ID (`type_id` parameter) and removes it from the database. If the treatment category is not found, it returns an error message. It responds with a success message and the deleted treatment category.


## orderController.js
1.  `newOrder` function: This function is used to create a new order.

    -   It extracts the required information from the request body, such as `shippingInfo`, `orderItems`, and `billingInfo`.
    -   It creates a new order using the `Order.create` method, passing the extracted information along with the current date and the user ID from the request.
    -   It sends an email to the user with the order details using the `sendEmail` function.
    -   Finally, it sends a JSON response with the created order.
2.  `getSingleOrder` function: This function retrieves a single order by its ID.

    -   It uses the `Order.findById` method to find the order with the specified ID and populates the `user` field with the corresponding user's `name` and `email`.
    -   If the order is not found, it returns an error.
    -   Otherwise, it sends a JSON response with the retrieved order.
3.  `myOrders` function: This function retrieves all orders for the logged-in user.

    -   It uses the `Order.find` method to find orders where the `user` field matches the ID of the logged-in user.
    -   It sends a JSON response with the retrieved orders.
4.  `getAllOrders` function: This function retrieves all orders (for admin use).

    -   It uses the `Order.find` method to find all orders.
    -   It calculates the `totalAmount` by summing up the `totalPrice` of each order.
    -   It sends a JSON response with the total amount and the retrieved orders.
5.  `updateOrderStatus` function: This function updates the status of an order (for admin use).

    -   It uses the `Order.findById` method to find the order with the specified ID.
    -   If the order is not found, it returns an error.
    -   It checks if the order status is already "Delivered" and returns an error if it is.
    -   It updates the stock of each product in the order by calling the `updateStock` function.
    -   It updates the order status based on the `status` provided in the request body and sets the `deliveredAt` field if the status is "Delivered".
    -   It saves the updated order and sends a JSON response.
6.  `updateStock` function: This function updates the stock of a product.

    -   It takes the product ID and quantity as parameters.
    -   It retrieves the product using the `Product.findById` method.
    -   It subtracts the quantity from the product's `Stock` property and saves the product.
7.  `deleteOrder` function: This function deletes an order (for admin use).

    -   It uses the `Order.findByIdAndRemove` method to find and remove the order with the specified ID.
    -   If the order is not found, it returns an error.
    -   If the order is found, it sends a JSON response indicating success.

## ProductController.js

