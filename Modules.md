### <a id="modules"></a>Modules
![](https://angular.io/resources/images/devguide/architecture/module.png)

Angular App는 모듈형으로 되어있고 Angular 모듈 또는 NgModules이라는 불리는 자체 모듈 시스템이 있습니다.

Angular 모듈은 분량이 많습니다. 그래서 이 페이지에서는 모듈을 소개하고.  [ADVENCED > Angular Modules (NgModule)](https://angular.io/docs/ts/latest/guide/ngmodule.html) 페이지에서 좀 더 깊게 다룩겠습니다.

모든 Angular App은 기존에 AppModule이라는 루트 모듈을 하나 이상 보유하고 있습니다.

루트 모듈은 작은 응용 프로그램에서는 한 개의 모듈로 구성될 수 있지만, 대부분의 응용 프로그램에는 응용 프로그램 도메인, 워크 플로우 또는 밀접한 관계의 기능 등을 기준으로 결합된 코드들이 각각 모듈로 구성되어 있다.

Angular 모듈이라 함은 루트나 기능 여부에 상관없이 @NgModule decorator를 가지고 있는 클래스입니다.

> 데코레이터라고 함은 JavaScript 클래스를 수정하는 함수입니다. Angular는 메타 데이터를 클래스에 첨부하는 데 사용되는 데코레이터가 많이 있으므로 클래스의 의미와 작동 방식을 알고 있어야 합니다. 웹의 [데코레이터](https://medium.com/google-developers/exploring-es7-decorators-76ecb65fb841#.fwtb1wv1e)에 대해 자세히 알아보십시오.

NgModule is a decorator function that takes a single metadata object whose properties describe the module. The most important properties are:

declarations - the view classes that belong to this module. Angular has three kinds of view classes: components, directives, and pipes.

exports - the subset of declarations that should be visible and usable in the component templates of other modules.

imports - other modules whose exported classes are needed by component templates declared in this module.

providers - creators of services that this module contributes to the global collection of services; they become accessible in all parts of the app.

bootstrap - the main application view, called the root component, that hosts all other app views. Only the root module should set this bootstrap property.

Here's a simple root module:

```
app/app.module.ts
COPY CODE
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
@NgModule({
  imports:      [ BrowserModule ],
  providers:    [ Logger ],
  declarations: [ AppComponent ],
  exports:      [ AppComponent ],
  bootstrap:    [ AppComponent ]
})
export class AppModule { }
```
The export of AppComponent is just to show how to export; it isn't actually necessary in this example. A root module has no reason to export anything because other components don't need to import the root module.

Launch an application by bootstrapping its root module. During development you're likely to bootstrap the AppModule in a main.ts file like this one.

```
app/main.ts
COPY CODE
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app.module';

platformBrowserDynamic().bootstrapModule(AppModule);
```

####Angular modules vs. JavaScript modules
The Angular module — a class decorated with @NgModule — is a fundamental feature of Angular.

JavaScript also has its own module system for managing collections of JavaScript objects. It's completely different and unrelated to the Angular module system.

In JavaScript each file is a module and all objects defined in the file belong to that module. The module declares some objects to be public by marking them with the export key word. Other JavaScript modules use import statements to access public objects from other modules.

```
import { NgModule }     from '@angular/core';
import { AppComponent } from './app.component';
```

```
export class AppModule { }
```

Learn more about the JavaScript module system on the web.

These are two different and complementary module systems. Use them both to write your apps.


####Angular libraries
![](https://angular.io/resources/images/devguide/architecture/library-module.png)
Angular ships as a collection of JavaScript modules. You can think of them as library modules.

Each Angular library name begins with the @angular prefix.

You install them with the npm package manager and import parts of them with JavaScript import statements.



For example, import Angular's Component decorator from the @angular/core library like this:

```
import { Component } from '@angular/core';
```
You also import Angular modules from Angular libraries using JavaScript import statements:
```
import { BrowserModule } from '@angular/platform-browser';
```

In the example of the simple root module above, the application module needs material from within that BrowserModule. To access that material, add it to the @NgModule metadata imports like this.
```
imports:      [ BrowserModule ],
```
In this way you're using both the Angular and JavaScript module systems together.

It's easy to confuse the two systems because they share the common vocabulary of "imports" and "exports". Hang in there. The confusion yields to clarity with time and experience.

Learn more from the Angular modules page.
