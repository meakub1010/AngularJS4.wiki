

### Welcome to the AngularJS! 
____

Angular is a framework that helps build client application using HTML along with JavaScript or Type Script like languages that can be compiled to JavaScript.

### Architecture
-----
![angularjs architecture](https://angular.io/resources/images/devguide/architecture/overview2.png)

> e.g. image copied from original angularjs learning blogs.

**Q. What are the main building blocks in AngularJS application architecture?**

According to the architecture diagram illustrated above, following are the 8 main building blocks of an AngularJS application.

**1.** **Modules** -  By nature angular apps are modular. AngularJS has its own modularity system called **Angular Modules or NgModules**. Each angular application has at least only one module called root module conventionally named as 
**AppModule**. This is what the code for a simple app module look like 

`import { NgModule }      from '@angular/core';`  
`import { BrowserModule } from '@angular/platform-browser';`  
`@NgModule({`  
  `imports:      [ BrowserModule ],`  
  `providers:    [ Logger ],`  
  `declarations: [ AppComponent ],`  
  `exports:      [ AppComponent ],`  
  `bootstrap:    [ AppComponent ]`  
`})`  
`export class AppModule { }`  

**2.** **Components** - in AngularJS controls the views. Component is defined as a class with export keyword and with the decorator @Component. Code for the component look like below

`import { Component, OnInit } from '@angular/core';`  
 `import { Hero } from './hero';  `  
 `import { HeroService } from './hero.service';  `  
`@Component({  `  
 `   selector: 'my-dashboard',  `  
  `  styleUrls: ['./dashboard.component.css'],  `  
   ` templateUrl: './dashboard.component.html',  `  
`})  `  
`export class DashboardComponent implements OnInit {   `  
 `   heroes: Hero[] = [];  `  
  `  constructor(private heroService: HeroService){  `  
   ` } `  
    `ngOnInit(): void {  `  
     `   this.heroService.getHeroes()  `  
      `      .then(heroes => this.heroes = heroes.slice(1, 5));  `  
    `}  `  
`}`  


**3.** **Templates** - is a form of HTML work as the companion of components that tells angular how to render the component.

**4. Metadata** - Role of metadata in angular is very crucial. Through metadata you tell angular about a class. Unless you specify in metadata a class in angularjs is simply a JavaScript class. For example - if you need to consider a class as component, you must use @Component decorator and provide the selector, template/templateUrl information and more as follows.

`import { Component } from '@angular/core';`  
`@Component({`  
`    selector: 'my-dashboard',`  
`   styleUrls: ['./dashboard.component.css'],`  
`    templateUrl: './dashboard.component.html',`  
`})`  
`export class DashboardComponent{ `  
`    constructor(){ }`  
`}`  

**5. Data binding** - Mechanism that helps coordination between part of the template and part of the component. For example -
`<li>{{hero.name}}</li>`    
Above interpolation display component's hero.name property inside \<li> element.    

`<hero-detail [hero]="selectedHero"></hero-detail>`    
Above **property binding** bind selectedHero to the hero property of the hero-detail component.
 
**Event binding** 
`<li (click)="selectHero(hero)"></li> ` 
above binding statement call component's selectHero method. 

**6. Directives** - A directive is a class with **@Directive** decorator. A component is also a directive with a template; a **@Component** decorator is actually a directive extended with template oriented features.  

`export interface Component extends Directive {`  
`}`  

**7. Services** -  Service is a broad category encompassing any value, function or features that your application needs. 
A service is typically a class that serve a narrow well defined purpose and do some thing specific very well.

**8. Dependency Injection** - is a way to supply a new instance of a class with the full formed dependencies to it. Angular dependency injection to provide new components with the services they need.  

`constructor(private service: HeroService) { }`  

looking at the constructor angular know that the component above needs the HeroService. So when angular creates a component it first asks an injector for the services that the component requires.  


**Q. What is the difference between import statements at the top of the file and import array with NgModule?**  

In AngularJS import statement and import array are totally unrelated and perform completely two different job.

**1.** Through **import statements** you can get access to other symbols defined in some external files so you can     reference them within current file.

**2.** Module's **import array** exclusively appears with **@NgModule** meta data object. It tells about the other specific angular modules that application needs to function properly. 
