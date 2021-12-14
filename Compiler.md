# Overview

Compiler module allows to **compile** user's source code and and **receive** the results of the compilation 
There is also a possibility to use some compiler options, which are presented in configuration file - section "whitelist".

# Communication with Backend

Compiler module communicates with Backend using structs:
* `InputData `
* `OutputData `

Struct `InputData` contains such fields as:

```
pub struct InputData {
    pub compiler_type: CompilerType,
    pub source_code_file_path: PathBuf,  
    pub compiled_directory_path: PathBuf,
    pub compiler_options: String,`
}
```
 
Field `compiler_type` is enum `CompilerType`, which contains list of compilers. In future `enum CompilerType` should be extented by supported compilers and their versions.

```
pub enum CompilerType {
    Cpp,
    Rust,
}
```

Field `source_code_file_path` provides information about file location in the current environment to file with user's source code.

Field `compiled_directory_path` provides information about directory location in the current environment in which compiled binary file should be placed after user's source code compilation.

Field `compiler_options` contains a string with options (for instance, `-v -g -Wall --std=c++17`)


***

Struct `OutputData ` contains such fields as:

```
pub struct OutputData {
    pub status_code: Option<i32>,
    pub compiled_file_name: PathBuf,
    pub stdout: String,
    pub stderr: String,
}
```
 
Field `status_code` contains result of executing of compilation and provides by `.output().status.code()` of `Command` crate.

Field `compiled_file_name` provides information about file location in the current environment: directory and generated unique file name.

Fields `stdout` and `stderr` contains result of executing of compilation and also provides by `.output()` method of `Command` crate.



# Run compilation

To compile some source code file `test.cpp` with options `-g --std=c++17 -Wall` using Compiler module input data should be put in `InputData` struct, for example as follows

```
extern crate compiler;

let input_data = InputData {
        compiler_type: CompilerType::Cpp,
        source_code_file_path: PathBuf::from("./temp/src/test.cpp"),
        compiled_directory_path: PathBuf::from("./temp/bin/"), 
        compiler_options: String::from("-g --std=c++17 -Wall -o"),        
};
```

After that `run_compilation` method from `Handler` module of the Compiler should be called:

```
let output_data = run_compilation(&input_data);
```

This method returns `Result` type (to be more precise `Result<OutputData, &'static str>`). 

Returned `OutputData` could be processed for example in such way:

```
Ok(output_data) => {
            println!(">> Compiling status: {}", output_data.status_code.unwrap());
            println!(">> Compiled file path: {}", output_data.compiled_file_name.into_os_string().into_string().unwrap());
    
            println!(">> Value of stdout:");
            println!("{}", output_data.stdout);
    
            println!(">> Value of stderr:");
            println!("{}", output_data.stderr);
    
            Ok(())
}
```

or in case of some errors:

```
Err(e) => {
            println!("Error compiling: {:?}", e);
            Err(Error::new(ErrorKind::Other, e))
}
```


***

# Modules of Compiler

Compiler consists of modules like this:

`pub` (public API)
* Handler 
* Data 
    * `InputData` struct
    * `OutputData` struct

`pub(crate)` (internal crate usage)
* Config
    * `Common` struct
    * `Compiler` struct
* Compilers
* Options
* Storage


## Handler



## Data



## Config



## Compilers



## Options


## Storage





***
Some image for example:
![Compiler modules](images/compiler/compiler_modules_diagram.png) 



Some image for example:
![Compiler modules](images/compiler/compiler_modules_diagram.png)