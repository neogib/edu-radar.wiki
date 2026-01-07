# 📡 REST API Basics

## What is REST API?

**REST** (Representational State Transfer) is an architectural style for distributed systems, particularly those that communicate over the internet. REST is not a protocol or standard, but rather a set of principles and guidelines that help design APIs in a simple, scalable, and maintainable way.

- **Client-Server:** Separation of the client application from the server.
- **Stateless:** Each request contains all the necessary information.
- **Cacheability:** Responses can be stored in a cache.
- **Uniform Interface:** Communication occurs through standard HTTP methods (GET, POST, PUT, DELETE).
- **Layered System:** The system can be divided into layers, each serving a specific function.

### How does REST API work?

REST API operates on the principle of **requests** and **responses** . The client sends a request to the server, and the server responds with data or confirmation of the action performed.

---

## 🌟 Core Principles & Best Practices

### 1. **Versioning API** 🔢

- **Why?**: Like updating a toy’s instructions, you need to keep old and new versions working.
- **Example**: Add `/v1/books` or `/v2/books` in the URL so everyone knows which version they’re using.

### 2. **Secure your API** 🔒

- Protect your API from bad actors by using authentication and encryption.
  - Use HTTPS to encrypt data.
  - Use tokens (like JWT) to verify users.

### 3. **URI Rules** 🚦

- **Use plurals**: Ask for _all books_ with `/books`, not `/book`.
- **No verbs**: Don’t say `/getBooks` – just use `/books`. The action is determined by the HTTP method.
- **Use logical nesting on endpoints**: Group related things (when one resource belongs to another), like `/books/123/chapters` (chapters inside book 123).

### 4. **Filtering, Sorting, Pagination** 🗂️

- **Filter**: Allow users to get only the data they need. `/books?author=Rowling`.
- **Sort**: Order results: `/books?sort=published_date`.
- **Pagination**: Split large sets of data into pages: `/books?page=2&limit=10` (show 10 books on page 2).

### 5. **Handle errors gracefully and return standard error codes** 🚨

Use appropriate status codes in Error Handling. It helps the client understand exactly what went wrong.⚠️Responses are grouped in five classes:

- Informational responses (100 – 199)
- Successful responses (200 – 299)
- Redirection messages (300 – 399)
- Client error responses (400 – 499)
- Server error responses (500 – 599)

### 6. **Accept and respond with JSON** 📄

JSON is simple, easy to read, and widely supported.

- **JSON is like a universal language** for computers, so in most circumstances you send data like this:
  ```json
  {
  	"id": 1,
  	"title": "Harry Potter"
  }
  ```

### 7. **Cache Data** 💾

- **Save time!** Remember frequent requests (like saving a game level) so you don’t repeat work.
- Use headers like `Cache-Control` to tell computers when to refresh.

---

## 🛠️ How to Build a Proper REST API

### Step 1: Plan Your Resources 🧱

- Think About Your Data: What objects do you have (e.g., users, posts, products)?
- Decide on Endpoints: Define clear and consistent URLs for each resource.

### Step 2: Choose the Right HTTP Methods 🎯

- Use the right HTTP method for the right action:
  - `GET`: Read data (e.g., `GET /books`)
  - `POST`: Create data (e.g., `POST /books`)
  - `PUT`: Update data (e.g., `PUT /books/1`)
  - `DELETE`: Delete data (e.g., `DELETE /books/1`)

### Step 3: Design a Consistent Structure

- **Uniform Interface**: Use the same URL patterns and data formats across your API.
- **Consistency**: Ensure naming, structure, and error responses are similar throughout.

### Step 4: Implement Security Measures

- **Authentication & Authorization**: Use API keys, tokens, or OAuth.
- **Always Use HTTPS**: Secure your communication channel.

### Step 5: Add Versioning Early On

- **Keep It Organized**: Version your API to handle future changes without breaking existing clients.
- **Example**: Start with /api/v1/ and upgrade to /api/v2/ when making significant changes.

### Step 6: Document Everything 📝

**Clear Documentation**: Explain what each endpoint does, what data it expects, and what it returns.

### Step 7: Test With Real Examples 🧪

- Use tools like Postman to check if your API works.
- Example: Send `POST /books` with a JSON body to add a new book.

---

## 🧠 What to Remember While Building

1. **Documentation is key** 📖: Write clear instructions (like a recipe) so others know how to use your API.
2. **Error messages should help** 🆘: Tell users _why_ something failed (e.g., `{ "error": "Missing book title" }`).
3. **Be consistent** 🔄: Use uniform naming, data formats, and error handling.
4. **Test for bad behavior** 🤪: What if someone sends nonsense? Your API should handle it gracefully.
5. **Think about speed** 🚀: Too many requests? Add caching or pagination to keep it fast.

---
