# Overview
Admin panel can be access at <a href="https://github.com/ITA-Dnipro/CompilerWebApp/wiki/Backend#Endpoints"> `/admin endpoint` </a>
# Configurable
This trait provides an opportunity to get/set configuration variables.
Implement it and than register it as a <a href="https://rocket.rs/v0.5-rc/guide/state/"> `State` </a> in rocket's `manage` method.
```rust
pub trait Configurable<'a> : Sync + Send
{
    fn get_settings(&self) -> Result<HashMap<String, String>, Error>;
    fn set_settings(&self, map: HashMap<String, String>) -> Result<(), Error>; 
}
``` 
Two implementations of `Configurable` are used now.
> <a href=""> First </a>
>
> <a href=""> Second </a>
### Example
```rust
// Both AdminAccessToken and RunnerConfig implement Configurable
let handlers: Vec<Box<dyn Configurable>> = vec![
    Box :: from(AdminAccessToken),
    Box :: from(RunnerConfig)
];
rocket::build()
    .mount("/", routes![index::get_index])
    .manage(handlers)
```
# Authorization
We use rocket's <a href="https://rocket.rs/v0.5-rc/guide/requests/#request-guards"> `Request Guards` </a> to provide basic authorization.
In this order we implement `FromRequest` trait for the <a href="" > `AdminUser` </a> struct. Thus from two of the following `POST /admin` handlers the first one is only invoked if user is authorized.
```rust
#[post("/admin", data="<settings>")]
pub fn handle_post_configs
(
    _admin_user: AdminUser,
    settings: Form<Vec<HashMap<String, String>>>,
    config_handlers: &State<Vec<Box<dyn Configurable>>>,
    logger: &State<Arc<Logger>>
) -> Redirect
```
```rust
#[post("/admin", data="<token>", rank=2)]
pub fn handle_authorization(
    cookies: &CookieJar<'_>,
    token: String,
    logger: &State<Arc<Logger>>
) -> Redirect
```