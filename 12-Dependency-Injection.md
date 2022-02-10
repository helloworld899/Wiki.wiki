# Vad betyder DI?

Dependency Injection är en grundläggande aspekt av Spring-ramverket , genom vilken Spring-containern "injicerar" objekt i andra objekt eller “dependencies”. Enkelt uttryckt tillåter detta lös koppling av komponenter och flyttar ansvaret för att hantera komponenterna över till containern.

Dependency or dependent means relying on something for support. Like if I say we are relying too much on mobile phones than it means we are dependent on them.  
So before getting to dependency injections, first let’s understand what a dependency in programming means.

When class A uses some functionality of class B, then its said that class A has a dependency of class B.

In Java, before we can use methods of other classes, we first need to create the object of that class (i.e. class A needs to create an instance of class B).

**So, transferring the task of creating the object to someone else and  
 directly using the dependency is called dependency injection.**

There are basically three types of dependency injection:  
* `constructor injection: the dependencies are provided through a class constructor.   (denna har vi gått igenom kursen)`
* setter injection: the client exposes a setter method that the injector uses to inject the dependency.   
* interface injection: the dependency provides an injector method that will inject the dependency into any client passed to it. Clients must implement an interface that exposes a setter method that accepts the dependency.