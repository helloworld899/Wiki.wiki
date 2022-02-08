# Vad är Spring?
Spring är ett applikationsramverk som syftar till att underlätta all form av applikationsutveckling. Det tillhandahåller verktyg för att bygga webbtjänster (SOAP och REST etc.), data access (prata med diverse databaser) m.m. 

Säg t.ex. att du ska bygga en REST service som tar emot ett HTTP-anrop, slår upp något i databasen och skickar tillbaka detta. Att försöka koda det från grunden istället för att använda de inbyggda funktionerna i ett ramverk skulle göra att du fick skriva sanslöst mycket väldigt avancerad kod. Med Spring kan du skära ner arbetsbördan.

Spring sköter infrastrukturen så att du kan fokusera på din applikation.


# Spring MVC
MVC är förkortning av (Model, View, Controller design pattern). I denna kurs har vi jobbat med Controller.  
- View kan få tillgång till modellen men det sker oftast genom en controller. När vi gör en förfrågan (request) genom vår controller för att få tillgång till vår modell. View går normaltvis inte direkt emot vår databas eller modell. 

## RequestMapping
Allt inom Spring MVC är associerad med en RequestMapping och det gäller 
URL, och den typen av request som vi gör till vår applikation. 

## Spring och Maven
En av anledningarna Spring vill att man använder sig av Maven är på grund av transitivt dependencies som är nödvändig till att köra projekt. 
- I kursen har vi använt oss av Spring Web dependency.
