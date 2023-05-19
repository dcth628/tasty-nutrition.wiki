# `Tasty Nutrition`

## Database Schema Design

## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/seesion
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "token": ""
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Email or username is required",
        "Password is required"
      ]
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "token": ""
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": [
        "User with that email already exists"
      ]
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": [
        "User with that username already exists"
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Invalid email",
        "Username is required",
        "First Name is required",
        "Last Name is required"
      ]
    }
    ```

## INGREDIENTS

### Get all ingredients

Return all ingredients

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/ingredients
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Ingredients": [
        {
          "id": 1,
          "name": "strawberries",
          "type": "fruit",
          "measurement": "1 oz",
          "calories": "9.1",
          "carb": 2.2,
          "protein": 0.2,
          "fat": 0.1,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
        }
      ]
    }
    ```

### Get all Ingredients created by Current User

Return all the Ingredients created by current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/ingredients/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
       ```json
    {
      "Ingredients": [
        {
          "id": 1,
          "name": "strawberries",
          "type": "fruit",
          "measurement": "1 oz",
          "calories": 9.1,
          "carb": 2.2,
          "protein": 0.2,
          "fat": 0.1,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
        }
      ]
    }
    ```

### Get nutrition facts of an ingredient by id

Return the nutrition facts by its id

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/ingredients/:ingredient_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Ingredients": [
        {
          "id": 1,
          "name": "strawberries",
          "type": "fruit",
          "measurement": "1 oz",
          "calories": 9.1,
          "carb": 2.2,
          "protein": 0.2,
          "fat": 0.1,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
        }
      ]
    }
    ```

* Error response: Couldn't find an ingredient with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "ingredient is not exist",
      "statusCode": 404
    }
    ```

### Create an Ingredient

Create and return an ingredient

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/ingredients
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Ingredients": [
        {
          "name": "beef tenderloin",
          "type": "protein",
          "measurement": "1 oz",
          "calories": 275,
          "carb": 0,
          "protein": 20,
          "fat": 21,
        }
      ]
    }
    ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Ingredients": [
        {
          "id": 2,
          "name": "beef tenderloin",
          "type": "protein",
          "measurement": "1 oz",
          "calories": 275,
          "carb": 0,
          "protein": 20,
          "fat": 21,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
        }
      ]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Name is required",
        "Type is required",
        "Measurement is required",
        "Calories is required",
        "Carb is required",
        "Fat is required",
      ]
    }
    ```

### Edit an ingredient

Update and returns an existing ingredient

* Require Authentication: true
* Require proper authorization: Spot must belong to the current user
* Request
  * Method: PUT
  * URL: /api/ingredients/:ingredient_id  
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Ingredients": [
        {
          "name": "beef tenderloin",
          "type": "protein",
          "measurement": "1 oz",
          "calories": 269,
          "carb": 0,
          "protein": 20,
          "fat": 21,
        }
      ]
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Ingredients": [
        {
          "id": 2,
          "name": "beef tenderloin",
          "type": "protein",
          "measurement": "1 oz",
          "calories": 269,
          "carb": 0,
          "protein": 20,
          "fat": 21,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
        }
      ]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Name is required",
        "Type is required",
        "Measurement is required",
        "Calories is required",
        "Carb is required",
        "Fat is required",
      ]
    }
    ```

* Error response: Couldn't find an ingredient with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Ingredient is not existed",
      "statusCode": 404
    }
    ```

### Delete an Ingredient

Delete an existing ingredient

* Require Authentication: true
* Require proper authorization: Ingredient must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/ingredients/:ingredient_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find an ingredient with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Ingredient couldn't be found",
      "statusCode": 404
    }
    ```

### Add an Image to a ingredient based on the ingredient id

Create and return a new image for a ingredient specified by id.

* Require Authentication: true
* Require proper authorization: ingredient must belong to the current user
* Request
  * Method: POST
  * URL: /api/ingredients/:ingredient_id/images
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "url": "image url",
      "imageType": "review",
      "imageId": 1,
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "url": "image url",
      "imageType": "ingredient",
      "imageId": 1,
    }
    ```

## RECIPES

### Get all Recipes

Returns all the Recipes

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/recipes
  * Body: none
    ```json
    {
      "Recipes": [
        {
          "id": 1,
          "name": "roasted beef",
          "description": "delicious roasted beef",
          "instructions": "prepare beef ........ etc",
          "ingredientId": [2],
          "type": "High Protein",
          "serving": 2,
          "cooktime": 50,
          "userId" : 1,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
         "Ingredients": [
         {
          "id": 2,
          "name": "beef tenderloin",
          "type": "protein",
          "measurement": "1 oz",
          "calories": 269,
          "carb": 0,
          "protein": 20,
          "fat": 21,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
         }
         ]
        }
      ]
    }
    ```

### Get all Recipes of the current user

Return all the recipes created by current user

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/recipes/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Recipes": [
        {
          "id": 1,
          "name": "roasted beef",
          "description": "delicious roasted beef",
          "instructions": "prepare beef ........ etc",
          "ingredientId": [2],
          "type": "High Protein",
          "serving": 2,
          "cooktime": 50,
          "userId" : 1,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
         "Ingredients": [
         {
          "id": 2,
          "name": "beef tenderloin",
          "type": "protein",
          "measurement": "1 oz",
          "calories": 269,
          "carb": 0,
          "protein": 20,
          "fat": 21,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
         }
         ]
        }
      ]
    }
    ```

