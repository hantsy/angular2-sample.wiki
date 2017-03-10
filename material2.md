# Angular Material2

Material Design is the new desgin language brought by Google, and it becomes more and more popular in these years. There is an official subproject under Angular to implement Material Design specification. 

For more details, go to [Angular Material 2 project](https://github.com/angular/material2). 

## Install Angular Material 2

Firstly create a project via `ng` command.

```
ng new ng2-hello-material
```

Then install Angular Material via `npm`.

```
npm install --save @angular/material
```

At the moment when I wrote this post, this project is still in progress, check the [Github page](https://github.com/angular/material2) to get the available components.


## Import Angular Material NgModule

Open *src/app/app.module.ts* file, import Angular Material 2 module.

```typescript
import { MaterialModule } from '@angular/material';
// other imports 
@NgModule({
  imports: [MaterialModule],
  ...
})
export class AppModule { }
```

Optionally if you use some gesture based components(md-slide-toggle, md-slider, mdTooltip), you need to install extra dependency: **HammerJS**.

```
npm install --save hammerjs
```

Then import it in *src/app/app.module.ts*.

```
import 'hammerjs';
```

If you want to Material Icon with **md-icon**(which supports svg icons or font icons), add the following in the *index.html*.

```html
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
```
Or import this css resource in your *style.css* file.

```
@import '~https://fonts.googleapis.com/icon?family=Material+Icons'
```


Beside the official Material support, there are some third party projects.

* [angular2-mdl](http://mseemann.io/angular2-mdl/)
* [ng2-mdl](https://github.com/sabbirrahman/ng2-mdl)
