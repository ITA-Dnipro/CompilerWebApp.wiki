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