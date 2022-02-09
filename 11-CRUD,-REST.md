# Vad är CRUD?
Create, Read, Update, och Delete (CRUD) är de fyra grundläggande funktionerna som modeller mest borde kunna göra.  
 
När vi bygger API:er vill vi att våra modeller ska tillhandahålla fyra grundläggande typer av funktionalitet. Modellen måste kunna skapa (create), läsa (read), uppdatera (update) och ta bort resurser (delete).   

CRUD-paradigmet är vanligt vid konstruktion av webbapplikationer, eftersom det ger ett minnesvärt ramverk för att påminna utvecklare om hur man konstruerar fullständiga, användbara modeller. Låt oss till exempel föreställa oss ett system för att hålla reda på biblioteksböcker. I denna hypotetiska biblioteksdatabasen kan vi föreställa oss att det skulle finnas en booksresurs som skulle lagra bookobjekt. Låt oss säga att bookobjektet ser ut så här:  

```
“book”: {
  "id": <Integer>,
  “title”: <String>,   
  “author”: <String>,
  “isbn”: <Integer>  
}  
```


För att göra detta bibliotekssystem användbart skulle vi vilja se till att det fanns tydliga mekanismer för att slutföra CRUD-operationerna:

Skapa — Detta skulle bestå av en funktion som vi skulle anropa när en ny biblioteksbok läggs till i katalogen. Programmet som anropar funktionen skulle ge värdena för “title”, “author”, och “isbn”. Efter att den här funktionen har anropats bör det finnas en ny post i booksresursen som motsvarar denna nya bok. Dessutom tilldelas den nya posten en unik id, som kan användas för att komma åt den här resursen senare.

Läs — Detta skulle bestå av en funktion som skulle anropas för att se alla böcker som för närvarande finns i katalogen. Detta funktionsanrop skulle inte ändra böckerna i katalogen - det skulle helt enkelt hämta resursen och visa resultaten. Vi skulle också ha en funktion för att hämta en enskild bok, för vilken vi skulle kunna tillhandahålla titel, författare eller ISBN. Återigen, denna bok skulle inte ändras, bara hämtas.

Uppdatering — Det bör finnas en funktion att anropa när information om en bok måste ändras. Programmet som anropar funktionen skulle tillhandahålla de nya värdena för “title”, “author”, och “isbn”. Efter funktionsanropet skulle motsvarande post i booksresursen innehålla de nya fälten som tillhandahålls.

Ta bort — Det bör finnas en funktion att anropa för att ta bort en biblioteksbok från katalogen. Programmet som anropar funktionen skulle tillhandahålla ett eller flera värden ( “title”, “author”, och/eller “isbn”) för att identifiera boken, och sedan skulle denna bok tas bort från booksresursen. Efter att den här funktionen har booksanropats bör resursen innehålla alla böcker som den hade tidigare, förutom den som just tagits bort.

# CRUD och REST

I en REST-miljö motsvarar CRUD ofta HTTP-metoderna POST, GET, PUT respektive DELETE. Dessa är de grundläggande delarna av ett beständigt lagringssystem.

**Skapa**  
För att skapa resurser i en REST-miljö använder vi oftast HTTP POST-metoden. POST skapar en ny resurs av den angivna resurstypen.  
Efter lyckat skapande bör servern returnera en rubrik med en länk till den nyskapade resursen, tillsammans med en HTTP-svarskod på 201 (CREATED).

**Läsa**  
För att läsa resurser i en REST-miljö använder vi GET-metoden. Att läsa en resurs bör aldrig ändra någon information - den ska bara hämta den.  
Om du anropar GET på samma information 10 gånger i rad bör du få samma svar på det första anropet som du får vid det sista anropet.

GET kan användas för att läsa en hel lista med objekt. Exempelvis:  

Request:

GET http://www.myrestaurant.com/dishes/
Response: Status Code - 200 (OK)

Body -
```
{
  "dishes": [
  {
    "id": 1,
    "name": “Spring Rolls”,
    "price": 6
  },
  {
    "id": 2,
    "name": “Mozzarella Sticks”,
    "price": 7
  },
 ...
  {
    "id": 1223,
    "name": “Avocado Toast”,
    "price": 8
  },
  {
    "id": 1224,
    "name": “Muesli and Yogurt”,
    "price": 5
  }
 ]
}
```

GET-förfrågningar kan också användas för att läsa ett specifikt objekt, när det idär specificerat i begäran:  

Begäran:  

> GET http://www.myrestaurant.com/dishes/1223   
> Svar: Statuskod - 200 (OK)

Efter denna begäran har ingen information ändrats i databasen. Objektet med id1223 har hämtats från dishesresursen och inte ändrats.  
När det inte finns några fel kommer GET att returnera HTML eller JSON för den önskade resursen, tillsammans med en 200 (OK) svarskod.  
Om det finns ett fel kommer det oftast att returnera en 404 (NOT FOUND) svarskod.


Källa: [What is Crud? - CodeAcademy](https://www.codecademy.com/article/what-is-crud)