### Get details of a recipe from an id

Return the details of a recipe specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/recipes/:recipe_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Recipes": [
        {
          "id": 1,
          "name": "roasted beef",
          "description": "delicious roasted beef",
          "instructions": "prepare beef ........ etc",
          "ingredientId": [2],
          "type": "High Protein",
          "serving": 2,
          "cooktime": 50,
          "userId" : 1,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
         "Ingredients": [
         {
          "id": 2,
          "name": "beef tenderloin",
          "type": "protein",
          "measurement": "1 oz",
          "calories": 269,
          "carb": 0,
          "protein": 20,
          "fat": 21,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
         }
         ]
        }
      ]
    }
    ```
* Error response: Couldn't find a recipe with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "recipe couldn't be found",
      "statusCode": 404
    }
    ```

### Create a recipe

Create and return a new recipe

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/recipes
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Recipes": [
        {
          "name": "Air fryer chicken breast ",
          "description": "Healthy chicken breast.....",
          "instructions": "prepare chicken ........ etc",
          "ingredientId": [3],
          "type": "Quick meal",
          "serving": 2,
          "cooktime": 20,
        }
      ]
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Recipes": [
        {
          "id": 2,
          "name": "Air fryer chicken breast ",
          "description": "Healthy chicken breast.....",
          "instructions": "prepare chicken ........ etc",
          "ingredientId": [3],
          "type": "Quick meal",
          "serving": 2,
          "cooktime": 20,
          "userId" : 1,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
         "Ingredients": [
         {
          "id": 3,
          "name": "chicken breast",
          "type": "protein",
          "measurement": "1 lb",
          "calories": 792,
          "carb": 0,
          "protein": 148,
          "fat": 17.2,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
         }
         ]
        }
      ]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Name is required",
        "Instructions required",
        "Description is required",
        "Ingredients is required",
        "Type is required",
        "Serving is required",
        "Cooktime is required",
      ]
    }
    ```

### Edit a recipe

Edit and return an existing recipe

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/recipes/:recipe_id
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Recipes": [
        {
          "name": "Air fryer chicken breast ",
          "description": "Healthy chicken breast.....",
          "instructions": "prepare chicken ........ etc",
          "ingredientId": [3],
          "type": "Quick meal",
          "serving": 2,
          "cooktime": 22,
        }
      ]
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Recipes": [
        {
          "id": 2,
          "name": "Air fryer chicken breast ",
          "description": "Healthy chicken breast.....",
          "instructions": "prepare chicken ........ etc",
          "ingredientId": [3],
          "type": "Quick meal",
          "serving": 2,
          "cooktime": 22,
          "userId" : 1,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
         "Ingredients": [
         {
          "id": 3,
          "name": "chicken breast",
          "type": "protein",
          "measurement": "1 lb",
          "calories": 792,
          "carb": 0,
          "protein": 148,
          "fat": 17.2,
          "createdAt": "2023-05-19 20:39:36",
          "updatedAt": "2023-05-19 20:39:36",
         }
         ]
        }
      ]
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Name is required",
        "Instructions required",
        "Description is required",
        "Ingredients is required",
        "Type is required",
        "Serving is required",
        "Cooktime is required",
      ]
    }
    ```
* Error response: Couldn't find a recipe with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Recipe couldn't be found",
      "statusCode": 404
    }
    ```
### Delete a recipe

Deletes an existing recipe.

* Require Authentication: true
* Require proper authorization: Recipe must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/recipes/:recipe_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a recipe with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Recipe couldn't be found",
      "statusCode": 404
    }
    ```

### Add an Image to a recipe based on the recipe id

Create and return a new image for a recipe specified by id.

