--------------------------------------------------------------------------------------------------
## RESTful API
--------------------------------------------------------------------------------------------------

```
REpresentational
State
Transfer
```

#### Simple example:
* Client computer asks another computer for data, or to take an action


```mermaid
flowchart LR
    A["💻 Laptop"] -->|"Request"| B["🖥️ Desktop"]
    B -->|"Response"| A
```
#### GET Requests:
* When you load a website. That's a GET request
* it's a request to get data from another computer
* You're simply asking for data and you're not asking to perform a task.
* You're not creating, updating or deleting data
* most common request type 

HTTP Methods for RESTful Requests

|HTTP Method | CRUD Operation |Example URL(s) |
|------------|----------------|----------------------|
| GET        |    Read        | HTTP GET http://website.com/api/users/  |
|            |                | HTTP GET http://website.com/api/users/1/ |                                
		
Explanation:
- GET /api/users/ – Retrieve all users.
- GET /api/users/1/ – Retrieve details of a specific user (ID: 1).


#### POST Requests:
* Do not go through the standard URL, but not use a URL as the endpoint.
* Ask another computer to create a new resource
* Returns data about the newly created resource

|HTTP Method | CRUD Operation |Example URL(s) |
|------------|----------------|----------------------|
| GET        |    Read        | HTTP GET http://website.com/api/users/  |
|            |                | HTTP GET http://website.com/api/users/1/ | 
| POST       |   Create       | HTTP POST http://website.com/api/users/  |
| Delete     |   Delete       | HTTP GET http://website.com/api/users/1/ | 


#### DELETE Requests:
* do not go through the standard URL, but use a URL ad the endpoint
* Ask another computer to delete a single resource or a list of resources
* USE with caution

|HTTP Method | CRUD Operation |Example URL(s) |
|------------|----------------|----------------------|
| GET        |    Read        | HTTP GET http://website.com/api/users/  |
|            |                | HTTP GET http://website.com/api/users/1/ | 
| POST       |   Create       | HTTP POST http://website.com/api/users/  |
| Delete     |   Delete       | HTTP GET http://website.com/api/users/1/ | 


#### PATCH Requests:
* Do not go through the standard URL, but use a URL as the endpoint.
* Ask another computer to **update a piece** of a resource.
* Are not fully supported by all browsers or frameworks, so we typically fall back on PUT requests.
- **Example:** Updating a user's first name.


#### PUT Requests
* Do not go through the standard URL, but use a URL as the endpoint.
* Ask another computer to **update an entire resource**.
* If the resource doesn’t exist, the API might decide to **CREATE (CRUD)** the resource.

|HTTP Method | CRUD Operation |Example URL(s) |
|------------|----------------|----------------------|
| GET        |    Read        | HTTP GET http://website.com/api/users/  |
|            |                | HTTP GET http://website.com/api/users/1/ | 
| POST       |   Create       | HTTP POST http://website.com/api/users/  |
| Delete     |   Delete       | HTTP GET http://website.com/api/users/1/ |
| PUT        | Update/Replace | HTTP PUT http://website.com/api/users/1/  |
| PATCH      | Partial Update/Modify| HTTP PATCH http://website.com/api/users/1/ |

* APIs can be written in almost any server -side language
* APIs will generally return one of two types data structures: JSN or XML

* **JSON Example**
```
{
  "key_val_example": "value",
  "array_example": [
    "array item 1",
    "array item 2"
  ],
  "object_example": {
    "key1": "value1",
    "key2": "value2"
  }
}

```

* **XML Example**
```
<example>
    <field>
        Value
    </field>
    <secondField>
        Value
    </secondField>
    <nestedExample>
        <nestedField>
            Value
        </nestedField>
        <nestedSecondField>
            Value
        </nestedSecondField>
    </nestedExample>
</example>

```

#### Requests and Responses
* When your request data from a server using GET, POST, PUT, PATCH, or DELETE.. that's a request
* When the server returns your data.. that's a responce 

* Responses will always come with an HTTP status code. and these "status codes" tell you what's wrong (or right) without needing to give you text back to read.

* **Healthy Responses or Success (2XX)**
    - 200 ---    OK        --- Request Worked, Data is in the responce.
    - 201 ---  Created     --- Something new was created, common after POSTT.
    - 204 ---  No Content  --- Worked but nothing to send back

* **Redirect Responses (3XX)**
    - 301 --- Moved Permanently --- When the endpoint has permanetly changed. Updated your endpoint
    - 302 --- Found             --- The endpoint you're accessing is temporarlly moved to somewhere else

* **Client Responses**
    - 400 ---  Bad Request        --- Invalid input or value, Wrong JSON, Missing field.
    - 401 ---  Unauthorized       --- Not authorized, No API key or wrong key, server doesn't know you
    - 403 ---  Forbidden          --- Access Denied, Server knows you, but you cant't access this.
    - 404 ---  Not Found          --- Resource not found, URL doesn't exist typo or wrong endpoint
    - 405 ---  Method Not allowed --- You're using the wrong HTTP Method. endpoint might only accespt GET requests.
    - 429 ---  Too Many Requests  --- You're hitting the API too fast, slow down  

* **Server Responses**
    - 500 ---  Internal Server Error --- Someting went wrong on the server.