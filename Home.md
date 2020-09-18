# social.io

## Table of Contents

* [About](#about)
* [Tooling](#tooling)
* [Style Guide](#style-guide)
* [License](#license)
* [Server API](#api)

## About

social.io is a privacy-first, secure social media website. It is similar to sites like Mastodon, but is not decentralized.

## Tooling

Our code is based on the MERN (MongoDB-Express-React-Node) stack. 

* We use **React** 16, **Webpack** 4, and **Babel** 7, and **MongoDB Atlas** to host our MongoDB service. 
* We include a **Dockerfile** in our repository, so a working setup can be created by building an image. 
* To implement search functionality, we use **Elasticsearch**.
* We maintain high coding standards. We use **ESLint** to ensure all code follows a rigorously defined (via `.eslintrc.json`) style guide. Additionally, we use **Codacy.io** to continuously monitor our code quality. Finally, via **GitHub Actions**, we run continuous integration tests that run tests and check style.
* Our test suites are written using **Enzyme** over **Mocha** and **Chai**. When required, we use **JSDOM** to provide a headless browser with a DOM.

## Style Guide

We have a rigorous style guideline, as defined in the ESLint config file. Please use a linter plugin for your editor that can point out style errors and fix some of them automatically. A broad overview is below:

* **Indent:** Width 4, spaces.
* **Strings:** Single quotes. Template literals are preferred to concatenation.
* **Braces:** Stroustrup style.
* **Spacing:** Before and after brackets of objects and arrays; maximum 2 empty line between statements; blank line at end of file; spacing around keywords, except `async`.
* **Line width:** Maximum 120 characters, and 80 for comments.
* **Variables:** `camelCase` preferred; use ES6 `let` and `const` instead of `var`, and prefer `const` over `let`.
* **React:** Style guidelines are fairly loose. All components must declare their prop types.

## License

We use AGPL-3.0, a strong copyleft license. All derivative works must be open source under the same license and indicate the source. You are free to redistribute the code as-is or with modifications, as long as it is open source and a copy of the AGPL-3.0 license is provided.

## API

All API endpoints return an object that is guaranteed to have a `success` field that is a boolean. Clients must check this value to determine the success of the operation; all responses have `200 OK`. The server exposes the following REST API endpoints:  

```
POST /api/authenticate
```

Authenticates a user to log in and obtain a JSON Web Token.

### Parameters

* `username` - A string, the username of the user.
* `password` - A string, the plain-text password of the user.

### Response

```
{
    success: true,
    message: String,
    user: {
        username: String,
        name: String,
        dp: String: base64
    },
    token: String
}
```
---
```
POST /api/profileImage
```

Updates a user's profile picture.

### Parameters

* `token` - A string, the JSON Web Token.
* `profileImage` - A string, the base64 image

### Response

```
{
    success: true
}
```
---
```
POST /api/user/posts
```

Fetches all of a user's posts.

### Parameters

* `token` - A string, the user's JSON Web Token.

### Response

```
{
    success: true,
    posts: [
        {
            username: String,
            content: String/JSX,
        }
    ]
}
```
---
```
POST /api/register
```

Registers a new user.

### Parameters

* `username` - A string, the username of the user.
* `password` - A string, the plain-text password of the user.
* `name` - A string, the user's name.

### Response

```
{
    success: true,
    message: String,
    user: {
        username: String,
        name: String,
        dp: String: base64
    },
    token: String
}
```
---
```
PUT /api/authenticate
```

Updates a user's password.

### Parameters

* `token` - A string, the JSON Web Token of the user.
* `password` - A string, the new plain-text user password.

### Response

```
{
    success: true
}
```
---
```
POST /api/search
```

Searches for a user given a query for the username. The query may be a part of a username; misspellings are supported.

### Parameters

* `token` - A string, the querying user's JSON Web Token.
* `query` - A string, the query for the username.

### Response

```
{
    success: true,
    results: [
        {
            username: String
        }
    ]
}
```
---
```
POST /api/user/delete
```

Deletes a user.

### Parameters

* `token` - A string, the JSON Web Token of the user.

### Response

```
{
    success: true
}
```
---
```
POST /api/user/privacy
```

Changes a user's privacy settings.

### Parameters

* `token` - A string, the user's JSON Web Token.
* `to` - A string, the privacy mode to change to. Must be one of `public` (anyone can search and view posts), `protected` (only friends can search and view posts), and `private` (cannot be searched, only friends can view posts).

### Response

```
{
    success: true
}
```
---
```
POST /api/user/info
```

Fetches a user's info.

### Parameters

* `token` - A string, the JSON Web Token of the current user.

### Response

```
{
    success: true,
    name: String,
    username: String,
    dp: String,
    privacy: String
}
```
---
```
POST /api/user/data
```

Submits a request for a copy of the user's data. At the moment, simply logs this to the console, assuming it is regularly monitored for these requests.

### Parameters

* `token` - A string, the JSON Web Token

### Response

```
{
    success: true
}
```
---
```
POST /api/feed
```

Fetches a user's feed.

### Parameters

* `token` - A string, the user's JSON Web Token

### Response

```
{
    success: true,
    posts: [
        {
            username: String,
            name: String,
            dp: String,
            content: String [HTML]
        }
    ]
}
```