# Overview
![SequenceDiagram](images/frontend/seq_diag.png)

### What front-end is responsible for
* Provide opportunity to prepare and send custom code
* Choose programming language
* Choose compiler options
* Enter source code text
* Show results (compiling and execution)
* Provide access to <a href="https://github.com/ITA-Dnipro/CompilerWebApp/wiki/AdminPanel"> `Administration panel` </a>

## Source code submission
Frontend - backend communication is implemented using json structs.
<a href="https://github.com/ITA-Dnipro/CompilerWebApp/wiki/Backend#endpoints-overview--"> See more </a>

### Send source code
Server expects the following json struct:
```
{
    code: string,
    lang: string,
    options: string
}
```
> Fields 
> * `code` - source code that the user tries to compile and execute
> * `lang` - programming language that source code is written in
> * `options` - compiler options (e.g. -Wall)

### Receive results
After compilation is done server sends following json struct:
```
{
    status_code: int,
    stdout: string
    stderr: string,
    runner_output: 
    {
	    stdout: string,
	    stderr: string,
	    exit_code: int
    }
}
```
> Fields 
> * `status_code` - compilation status code
> * `stdout` - compilation results (usually tells that everything is ok)
> * `stderr` - compilation errors 
> * `runner_output` - output of executed program <a href="https://github.com/ITA-Dnipro/CompilerWebApp/wiki/Runner#result"> See more </a>

![SourceCodeSubmission](images/frontend/source_code_submission.png)