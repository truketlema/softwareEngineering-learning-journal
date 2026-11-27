# REST API Basics

## What is it?

REST stands for **Representational State Transfer**. It’s an architectural style for designing networked applications where everything is built over HTTP. At its core, REST treats every piece of data—like a person, order, product—as a *resource* identified by a unique URL path. For example, `https://api.example.com/users/42` points to the user with ID 42.  

The protocol itself uses standard HTTP verbs:
- **GET** – retrieve a resource.  
- **POST** – create a new resource.  
- **PUT** – replace an existing resource entirely.  
- **DELETE** – remove a resource.  

Because the system is *stateless*, each request contains all the information needed; there’s no shared session memory between calls. This means you can call any endpoint independently without worrying about previous interactions.

### Mental Model
Think of the URL as a bookmark to a file on your computer. Just as you might ask `open "file.txt"` to read a document, you ask `GET /users/42` to fetch the user record from the server. The verb tells you what action to perform. **Never use GET to change data**—it always returns the current state.

## Why does it matter?

Software engineers rely on APIs to let different services talk to each other. Without a common language, building integrations would be a nightmare. REST provides:

1. **Uniform interface** – every service follows the same rules (resources, methods, status codes).  
2. **Statelessness** – easy scaling and debugging.  
3. **Wide adoption** – browsers, mobile apps, IoT devices all speak HTTP, so REST works everywhere.  

When you build a backend, you’re essentially publishing a set of endpoints that front‑end developers can consume directly. Understanding REST helps you design clean interfaces, choose the right HTTP method, handle errors properly, and avoid pitfalls like leaking internal details.

## How does it work?

At a high level, a client (browser, mobile app, another service) sends an HTTP request to one of these URLs. The server processes the request according to the verb and returns a response.

```
GET https://api.example.com/users/42
```

- **Method**: `GET`  
- **Path**: `/users/42`  
- **Headers**: may include `Accept`, `Authorization`.  
- **Body**: none for GET.  

> **Tip:** If you want to *change* the user, use `PUT` or `PATCH` instead of `GET`. Query parameters (e.g., `?status=active`) can filter results, but they don’t alter the resource.

Typical responses follow JSON or XML:

```json
{
  "id": 42,
  "name": "Alice",
  "email": "alice@example.com"
}
```

Status codes give meaning:
- `200 OK` – success, return resource.  
- `201 Created` – new resource created.  
- `204 No Content` – successful deletion, nothing returned.  
- `404 Not Found` – resource doesn’t exist.  
- `500 Internal Server Error` – something went wrong.

### Common patterns

| Verb | Typical use |
|------|-------------|
| `GET` | Read data |
| `POST` | Create new data |
| `PUT` | Replace entire resource |
| `PATCH` | Partial update |
| `DELETE` | Remove resource |

You often combine them: `GET /users?status=active` adds a query parameter; `POST /orders` creates an order.

## Key Takeaways

- REST is a way to structure HTTP communication, not a specific technology.  
- Every URL is a **resource**; the path identifies it uniquely.  
- Choose the correct HTTP verb based on intent: read vs. create vs. update vs. delete.  
- Responses should be self‑contained; don’t mix concerns across endpoints.  
- Remember that “GET” never changes state—it only reads.  
- Statelessness means you can safely cache results or run multiple instances behind a load balancer.  

Understanding REST gives you a solid foundation for building APIs, consuming third‑party services, and writing clean, interoperable software. Once you master the concepts above, you’ll find most modern web services built on top of them.