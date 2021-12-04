## Vad är Docker? 
Det är annat sätt att göra vitalisering med hjälp av containers. 

För Docker finns det två viktiga delar:
* containers  
Informationen i en container försvinner när vi tar bort den eller när vi stänger av den.  
Tar du bort en container av en image så försvinner bara containern, inte imagen.  
Du kan även starta flera "Ubuntus" eller andra program parallellt.  

* images  
En image är som en paketerad program och innehåller all information för att köra det program som vi är ute efter. Ex. [https://hub.docker.com/](https://hub.docker.com/).  
 En image kan vara jätteliten eller jättestor. 
> kör man exempelvis `docker images` så kan man se vilka images man har laddat ner.

### Inne på Docker appen

1. Man kan på Images starta just en "image" genom att klicka run, det som händer då är att vi använder den imagen för att skapa en ny container.

2. Därefter slumpas namn helt automatiskt när man går in i Container. 

3. När den nya container är skapad man kan öppna ett nytt CLI genom att klicka på den. 
När man startar CLI:t så är man inne i den container som körs, och på så vis har man vitualisering, den är isolerad från Windows och andra OS.

Till skillnad från Windows Ubuntu som innehåller mycket saker som är förberedda åt oss, där promptern är snällare och skriver vilken användare som är inloggad osv så är man med Ubuntu Container inloggade som root, vi är alltså superanvändaren direkt och att den containern är otrolig nerskalad.

* Man kan även i Ubuntus terminal skriva `docker ps` eller `docker ps -a` för att se vilka images som är igång eller ej.

### Varför är Docker bra?








***

### Kommandon

> Skriver man `docker ps` i Ubuntu terminalen så kan man se vilka docker containers som är igång.

> Precis som `ls -as` där man kunde se dolda filer/mappar, så kan man göra samma sak med kommandot `docker ps -a` för Docker. 

> `docker rm + <CONTAINER ID>` = gör att man kan ta bort container.

> `ls`

> `pwd`

> `id` = för se ens användare ID

> `whoami` = root

> `apt`  
Ex. `apt install tree`  
Vid felmeddelanden så behöver man uppdatera, skriv då `apt update` och testa därefter igen med `apt install tree`


