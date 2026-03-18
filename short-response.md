# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

A server is a **computer** that _stores data, receives requests from clients, and sends back responses_. When a client interacts with a server, the client sends a request, which is made of an **endpoint and method** to tell the server **_how to interact_** with the data that the client is requesting. The headers and body provide useful information for the server, including what _type of content_ is being requested. The response object is made up of a **status code** to inform the client on whether the request was successful, the headers, and the body, which can consist of the _data being requested_ by the client. This is similar to ordering an item online, where the client is the **shopper**, and the server is the **online store**. Whenever the "shopper" _places an order_, it's akin to sending a request, and the item that they're ordering is the response. The different items up for sale on the "online store"/server are the different endpoints, and status codes get sent to the shopper based on the success of their order.

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

Middleware is code that executes **before** a server handles a request. Middleware executes before regular controllers, and can be useful to programmers by doing things like _logging all requests that reach the server, or serving static assets from the frontend_. We use `next()` to send the request to the _next middleware or controller_ that will interact with it, and if we didn't use `next()`, the user would likely get a **timeout error**, because the server would **hang** and the response would never be sent. Middleware can be used to _automatically parse information from requests_ being sent to the server:

```js
app.use(express.json());
```

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

It's dangerous to leave API keys in the frontend because it's **publicly accessible** to any user of your app, and someone with malicious intent can _take advantage of your API key_. Having a **proxy** server takes care of this issue, because programmers are leaving the _responsibility of using the API key_ to fetch data to the **server**, leaving the API key hidden to users. **Environment variables** are necessary to achieve this security, as they are values that _only exist in the context of the environment they're in_. This means that a user is **unable to view or steal** an API key from a server that is employing the proxy server strategy, because _the environment variable holding the API key isn't on their computer_.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

I would check the **endpoints** and make sure the URL is correct, because if the endpoint isn't correct the `PATCH` controller will never run. I would also check the **request body**, because if it is _empty or undefined_, an error will be thrown. Lastly, I would check the application data, and ensure that there is data with an id of 1, as specified in the **route parameter**, because if there isn't, a `404 error` will be sent.
