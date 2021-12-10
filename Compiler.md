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

Field `source_code_file_path` provides information about location in the current environment to file with user's source code.

Field `compiled_directory_path` provides information about location in which compiled binary file should be placed after user's source code compilation.

Field `compiler_options` contains a string with options (for instance, `-v -g -Wall --std=c++17`)



Some image for example:
![Compiler modules](images/compiler/compiler_modules_diagram.png) 



Some image for example:
![Compiler modules](images/compiler/compiler_modules_diagram.png)