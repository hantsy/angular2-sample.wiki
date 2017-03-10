# Create a firebase backend Angular 2 application 

Firebase is a Google could database, which provides real time data updating.


## Generate project skeleton

Create a project via ng command.

```
ng new hello-ng2fire
```

Add `AngularFire2` and `firebase` as dependencies.

```
npm install angularfire2 firebase --save
```

[AngularFire](https://angularfire2.com/) is Angular 2 integration for Firebase.

## Configure Firebase

Go to [Firebase Console](https://console.firebase.google.com) , create a Firebase application. 

Switch to the new created application overview page. 

Click the firebase to your web pages, and then get the firebase configuration in the popup dialog.

Create a new `app-firebase.module.ts` file under */src/main/app* folder.

```typescript
import { NgModule } from '@angular/core';

import { AngularFireModule, AuthMethods } from 'angularfire2';
import * as firebase from 'firebase';

const firebaseConfig = {
  apiKey: 'AIzaSyDZnJROK5LvI1S6G2GRfa4xmvGPvDtdyKM',
  authDomain: 'ng2-firebase-1194b.firebaseapp.com',
  databaseURL: 'https://ng2-firebase-1194b.firebaseio.com',
  storageBucket: 'ng2-firebase-1194b.appspot.com',
  messagingSenderId: '702226924584'
};

@NgModule({
  imports: [
    AngularFireModule.initializeApp(
      firebaseConfig,
      {
        method: AuthMethods.Popup,
        //method: AuthMethods.Redirect
      }
    )],
  exports: [
    AngularFireModule
  ]
})
export class AppFirebaseModule { }
```

This is a standard Angular 2 module, declare it in the `AppModule`.

```typescript
import { AppFirebaseModule } from './app-firebase.module';
...

@NgModule({
  imports: [
  ...
  AppFirebaseModule
  ...
})  
export class AppModule { }

```

Now firebase is ready for application.

## 