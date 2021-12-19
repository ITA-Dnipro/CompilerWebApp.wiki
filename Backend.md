# Overview
On this page you will find information about how and why our backend and its parts were built.

## Things to know before you move forward

### What is a backend?
It's a server-side application that handles requests. It may also be referred to as **_the server_**.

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

Official guide explains things way better than I ever could, so this page will contain links to it.

Main [steps](https://rocket.rs/v0.5-rc/guide/overview/) to write a basic server:
1. Anotate a main function with the [`#[launch]`](https://rocket.rs/v0.5-rc/guide/overview/#launching) marco;
2. Write request [handlers](https://rocket.rs/v0.5-rc/guide/overview/#routing);
3. [Mount](https://rocket.rs/v0.5-rc/guide/overview/#mounting) the handlers to the server instance.

### Important
We use Rocket `v.0.5.0-rc1`, which introduces a built-in [async runtime](https://docs.rs/tokio/latest/tokio/) for requests handling. 
In older versions you would need to do it manually.

If you find documentation on Rocket be sure to check which version it is for, because some things may not make sense.

# Endpoints overview <a name="Endpoints"> </a>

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

## `GET /admin` endpoint
Returns administration panel that allows admin to change configuration variables. 
To authorize enter access token that is hold by `ENV_CWA_ADMIN_TOKEN` environment variable.

## `POST /admin` endpoint
Sends configuration variables to be set. Only authorized users are allowed to make changes.

# Anonymous user sessions
Our server tracks user anonymous user sessions. 
This basically means that the user doesn't have to sign up to use the service and its features.

![sessions_sequence_diagram](images/backend/sessions_seq.png)

Each session is identified by its _id_. 
On the server they are stored in the [SessionsTracker](https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/webapp/src/http_handlers/sessions/sessions_tracker.rs) instance, on the user side they are stored in a [cookie](https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/webapp/src/http_handlers/sessions/session.rs#:~:text=match%20cookies.get_private(%22session_id%22)).

What can be customized with the [config](#BackendConfig):
- Sessions lifetime: sessions are active for a certain lifetime, which is updated on each new request from a respective session;
- Sessions handling intervals: sessions data saving and old sessions cleaning are executed on a specified interval.
When a session is cleared it's removed from the tracker and its data is deleted from the filesystem;
- Sessions user data folder: each session has its own folder fot its data, and these folders are created in a parent folder for sessions data;
- Sessions tracker data: data from the tracker is saved into a file on the filesystem.

### Current usage
Currently sessions are only used to identify users and map their data to them.

# Backend configuration <a name="BackendConfig" />
Backend configuration was implemented with the [Figment](https://docs.rs/figment/latest/figment/) crate.

Configurable fields are:
- `sessions_data_dir` - path to a folder where sessions data folders weill be stored;
- `sessions_data_file` - path to a file, where sessions tracker data will be serialized to and deserialized from;
----
_All time-based fields store time values in milliseconds._

- `session_life_duration` - amount of time a session can be active for;
- `sessions_cleanup_interval` - interval of time that server waits before cleaning up expired sessions from the tracker and `sessions_data_dir`;
- `sessions_save_interval` - interval of time that server waits before saving sessions tracker to the `sessions_data_file`;
----
- `lang_extensions` - a map of languages, as strings, and their respective source code files extensions, as strings.


# Code overview
## Server state
Our server needs some data to be available in request handlers, which are executed asynchronously.
It can be achieved with the use of Rocket's [states](https://rocket.rs/v0.5-rc/guide/state/).
The desired variables have to be managed by the Rocket instance.

From [`webapp/src/main.rs`](https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/webapp/src/main.rs#:~:text=//%20Server%20states,.manage(logger)):
```
    // Server states
    .manage(RwLock::new(backend_config))
    .manage(sessions_tracker)
    .manage(logger)
```

## Sessions cleaner and saver
Sessions cleaner and saver have to run in parallel with the server, and only fire from time to time.
Also they have to start after the server has already been launched, so it has to happen after the Rocket instance has been returned from the launcher function.

Rocket's fairings can help us with this. [Fairings](https://rocket.rs/v0.5-rc/guide/fairings/) are callbacks that can be attached to the server, and they execute once their event has occured.
In our case, we use `on_liftoff` callbacks to start our worker threads.

From [`webapp/src/main.rs`](https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/webapp/src/main.rs#:~:text=//%20Sessions%20cleaner%20thread%20startup)
```
        // Sessions cleaner thread startup
        .attach(AdHoc::on_liftoff("Sessions cleaner", |rocket| Box::pin(async move 
            {
                ...                
                thread::spawn(move ||
                {
                    loop
                    {
                        sleep(std::time::Duration::from_millis(interval));                           
                        let deleted = tracker.delete_old();
                        info!(logger, "Deleted {} old sessions", deleted);
                    }
                });
            })))
        // Sessions saver thread startup
        .attach(AdHoc::on_liftoff("Sessions saver", |rocket| Box::pin(async move 
            {
                ...    
                thread::spawn(move ||
                {
                    loop
                    {
                        sleep(std::time::Duration::from_millis(interval));
                        tracker.save(&save_path);
                        info!(logger, "Saved sessions data to a file");
                    }
                });
            })))
```

## `POST /submit` handler
As you might already know, it receives request data, works with it, and returns a result.

From [`webapp/src/http_handlers/submit/post.rs`](https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/webapp/src/http_handlers/submit/post.rs):
```
#[post("/submit", format = "json", data = "<compilation_json>")]
pub async fn post_submit(
    compilation_json: Json<SubmitInput>, 
    submit_options: SubmitHeaders,
    config_lock: &State<RwLock<BackendConfig>>, 
    logger: &State<Arc<Logger>>,
    tracker: &State<Arc<SessionsTracker>>,
    session: Session) 
    -> Result<Json<SubmitOutput>, Custom<()>>
{
...
```
Here you can see a few things:
- request body is passed into the `compilation_json` argument. It functions as a [request guard](https://rocket.rs/v0.5-rc/guide/requests/#request-guards) and parses request body into `Json<SubmitInput>`;
- other request guard - `submit_options`, gets headers that are relevant to the handler execution;
- `session` request guard contains current session data;
- some [server states](https://rocket.rs/v0.5-rc/guide/state/) are passed into the handler: `config_lock`, `logger`, `tracker`.
----
Handler return type must implement the [`Responder`](https://rocket.rs/v0.5-rc/guide/responses/) trait, so that it can be parsed into an HTTP response.

The return type here is `Result<Json<SubmitOutput>, Custom<()>>`. Let's unwrap it:
- `Json<SubmitOutput>` contains handling results, parsed into a json. It will be passed into the response body;
- `Custom<()>` type's full name is `rocket::response::status::Custom<()>`, and it is used here to send error statuses, mainly 500.

[`.../submit/post.rs`](https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/webapp/src/http_handlers/submit/post.rs#:~:text=match%20save_source(%26compilation_json,%7D ):
```
match save_source(...)
    {
        Some(path) => source_file = path,
        None => return Err(Custom(Status::InternalServerError, ()))
    }
```

## `GET /` handling
As you might have noticed, the `"/"` route has both a custom handler and a [fileserver](https://rocket.rs/v0.5-rc/guide/requests/#:~:text=Tip%3A%20Rocket%20makes%20it%20even%20easier%20to%20serve%20static%20files!) mounted onto it.
```
        .mount("/", routes![index::get_index])
        .mount("/", FileServer::from(relative!("static")))
```
The need for this has arisen because the custom route that renders user code onto the page and handles sessions only returns the rendered `index.html.tera`.
But of course a bare html is not enough, so the `FileServer` handler is used to return all the additional style sheets and scripts that make the page work.


## `Session` request guard
If a handler depends on current session, it need to get the session information somehow.
This can be achieved with Rocket's [request guards](https://rocket.rs/v0.5-rc/guide/requests/#request-guards).

Basically, if a type is a request guard, it means that it can be constructed from incoming requests. 
If it cannot be created from request - the guard doesn't let the request through.

`FromRequest` implementation for `Session.`
From [`webapp/src/http_handlers/sessions/session.rs`](https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/webapp/src/http_handlers/sessions/session.rs#:~:text=async%20fn%20from_request(req%3A%20%26%27r%20Request%3C%27_%3E)%20%2D%3E%20request%3A%3AOutcome%3CSelf%2C%20Self%3A%3AError%3E):
```
#[rocket::async_trait]
impl<'r> FromRequest<'r> for Session
{
    type Error = ();

    async fn from_request(req: &'r Request<'_>) -> request::Outcome<Self, Self::Error>
    {
    ...
    }
}
```

The logic for the implementation is as follows:
1. If `session_id` cookie exists, could be parsed to `u128`, and is tracked - the session exists and its data is returned;
2. A new session is established otherwise. It's added to the tracker and a `session_id` cookie is created.


