A REST API (Representational State Transfer Application Programming Interface) is a set of rules and conventions that allows different software applications to communicate and interact with each other over the internet.   
It is a popular architectural style used in web services and web-based applications due to its simplicity and scalability.  
REST APIs are widely used for various purposes, including mobile app development, web applications, and integration between different services. 

Key principles of a REST API include:
- `Resources`: In REST, everything is considered as a resource, which can be a piece 
  of data or an object. Each resource is uniquely identified by a URL (Uniform 
  Resource Locator).
  ```
  https://api.example.com/users
  https://api.example.com/products/123
  ```

- `HTTP Methods`: REST APIs use standard HTTP methods to perform  CRUD (Create, Read, 
  Update, Delete) operations on resources. The four main HTTP methods used in REST 
  are:
  - `GET`: Used to retrieve data from the server.
    ```
    GET /api/products
    ```
  - `POST`: Used to create new resources on the server.
    ```
    POST /api/users
    Request Body:
    {
      "username": "john_doe",
      "email": "john@example.com",
      "password": "secure_password"
    }
    ```
  - `PUT`: Used to update existing resources on the server.
    ```
    PUT /api/products/123
    Request Body:
    {
      "name": "New Product Name",
      "price": 29.99
    }
    ```
  - `DELETE`: Used to remove resources from the server.
    ```
    DELETE /api/users/456
    ```
- `Stateless`: Each request from a client to a server must contain all the necessary 
  information to understand and process the request. The server does not store any 
  client context between requests, making each request independent.
- `Representations`: Resources can have multiple representations, such as JSON, XML, 
  HTML, or others. Clients can specify the representation format they prefer through 
  the HTTP `Accept` header. REST APIs often use JSON (JavaScript Object Notation) as 
  the data interchange format because of its simplicity and widespread support. Data 
  is usually sent in the request body for POST and PUT operations in JSON format.  
  Data is returned in the response body in JSON format.
  ```
  // Request

  POST /api/users
  Request Body:
  {
    "username": "john_doe",
    "email": "john@example.com",
    "password": "secure_password"
  }

  // Example (response to a GET request for a user):

  {
    "id": 123,
    "username": "john_doe",
    "email": "john@example.com"
  }
```
- `Status Codes`: HTTP status codes are used to indicate the success or failure of an 
  API request. Some common status codes include:
  - `200 OK`: The request was successful.
  - `201 Created`: The resource was successfully created.
  - `204 No Content`: The request was successful, but there is no data to send in the 
     response.
  - `400 Bad Request`: The request was malformed or invalid.
  - `404 Not Found`: The requested resource could not be found.
  - `500 Internal Server Error`: An error occurred on the server.

- `Uniform Interface`: REST APIs should have a consistent and standardized interface, 
  making it easier for clients to understand and use the API.
- `HATEOAS` (Hypermedia as the Engine of Application State):This principle suggests 
  that the API responses should include hypermedia links that allow clients to 
  navigate the API dynamically. These links provide the next possible actions a client 
  can take based on the current state. For example, if you have a REST API for a blog 
  platform, you might use the following URLs and methods:
  - `GET /posts`: Get a list of all blog posts.
  - `POST /posts`: Create a new blog post.
  - `GET /posts/{post_id}`: Get a specific blog post.
  - `PUT /posts/{post_id}`: Update a specific blog post.
  - `DELETE /posts/{post_id}`: Delete a specific blog post.
  ```
  GET /api/products/123
  Response Body:
  {
    "id": 123,
    "name": "Sample Product",
    "price": 19.99,
    "links": [
      {
        "rel": "self",
        "href": "/api/products/123"
      },
      {
        "rel": "update",
        "href": "/api/products/123",
        "method": "PUT"
      },
      {
        "rel": "delete",
        "href": "/api/products/123",
        "method": "DELETE"
      }
    ]
  }
  ```
  In this example, the response contains hypermedia links for self, update, and delete 
  actions for the product with ID 123.  

### Authentication and Authorization:
Security is a critical aspect of any API, especially when dealing with sensitive data or performing actions that require user authentication. REST APIs commonly use various authentication methods such as API keys, OAuth tokens, JWT (JSON Web Tokens), or Basic Authentication. Authorization mechanisms ensure that users have the necessary permissions to perform specific actions.
 
