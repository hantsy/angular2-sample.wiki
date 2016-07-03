#Getting Started

Angular2 is a compoenent based frontend framework, and completely refactored from Angular 1.

Angular 2 provides several approaches to start a new Angular 2 project.

1. The official [quickstart](https://github.com/angular/quickstart) is available for [the official quickstart tutorial](https://angular.io/docs/ts/latest/quickstart.html), and provides the essential resource of starting a new Angular 2 project.
2. The official [Angular2 seed](https://github.com/angular/angular2-seed) provides the simplest project skeleton, and it supports webpack and systemjs.
3. [Angular CLI](https://github.com/angular/angular-cli) provides command assitance to create a new project skeleton and generate Angular 2 facilities.

I would like use Angular CLI to start a new project.

##Installation

I Assume you have installed the latest NodeJS 6.x.

Install **Angular CLI** via `npm install` command.

    npm i -g angular-cli
    
    
When it is done, a new command named **ng** should be available in the system path. Under windows system, open a new terminal and verify it.

    ng --version
    
You will see the following info.

    >ng --version
    angular-cli: 1.0.0-beta.5
    node: 6.2.0
    os: win32 x64
    
## Create a new project

Create a new Angular2 project via `ng new` command.

    ng new angular2-sample
    
This command will try to do some work for you.

1. Create a new folder and generate the project skeleton codes.
2. Run `npm install` in the background to download all dependencies declared in the *package.json* file.
3. Then run `typings install` to prepare the TypeScript typings definitions for this project.

This progress will take some seconds or minutes. Please be patient and have a coffee break.

When it is completed, a new folder named **angular2-sample** is created for this new project. Enter the new created folder **angular2-sample**.

    cd angular2-sample
    
You will see the following structure in the root folder.

    +-- config
    +-- dist
    +-- e2e
    +-- node_modules
    +-- public 
    +-- tmp
    +-- src
    +-- typings
    |-- angular-cli.json
    |-- angular-cli-build.js
    |-- package.json
    |-- tslint.json
    |-- typings.json
    
**config** folder includes the environment related configuration, when you build this project, add an extra `--environment` to switch to another environment configuration. **Karma** and **Protractor** configuration are also placed in this folder.

**dist** folder will contain the build result.

**node_modules** includes the NPM dependencies defined in the **package.json** file.

**tmp** is use for storing some temp files when building the project.

**src** includes the source codes of this project, all our development codes will be placed into this folder.

**e2e** includes the end to end test codes for this project.

**typings** includes the TypeScript specific definition reference for this project.
 
## Run the project

Simply execute the following command to run this project.

    ng serve
	
NOTE: if you see some errors in the terminal when run this command, try to switch to **Administrator** role and run again.
   
You will see the following info in the terminal.

    Build successful - 11906ms.

    Slowest Trees                                 | Total
    ----------------------------------------------+---------------------
    vendor                                        | 7485ms
    BroccoliTypeScriptCompiler                    | 3553ms

    Slowest Trees (cumulative)                    | Total (avg)
    ----------------------------------------------+---------------------
    vendor (1)                                    | 7485ms
    BroccoliTypeScriptCompiler (1)                | 3553ms
   
By default the project will run on port 4200. Open your browser and navigate http://localhost:4200.    

![1-start.png](https://github.com/hantsy/angular2-sample/wiki/1-start.png)

Awesome, it works.

    