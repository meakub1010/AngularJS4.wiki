### Directives

***
The way you attach behavior to the elements. 
### Types
***


There are three different kinds of directives in Angular.  
1. **Components** - directives with the template. This is the most common of all three directives.
2. **Structural directives** - change the DOM layout by adding and removing DOM elements. The example of such directives is **NgFor** and **NgIf**.
3. **Attribute directives** - change the appearance or behavior of an element, component or another directive. The built-in **NgStyle ** directive is an example of attribute directives that can change the appearance of several elements.  



### Create an Attribute Directive 
***
`import { Directive, ElementRef, Input } from '@angular/core';`  

`@Directive({ selector: '[myHighlight]' })`  

`export class HighlightDirective {`  
`    constructor(el: ElementRef) {`  
`        el.nativeElement.style.backgroundColor = 'yellow';`  
`    }`  
`}`  

**Use:**  
`<p myHighlight>Highlight me!</p>`

**Notes on Code:** 
* **ElementRef** will be injected through the constructor so the code can access the DOM element. 
* **Directive** provides the functionality of the @**Directive**
* **Input** allows data to flow from the binding expression into the directive.

By the position of the property in the binding you can tell whether it needs **@Input** or not.  

`<p [myHighlight]="color">Highlight me!</p>`  


Here, the color property is on the **right side of the expression** belongs to the template's component. Template and component trust each other and no **@Input** decorator required.  
But 'myHighlight' property is an alias to the **HighlightDirective** not a property to the template's component. So they don't trust each other. So the directive property must need to carry **@Input** decorator.
