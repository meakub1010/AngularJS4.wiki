### Directives

***
The way you attach behavior to the elements. 
### Types
***


There are three different kinds of directives in Angular.  
1. **Components** - directives with the template. This is the most common of all three directives.
2. **Structural directives** - change the DOM layout by adding and removing DOM elements. The example of such directives is **NgFor **and **NgIf**.
3. **Attribute directives** - change the appearance or behavior of an element, component or another directive. The built-in **NgStyle ** directive is an example of attribute directives that can change the appearance of several elements.  



### Create A Directive 
***
`import { Directive, ElementRef, Input } from '@angular/core';`  

`@Directive({ selector: '[myHighlight]' })`  

`export class HighlightDirective {`  
`    constructor(el: ElementRef) {`  
`        el.nativeElement.style.backgroundColor = 'yellow';`  
`    }`  
`}`  
