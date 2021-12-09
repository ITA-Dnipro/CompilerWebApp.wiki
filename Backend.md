# Overview
On this page you will find information about how and why our backend and its parts were built.

## Things to know beore you move forward

### What is a backend?
It's a server-side application that handles requests. It may also be reffered to as **_the server_**.

### What is a request?
This refers to HTTP requests. Our server receives HTTP requests, handles them, and sends back HTTP responses.

This page does not contain a detailed guide on the HTTP/HTTPS protocol, but be sure to research what it is about in more detail.

A few vital facts about it will be listed here, so you won't get lost:
- HTTP requests consist of a _method_, _headers_, and a _body_, responses don't have a _method_;
- A _method_ specifies what the request should do and how the server should handle it;
- In our project we currently use the _body_ to carry data, and some custom _headers_ to specify which actions should or should not be done with the data;

### HTTPS
We use HTTPS protocol, which is a safe version of the HTTP protocol. 
Implementation-wise they're the same, but HTTPS also encrypts the transmitted data. 
And also you need to provide a signed server certificate and key to make HTTPS work.

Here are some useful links:
- a guide on how to generate and sign certificates yourself, for testing purposes: https://dev.to/techschoolguru/how-to-create-sign-ssl-tls-certificates-2aai;
- how to configure TLS certificates for Rocket: https://rocket.rs/v0.5-rc/guide/configuration/#tls;

# Framework
Our server uses the [Rocket](https://rocket.rs/v0.5-rc/guide/) framework.
It provides powerful tools for validating and handling requests, sending responses, and extensive server configurations.

Official guide explains things way better than I ever could, so this page will contain a LOT of links to it.

Main [steps](https://rocket.rs/v0.5-rc/guide/overview/) to write a basic server:
1. Anotate a main function with the [`#[launch]`](https://rocket.rs/v0.5-rc/guide/overview/#launching) marco;
2. Write requests [handlers](https://rocket.rs/v0.5-rc/guide/overview/#routing);
3. [Mount](https://rocket.rs/v0.5-rc/guide/overview/#mounting) the handlers to the server instance.

### Important
We use Rocket `v.0.5.0-rc1`, which introduces a built-in async runtime for requests handling. 
In older versions you would need to do it manually.

If you find documentation on Rocket be sure to check which version it is for, because some things may not make sense.

# Endpoints overview

## `GET /` endpoint
Returns `index.html`. If the user has previously submitted code, it will be rendered on the page.

### Tera
To render previously submitted user code on the `index.html` we use [`Tera`](https://tera.netlify.app/docs/) template engine for Rust.

You can see how it is currently implemented [here](https://github.com/ITA-Dnipro/CompilerWebApp/blob/feature/backend/webapp/static/index.html.tera#:~:text=%7B%7B%20source_code%20%7C%20addslashes%20%7C%20linebreaksbr%20%7C%20replace(from%3D%22%3Cbr%3E%22%2C%20to%3D%22%5Cn%22)%20%7C%20safe%20%7D%7D).

## `POST /submit` endpoint
Compiles and/or runs user code.

Input data:
- headers:
```
Content-Type: application/json,
execute: bool
```
If the `execute` header it set to `true` - the code will also be executed.

If it is `false`, or its value isn't a `bool`, or it is absent - the code will not be executed.

- body:
```
{
    "code": string,
    "lang": string,
    "options": string
}
```

Output data:
- headers:
```
Content-Type: application/json
```
- body:
```
{
    "status code": int,
    "stdout": string,
    "stderr": string,
    "runner_output": 
    {
	    "stdout": string,
	    "stderr": string,
	    "exit_code": int
    }    
}
```
`runner_output` field is only present if the `execute` flag is true and the code could be compiled.


# Anonymous user sessions
TBD

# Code overview
TBD