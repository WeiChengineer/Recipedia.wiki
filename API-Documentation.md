# API Documentation

## User Endpoints

### Register a New User
- **URL**: `/api/auth/signup`
- **Method**: `POST`
- **Request Body**:
  - `username`: string
  - `email`: string
  - `password`: string
- **Success Response**:
  - **Code**: 201 Created
  - **Content**:
    - `id`: integer
    - `username`: string
    - `email`: string
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string

### Login a User
- **URL**: `/api/auth/login`
- **Method**: `POST`
- **Request Body**:
  - `email`: string
  - `password`: string
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `token`: string
    - `user`:
      - `id`: integer
      - `username`: string
      - `email`: string
- **Error Response**:
  - **Code**: 401 Unauthorized
  - **Content**:
    - `error`: string

### Logout a User
- **URL**: `/api/auth/logout`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `message`: "Successfully logged out"

### Get User Profile
- **URL**: `/api/users/:id`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `username`: string
    - `email`: string
    - `profile_image`: string
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "User not found"

## Restaurant Endpoints

### Create a New Restaurant
- **URL**: `/api/restaurants`
- **Method**: `POST`
- **Request Body**:
  - `name`: string
  - `location`: string
  - `cuisine_type`: string
  - `rating`: float
  - `notes`: string
- **Success Response**:
  - **Code**: 201 Created
  - **Content**:
    - `id`: integer
    - `name`: string
    - `location`: string
    - `cuisine_type`: string
    - `rating`: float
    - `notes`: string
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string

### Get All Restaurants
- **URL**: `/api/restaurants`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `location`: string
    - `cuisine_type`: string
    - `rating`: float
    - `notes`: string

### Get a Specific Restaurant
- **URL**: `/api/restaurants/:id`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `location`: string
    - `cuisine_type`: string
    - `rating`: float
    - `notes`: string
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Restaurant not found"

### Update a Restaurant
- **URL**: `/api/restaurants/:id`
- **Method**: `PUT`
- **Request Body**:
  - `name`: string
  - `location`: string
  - `cuisine_type`: string
  - `rating`: float
  - `notes`: string
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `location`: string
    - `cuisine_type`: string
    - `rating`: float
    - `notes`: string
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Restaurant not found"

### Delete a Restaurant
- **URL**: `/api/restaurants/:id`
- **Method**: `DELETE`
- **Success Response**:
  - **Code**: 204 No Content
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Restaurant not found"

## Recipe Endpoints

### Create a New Recipe
- **URL**: `/api/recipes`
- **Method**: `POST`
- **Request Body**:
  - `name`: string
  - `restaurant_id`: integer
  - `ingredients`: string
  - `steps`: string
  - `notes`: string
  - `tags`: string
  - `user_id`: integer
- **Success Response**:
  - **Code**: 201 Created
  - **Content**:
    - `id`: integer
    - `name`: string
    - `restaurant_id`: integer
    - `ingredients`: string
    - `steps`: string
    - `notes`: string
    - `tags`: string
    - `user_id`: integer
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string

### Get All Recipes
- **URL**: `/api/recipes`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `restaurant_id`: integer
    - `ingredients`: string
    - `steps`: string
    - `notes`: string
    - `tags`: string
    - `user_id`: integer

### Get a Specific Recipe
- **URL**: `/api/recipes/:id`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `restaurant_id`: integer
    - `ingredients`: string
    - `steps`: string
    - `notes`: string
    - `tags`: string
    - `user_id`: integer
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Recipe not found"

### Update a Recipe
- **URL**: `/api/recipes/:id`
- **Method**: `PUT`
- **Request Body**:
  - `name`: string
  - `restaurant_id`: integer
  - `ingredients`: string
  - `steps`: string
  - `notes`: string
  - `tags`: string
  - `user_id`: integer
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `restaurant_id`: integer
    - `ingredients`: string
    - `steps`: string
    - `notes`: string
    - `tags`: string
    - `user_id`: integer
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Recipe not found"

### Delete a Recipe
- **URL**: `/api/recipes/:id`
- **Method**: `DELETE`
- **Success Response**:
  - **Code**: 204 No Content
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Recipe not found"

## Category Endpoints

### Create a New Category
- **URL**: `/api/categories`
- **Method**: `POST`
- **Request Body**:
  - `name`: string
  - `description`: string
- **Success Response**:
  - **Code**: 201 Created
  - **Content**:
    - `id`: integer
    - `name`: string
    - `description`: string
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string

### Get All Categories
- **URL**: `/api/categories`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `description`: string

### Get a Specific Category
- **URL**: `/api/categories/:id`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `description`: string
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Category not found"

### Update a Category
- **URL**: `/api/categories/:id`
- **Method**: `PUT`
- **Request Body**:
  - `name`: string
  - `description`: string
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `name`: string
    - `description`: string
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Category not found"

### Delete a Category
- **URL**: `/api/categories/:id`
- **Method**: `DELETE`
- **Success Response**:
  - **Code**: 204 No Content
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Category not found"

## Review Endpoints

### Create a New Review
- **URL**: `/api/reviews`
- **Method**: `POST`
- **Request Body**:
  - `content`: string
  - `rating`: integer
  - `user_id`: integer
  - `recipe_id`: integer
  - `date`: datetime
- **Success Response**:
  - **Code**: 201 Created
  - **Content**:
    - `id`: integer
    - `content`: string
    - `rating`: integer
    - `user_id`: integer
    - `recipe_id`: integer
    - `date`: datetime
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string

### Get All Reviews
- **URL**: `/api/reviews`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `content`: string
    - `rating`: integer
    - `user_id`: integer
    - `recipe_id`: integer
    - `date`: datetime

### Get a Specific Review
- **URL**: `/api/reviews/:id`
- **Method**: `GET`
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `content`: string
    - `rating`: integer
    - `user_id`: integer
    - `recipe_id`: integer
    - `date`: datetime
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Review not found"

### Update a Review
- **URL**: `/api/reviews/:id`
- **Method**: `PUT`
- **Request Body**:
  - `content`: string
  - `rating`: integer
  - `user_id`: integer
  - `recipe_id`: integer
  - `date`: datetime
- **Success Response**:
  - **Code**: 200 OK
  - **Content**:
    - `id`: integer
    - `content`: string
    - `rating`: integer
    - `user_id`: integer
    - `recipe_id`: integer
    - `date`: datetime
- **Error Response**:
  - **Code**: 400 Bad Request
  - **Content**:
    - `error`: string
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Review not found"

### Delete a Review
- **URL**: `/api/reviews/:id`
- **Method**: `DELETE`
- **Success Response**:
  - **Code**: 204 No Content
- **Error Response**:
  - **Code**: 404 Not Found
  - **Content**:
    - `error`: "Review not found"
