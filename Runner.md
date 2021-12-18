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