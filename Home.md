# Welcome to the **CompilerWebApp** wiki!

Here You can find information about **CompilerWebApp**.

<img src="images/common/cw-logo.png" alt="drawing" width="200" />


![CompilerWebApp_logo](images/common/cw-logo.png|width=50px)



## Background

In today’s world, there are a lot of IT industry projects in compiled languages. Their (partial) compilation can take extensible time to succeed and thus experimenting with their codebase is a somewhat expensive activity. To support programmers online solutions exist that allow them to build, study and experiment with their code in the most convenient way. 

One of such solutions is a [Compiler Explorer](https://godbolt.org/), which is [open-sourced](https://github.com/compiler-explorer/compiler-explorer) and popular enough that many teams have their own private deployments and even builds of it. This is an ideal acquiring necessary knowledge and experience in corporate programming.


## Vision Statement

The product is a **web server** that allows users to study their code online without any burden of environment setup. 
To be competitive, a product needs to have high quality, performance and security while imposing minimum requirements to the environment for its deployment.

## Major Features
1. Customers can input, edit, view the code on the main product’s page as well as choose toolchains & compilations options
1. Customers can submit their code and receive the results of the compilation
1. Customers can submit their code and receive the results of the execution
1. Administrators can deploy the backend using Docker
1. Customers can maintain their sessions and get their code preserved after reloading the page


## Technologies
### Languages:
* Rust
* JavaScript

### Rust crates:
* slog
* figment
* serde
* uuid
* seccompiler
* sharedlib
* nix


### Frameworks
* Rocket

### Libraries
* Grunt
* Chai

### Development Tools:
* Visual Studio Code
* ace.c9.io

### Version Control:
* Git (with GitHub)

### Technologies:
* JSON
* HTTP/HTTPS
* YAML

### Utilities
* strace
* Postman

### Deployment
* Docker


## Architecture

* Common information
* Frontend
* Backend
* [Compiler](https://github.com/ITA-Dnipro/CompilerWebApp/wiki/Compiler)
* [Runner](https://github.com/ITA-Dnipro/CompilerWebApp/wiki/Runner)
* Admin panel



