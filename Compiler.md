# Overview

Compiler module allows to **compile** user's source code and and **receive** the results of the compilation 
There is also a possibility to use some compiler options, which are presented in configuration file - section "whitelist".

# Modules and usage

**Compiler consists of modules like this:**

`pub` (public API)
* [Handler](#Handler)
* [Data](#Data) 
    * [`InputData`](#input-data-struct) struct 
    * [`OutputData`](#output-data-struct) struct

`pub(crate)` (internal crate usage)
* [Config](#Config)
    * `Common` struct
    * `Compiler`(#) struct
* [Compilers](#Compilers)
* [Options](#Options)
* [Storage](#Storage)

***

**Compiler usage:**
* [Communication with Backend](#CommunicationWithBackend)
* [Run compilation](#RunCompilation)



## Handler <a name="Handler"></a>
The main module for using Compiler. 

<img src="images/compiler/CompilerClassDiagram.jpg" alt="CompilerClassDiagram" align="center" />

### `run_compilation()` function <a name="run_compilation"></a>

The main function is `run_compilation(...)`. It provides compilation "pipeline":

<img src="images/compiler/CompilationPipeline.jpg" alt="CompilationPipeline" align="center" />
<img src="images/compiler/CompilationPipeline.png" alt="CompilationPipeline" align="center" />


1. Load configuration file, specified by file name constant

`const CONFIG_FILE_NAME:     &str = r"CompilerConfig.yaml";`

which is joined to current directory of Compiler running environment:

`env::current_dir()`


2. Get whitelist of specific compiler's options

`options_whitelist = select_compiler_options_whitelist(&input_data.compiler_type, &config);`


3. Convert string of compiler's options list to vector of strings. This is achieved by splitting by `OPTIONS_SEPARATOR` 
    
`options = raw_options.split(OPTIONS_SEPARATOR).map(|s| s.to_string()).collect();`


4. Parse compiler's options to extract keys from "key and value" pairs or only "key" (if this option does not contain value)

`let parsing_result = parse_compiler_options(&options);`

Then if `parsing_result` is `Ok(mut parsed_options)` it returns HashMap `parsed_options` (its type is `HashMap<String, String>`). First `String` in HashMap contains **key** of the compiler option and second - **value** of this option (if its type is _key=value_);

 with  process it in such way:

* to extract option keys in separate list `options_keys` (for filtration purposes) using `parsed_options.keys()`

* to filter keys of options by `options_whitelist` (actually, list of options' keys) to get list of given options' keys (`declined_keys`) not presented in whitelist (`options_whitelist`) (which was read from configuration file)

`let filtering_result = filter_compiler_options(&options_keys, &options_whitelist);`


* to remove from keys (`declined_keys`) not presented in whitelist 

`parsed_options.drain_filter(|k, _v| declined_keys.contains(k))`


* to collect `accepted_options` (their keys are presented in _whitelist_) 

```
    accepted_options = parsed_options.into_iter()
        .map(
            |(key, value)| 
                if value.len() > 0 { 
                    format!("{}={}", key, value)
                } 
                else { 
                    format!("{}", key) 
                }).collect();
```

and `declined_options` (their keys are _not_ presented in _whitelist_)


* to replace given compiler options with filtered `accepted_options` list 

`updated_input_data.compiler_options = accepted_options.join(" ");`

which will be used in compilation process.


5. Select specific `compiler` object, which corresponds to value of `compiler_type` field in `input_data`

`let compiler = select_compiler(&updated_input_data.compiler_type);`


6. Run compilation using `compile()` method of `compiler`

`let mut output_data = compiler.compile(&updated_input_data)?;`


7. Prepare `output_data` struct, for instance, in such way:

```
    output_data.stderr.push_str("Declined compiler options list:\n");

    for key in declined_options {
        output_data.stderr.push_str("-");
        output_data.stderr.push_str(&key.to_owned());
        output_data.stderr.push_str("\n");
    }
 
    output_data.stderr.push_str("\n");
```

<img src="images/compiler/CompilerModulesDiagram.jpg" alt="CompilerModulesDiagram" align="center" />


### `select_compiler()` function <a name="select_compiler"></a>

This function returns a box (`Box<dyn Compiler>`) that holds selected compiler.

The only argument is `compiler_type` - an value of enum that contains one of the possible type of compiler.

Each compiler in Compilers module implements trait `Compiler`, consequently each compiler have to implement `compile()` function of this trait:

```
pub(crate) trait Compiler {
    fn compile(&self, input_data: &InputData) -> Result<OutputData, &'static str>;
}
```

That is why it is possible to use returned box (`Box<dyn Compiler>`) that holds selected compiler - we can call `compile()` function from any type of compiler


## Data <a name="Data"></a> 


### `InputData` struct <a name="input-data-struct"></a> 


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



### `OutputData` struct <a name="output-data-struct"></a>


Struct `OutputData` contains such fields as:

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



## Config <a name="Config"></a>

Configuration of `Compiler` is stored in `Config` struct.

<img src="images/compiler/ConfigDataStruct.jpg" alt="ConfigDataStruct" align="center" />



### `Config` struct <a name="Config-struct"></a>

This struct contains  two kinds of fields:
* common parameters
* specific parameters for each compiler

There are two compilers `gcc` and `rustc` now: 

```
#[derive(Debug, Serialize, Deserialize)]
pub (crate) struct Config {
    pub(crate) common: Common,
    pub(crate) gcc: Compiler,
    pub(crate) rustc: Compiler,
}
```

### `load_config()` function <a name="load_config"></a>

Function loads configuration from given path (`config_file_path: PathBuf`).

<img src="images/compiler/ConfigPipeline.jpg" alt="ConfigPipeline" align="center" />

If not file exists by given `config_file_path` 

`!Path::new(config_file_path.to_str().unwrap()).exists()`

then default configuration generated by `get_default_config()` function. And then this default config is written to the given `config_file_path`.

In case of errors during config extraction

`Figment::new().merge(Yaml::file(config_file_path.clone())).extract()`

default configuration generated by `get_default_config()` as well.


### `get_default_config()` function <a name="get_default_config"></a>

Function generated default configuration values.


### `write_config()` function <a name="write_config"></a>

Function serialises configuration struct `config: &Config` to YAML-string

`let s = serde_yaml::to_string(config).unwrap();`

and writes if to the given  file path `file_path: &PathBuf`

`fs::write(file_path, s)`


## Compilers <a name="Compilers"></a>

Module contains such submodules:
* `compiler`
* `cpp_compiler`
* `rust_compiler`

### `compiler` submodule <a name="compiler-submodule"></a>

This submodule defines trait `Compiler`:

pub(crate) trait Compiler {
    fn compile(&self, input_data: &InputData) -> Result<OutputData, &'static str>;
}

All of the compilers have to implement this trait and consequently implement unified compiling "interface" - `compile()` function.

<img src="images/compiler/DynamicCompilerSelection.jpg" alt="DynamicCompilerSelection" align="center" />

### `cpp_compiler` submodule <a name="cpp_compiler-submodule"></a>

This module contains the empty struct `CppCompiler` as syntactically required wrapper for implementing `compile()` method of `Compiler` trait:

```
impl Compiler for CppCompiler {
    fn compile(&self, input_data: &InputData) -> Result<OutputData, &'static str> {
        ...
    }
}
```

The `compile()` method in general performs such steps:

1. Call function `generate_filename()` to generate unique file name for compiled binary file.

2. Run compilation process by executing`g++` compiler

`Command::new("g++")`

with given compiler options:

`compiler_command.arg(option);`

It is necessary to add a `-o` to compiler options - to tell `g++` compiler "make binary":

`let mut output_binary_argument = String::from("-o");`


3. After executing `g++` compiler its returned values are sent to object of `OutputData` struct.



### `rust_compiler` submodule <a name="rust_compiler-submodule "></a>

This module contains the empty struct `RustCompiler` as syntactically required wrapper for implementing `compile()` method of `Compiler` trait:

```
impl Compiler for RustCompiler{
    fn compile(&self, input_data: &InputData) -> Result<OutputData, &'static str> {
        ...
    }
}
```


## Options <a name="Options"></a>

This module is aimed to compiler options processing and filtering.

### `filter_compiler_options()` function

This function returns list of declined option wrapped in `Ok()` - if there are one or more option in "options" from "whitelist".

<img src="images/compiler/OptionFilteringSets.jpg" alt="OptionFilteringSets" align="center" />

In case of zero number of accepted compiler options - the function returns list of declined option wrapped in `Err()`


### `parse_compiler_options()` function

This function converts vector `Vec<String>` of compiler options to `HashMap<String, String>`:
* `key` of the `HashMap` contains compiler option's "key" (for instance `-w`, `-g`, `--std`, `-Wall`);
* `value` of the `HashMap` contains compiler option's "value" (for instance, option `--std=c++17` will be splitted into `--std` (it is a "key") and `c++17` - a "value");


### `extract_key_and_value()` function

This function uses `Regex`:

`^((?P<key_with_value>-{1,2}[[:alpha:]]+)=(?P<value_with_key>.+))|(?P<single_key>-{1,2}[[:alpha:]]+)$`

to extract `key` and `value` tuple (`(String, String)`)  from single option like this:

* given string `-w` will return `("-w", <empty string>)`;
* given string `-Wall` will return `("-Wall", <empty string>)`;
* given string `--std=c++17` will return `("--std", "c++17")`;
 
<img src="images/compiler/RegexOptionParsing.jpg" alt="RegexOptionParsing" align="center" />


## Storage <a name="Storage"></a>

This module is aimed to perform operations with local storage, first of all - to read source code and to write compilation results.

### `generate_filename()` function

This function generates unique file name on the basis of current time value.



# Communication with Backend <a name="CommunicationWithBackend"></a>

Compiler module communicates with Backend using structs:
* [`InputData`](#input-data-struct)
* [`OutputData`](#output-data-struct)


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


# Run compilation <a name="RunCompilation"></a>

After filling `InputData` struct that `run_compilation` method from `Handler` module of the Compiler should be called:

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

***
Some image for example:
![Compiler modules](images/compiler/compiler_modules_diagram.png) 



Some image for example:
![Compiler modules](images/compiler/compiler_modules_diagram.png)