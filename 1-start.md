# Hello, Angular 2

After couples of beta and 7 RC releases, Angular 2 GA is finally available for production.

Angular 2 is a compoenent based frontend framework, and it is completely refactored from Angular 1. You can consider it as a new framework. The Angular official site provide guides to upgrade from Angular 1.

[Angular CLI](https://github.com/angular/angular-cli) provides command tools to create a new project skeleton and generate Angular 2 facilities.

## Install Angular CLI

I Assume you have installed the latest NodeJS 6.x.

Install **Angular CLI** via `npm install` command.

```
npm i -g angular-cli
```    
    
When it is done, a new command named **ng** should be available in the system path. Under windows system, open a new terminal and verify it.

```
ng --version
```
    
You will see the following info.

```
>ng --version
angular-cli: 1.0.0-beta.14
node: 6.5.0
os: win32 x64
```
    
## Create a new project

Create a new Angular2 project via `ng new` command.

```
ng new angular2-sample
```

Here angular2-sample is the project name, after it is done, there is a folder named angular2-sample will be created. 
 
This command will try to perform the following tasks.

1. Create a new folder and generate the project skeleton codes from Angular CLI template.
2. Run `npm install` in the background to download all dependencies for Angular CLI tooling and those declared in the *package.json* file for this project.

This progress will take some seconds or minutes. Please be patient and have a coffee break to wait for a while.

Enter the new project was just created.

```
cd angular2-sample
```
    
You will see the following structure in the project root folder.

![1-hello-tree.png](https://github.com/hantsy/angular2-sample/wiki/1-hello.png)
    
**karma** and **protractor** is the configuration files for unit tesing and end to end testing.

**dist** folder will contain the build result.

**node_modules** includes the downloaded NPM dependencies defined in the **package.json** file.

**src** includes the source codes of this project, all our development codes will be placed into this folder.

**e2e** includes the end to end testing codes for this project.

**tslint** is the Typescript grammar checking configuration.

 
## Run the project

Execute the following command to run this project.

```
ng serve
```
	
NOTE: Under Windows system, if you see some errors in the terminal when run this command, try to switch to **Administrator** role and run again.
   
You will see info similar with the following in your terminal window.

```
Time: 56008ms                                                
           Asset       Size  Chunks             Chunk Names  
  main.bundle.js    2.83 MB    0, 2  [emitted]  main         
styles.bundle.js    10.2 kB    1, 2  [emitted]  styles       
       inline.js    5.53 kB       2  [emitted]  inline       
        main.map    2.89 MB    0, 2  [emitted]  main         
      styles.map    14.1 kB    1, 2  [emitted]  styles       
      inline.map    5.59 kB       2  [emitted]  inline       
      index.html  475 bytes          [emitted]               
Child html-webpack-plugin for "index.html":                  
         Asset     Size  Chunks       Chunk Names            
    index.html  2.81 kB       0                              
webpack: bundle is now VALID.  
```
 
By default the application will run on port 4200. 

Open your browser and navigate http://localhost:4200.    

![1-start.png](https://github.com/hantsy/angular2-sample/wiki/1-start.png)

## Say Hello to Angular 2

Open *src\app\app.component.ts* file.

Add another property, it looks like:

```typescript
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'app works!';
  greeting: string = '';
}
```

*AppComponent* is the entry component for this application. We will discuss it in details.

In the template file, add input field `greeting`.

```html
<input type="text" [(ngModel)]="greeting">
<br/>
Hello, {{greeting}}
```

Save these files, the application should be reloaded if it is running. Try to type some text in the input box, the text below this input will be updated automaticially.

![hello-angular2](https://github.com/hantsy/angular2-sample/wiki/hello-angular2.png)

Awesome, it works.

Beside Angular CLI, alternatively, Angular team provides some repositories to start an Angular 2 project quickly. 

1. The official [quickstart](https://github.com/angular/quickstart) is available for [the official quickstart tutorial](https://angular.io/docs/ts/latest/quickstart.html), and provides the essential resource of starting a new Angular 2 project.
2. The official [Angular2 seed](https://github.com/angular/angular2-seed) provides the simplest project skeleton, and it supports webpack and systemjs.    

Use `git clone` command line to clone them into your local disk and start your new project.

