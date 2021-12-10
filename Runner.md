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
* `logger` - logger
### Result
* `Result<OutputData, Error>`
* `OutputData` is a struct that contains results of running code: stdout, stderr