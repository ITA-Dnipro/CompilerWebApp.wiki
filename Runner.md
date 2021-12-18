# Overview
Module that runs user code.
## To run shared object
Use run_code function:
```
pub fn run_code<'time>(
    lang: CompilerType,
    object_path: PathBuf, 
    logger: &'time Logger
) -> Result<OutputData, Error> 
```
### Args
* `lang` - CompilerType's enum variant, corresponds to compiled language
* `object_path` - path to shared object
* `logger` - logger (it is initialized from outside, usually from backend)

### Result
* `Result<OutputData, Error>`
#
* `OutputData` is a struct that contains results of running code: stdout, stderr

Fields:
* `stdout` both stdout and stderr of runned code
* `stderr` error messages, that descripe what went wrong
* `exit_code` process's exit exit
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

# Config
### Configurable values
Typical config.yaml file looks like that:
```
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