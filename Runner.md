# Overview
Module that runs user code.
![CompilerWebApp](images/runner/runner_overview.png)
The process of execution may be divided into several steps
1. Use <a href="https://man7.org/linux/man-pages/man2/fork.2.html"> `fork` </a> system call. 
2. Apply <a href="https://en.wikipedia.org/wiki/Berkeley_Packet_Filter"> `bpf filters` </a> to child process.
3. Launch `main` function from shared object. See <a href="https://github.com/ITA-Dnipro/CompilerWebApp/wiki/Compiler"> `Compiler` </a>.
4. Waid child process to stop using <a href="https://linux.die.net/man/2/waitpid" > `waitpid` </a> system call.
5. Obtain [results](#OutputData) (stdout/stderr output).
## To run shared object
Use run_code function:
```rust
pub fn run_code<'time>(
    lang: CompilerType,
    object_path: PathBuf, 
    logger: &'time Logger
) -> Result<OutputData, Error> 
```
> ### Args
> * `lang` - CompilerType's enum variant, corresponds to compiled language
> * `object_path` - path to shared object
> * <a href="https://docs.rs/slog/latest/slog/"> `logger` </a> - logger to log to (it is initialized from outside, usually from backend)

### Result
* `Result<OutputData, Error>`
#
* <a name="OutputData"> `OutputData` </a> is a struct that contains results of running code: stdout, stderr

> Fields:
> * `stdout` both stdout and stderr of runned code
> * `stderr` error messages, that descripe what went wrong
> * `exit_code` process's exit exit
### Runner trait 
All runners that intend to launch custom code have to implement the <a href="https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/runner/lib/runner/mod.rs"> Runner </a> trait.
```
pub(crate) trait Runner<'time> {
    fn run(&self) -> Result<OutputData, Error>;
}
```
# Filters
To implements system calls filtering mechanism we use seccompiler crate (https://github.com/rust-vmm/seccompiler). It provides easy-to-use Linux seccomp-bpf jailing.
![CompilerWebApp](images/runner/filters_scheme.png)


# File Descriptors divertion
One of the requirements of running custom code is to show its output. To do it we use <a href="https://man7.org/linux/man-pages/man2/dup.2.html"> `dup2` </a> system call that makes refering to <a href="https://man7.org/linux/man-pages/man2/pipe.2.html"> `pipe` </a> fd. Runner module has <a href="https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/runner/lib/fd_divertion/fd_divertion.rs">`Divertion` </a> struct that is by itself a wrapper aroud `dup` syscall.
## Divertion
Silence and redirect output from stdout and stderr
>  Example
> ```rust
> crate::fd_divertion::fd_divertion::Divertion;
> use std::str;
> // creates new pipe under the hood
> let mut div = Divertion::new().unwrap();
> // do fd divertion
> // when call this method all stdout/stderr output redirects to pipe and then can be read
> div.divert();
> println!("print after divert");
> let mut buf: Vec<u8> = Vec::new();
> div.read_to_end(&mut buf).unwrap();
> // dropping struct releases stdout/stderr to its normal state
> drop (div);
> // all prints now work as usually
> println!("what comes from pipe: {}", str::from_utf8(&buf).unwrap());
> ```
# Shared library wrapper
A shrared lib (https://github.com/tyleo/sharedlib) wrapper. Opens a shared library at the specified path. The path is used in conjunction with platform specific shared library search paths to determine which shared library will be opened. Search paths vary across environments and are not discussed in this documentation. The behavior of this function when it is called on the same path multiple times is platform specific. 

Create instance with `new`:
```rust 
pub(crate) fn new(logger: &'a Logger, path: PathBuf, name: String) -> Result<Self, Error>
```

> ### Args
> * <a href="https://docs.rs/slog/latest/slog/"> `logger` </a> - logger to log to
> * `path` - path to find shared object at
> * `name` - function to find (usually main)

Get target function with `shared_func` method and launch it: 
```rust
pub(crate) fn shared_func(&self) -> Result<Func<extern "C" fn() -> i32>, Error>
```
### Example
```rust
let drain = slog::Discard;
let logger = slog::Logger::root(drain, o!());
let lib = Lib::new(
    logger,
    PathBuf::from("libmy_function.so"),
    String::from("main")
)?;
let shared_func = lib.shared_func()?.get();
shared_func();
```
# Config
### Configurable values
Typical config.yaml file looks like that:
```yaml
# execution time limit, in ms
execution_limit: 1000
# function to run from shared object, usually main
entry_point: main
```
### Config path
Runner tries to find config file in following order:
* read path from `CWA_RUNNER_CONFIG_PATH` environment variable
* <current-working-directory>/config.yaml 
* /etc/CompilerWebApp/config.yaml

# Tests
Basic integration <a href="https://github.com/ITA-Dnipro/CompilerWebApp/blob/develop/runner/test/test.rs"> tests </a> check proper behaviour on basic shared objects that are located at runner/test/lib/. Before run test you should first compile shared objects, to do it go to runner/test/cpp and run make.
```
// you also may need to create `lib` folder
mkdir runner/test/lib
cd runner/test/cpp
make
```