* Require Authentication: true
* Require proper authorization: Spot must belong to the current user
* Request
  * Method: POST
  * URL: /api/recipes/:recipe_id/images
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "url": "image url",
      "imageType": "recipe",
      "imageId": 1,
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "url": "image url",
      "imageType": "recipe",
      "imageId": 1,
    }
    ```
## COOKBOOK

### Get all cookbooks owned by the Current User

Returns all the cookbooks owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/cookbooks/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Cookbooks": [
        {
          "id": 1,
          "ownerId": 1,
          "recipeId": 1,
          "name": "Beef",
          "userId": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Recipes": [
          {
            "id": 1,
            "name": "roasted beef",
            "description": "delicious roasted beef",
            "instructions": "prepare beef ........ etc",
            "ingredientId": [2],
            "type": "High Protein",
            "serving": 2,
            "cooktime": 50,
            "userId" : 1,
            "createdAt": "2023-05-19 20:39:36",
            "updatedAt": "2023-05-19 20:39:36",
          }
        ]
       "User": {
          "id": 1,
          "firstName": "John",
          "lastName": "Smith"
       },
    }
    ```

### Get details of a Spot from an id

Returns the details of a spot specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/cookbooks/:cookbook_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Cookbooks": [
        {
          "id": 1,
          "ownerId": 1,
          "recipeId": 1,
          "name": "Beef",
          "userId": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Recipes": [
          {
            "id": 1,
            "name": "roasted beef",
            "description": "delicious roasted beef",
            "instructions": "prepare beef ........ etc",
            "ingredientId": [2],
            "type": "High Protein",
            "serving": 2,
            "cooktime": 50,
            "userId" : 1,
            "createdAt": "2023-05-19 20:39:36",
            "updatedAt": "2023-05-19 20:39:36",
          }
        ]
       "User": {
          "id": 1,
          "firstName": "John",
          "lastName": "Smith"
       },
    }
    ```

* Error response: Couldn't find a cookbook with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cookbook couldn't be found",
      "statusCode": 404
    }
    ```

### Create a cookbook

Create and returns a new cookbook.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/cookbooks
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "name": "Simple dinner",
    }
    ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Cookbooks": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "Simple dinner",
          "userId": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
    }
    ```
* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Name is required",
      ]
    }
    ```

### Edit a cookbook

Updates and returns an existing cookbook.

* Require Authentication: true
* Require proper authorization: Cookbook must belong to the current user
* Request
  * Method: PUT
  * URL: /api/cookbooks/:cookbooks
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
        "name": "Desserts",
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Cookbooks": [
        {
          "id": 3,
          "ownerId": 1,
          "name": "Desserts",
          "userId": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Name is required",
      ]
    }
    ```

* Error response: Couldn't find a cookbook with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cookbook couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a cookbook

Deletes an existing cookbook.

* Require Authentication: true
* Require proper authorization: cookbook must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/cookbooks/:cookbook_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a cookbook with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "cookbook couldn't be found",
      "statusCode": 404
    }
    ```

## REVIEWS

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/reviews/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "recipeId": 1,
          "review": "This is a good recipe!",
          "stars": 5,
          "createdAt": "2023-03-19 20:39:36",
          "updatedAt": "2023-03-19 20:39:36" ,
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "Recipes": [
          {
            "id": 1,
            "name": "roasted beef",
            "description": "delicious roasted beef",
            "instructions": "prepare beef ........ etc",
            "ingredientId": [2],
            "type": "High Protein",
            "serving": 2,
            "cooktime": 50,
            "userId" : 1,
        }
      ]
    }
    ```

### Get all Reviews by a recipe's id

Returns all the reviews that belong to a recipe specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/recipes/:recipe_id/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "recipeId": 1,
          "review": "This is a good recipe!",
          "stars": 5,
          "createdAt": "2023-03-19 20:39:36",
          "updatedAt": "2023-03-19 20:39:36" ,
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "Recipes": [
          {
            "id": 1,
            "name": "roasted beef",
            "description": "delicious roasted beef",
            "instructions": "prepare beef ........ etc",
            "ingredientId": [2],
            "type": "High Protein",
            "serving": 2,
            "cooktime": 50,
            "userId" : 1,
        }
      ]
    }
    ```

* Error response: Couldn't find a review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "review couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Review for a recipe based on the Spot's id

Create and return a new review for a recipe specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/recipes/:recipe_id/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "Easy to make",
      "stars": 4,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "recipeId": 1,
      "review": "Easy to make",
      "stars": 4,
      "createdAt": "2023-03-19 20:39:36",
      "updatedAt": "2023-03-19 20:39:36" ,
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Review text is required",
        "Stars must be an integer from 1 to 5",
      ]
    }
    ```

* Error response: Couldn't find a recipe with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Recipe couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Review from the current user already exists for the recipe
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this recipe",
      "statusCode": 403
    }
    ```



### Edit a Review

Update and return an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: PUT
  * URL: /api/reviews/:reviewId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "I like it!",
      "stars": 5,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "recipeId": 1,
      "review": "I like it!",
      "stars": 5,
      "createdAt": "2023-03-19 20:39:36",
      "updatedAt": "2023-03-19 20:39:36" ,
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Review text is required",
        "Stars must be an integer from 1 to 5",
      ]
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

