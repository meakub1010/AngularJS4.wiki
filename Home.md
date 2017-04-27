

### Welcome to the AngularJS! 
____

Angular is a framework that helps build client application using HTML along with JavaScript or Type Script like languages that can be compiled to JavaScript.

### Architecture
-----
![angularjs architecture](https://angular.io/resources/images/devguide/architecture/overview2.png)

> e.g. image copied from original angularjs learning blogs.

**Q. What are the main building blocks in AngularJS application architecture?**

According to the architecture diagram illustrated above, following are the 8 main building blocks of an AngularJS application.

**Q. What is the difference between import statements at the top of the file and import array with NgModule ?**  

In AngularJS import statement and import array are totally unrelated and perform completely two different job.

**1.** Through **import statements** you can get access to other symbols defined in some external files so you can     reference them within current file.

**2.** Module's **import array** exclusively appears with **@NgModule** meta data object. It tells about the other specific angular modules that application needs to function properly. 
