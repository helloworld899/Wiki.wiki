*Komma igång med Git, så börjar man?**
 


1. Skapa ett nytt repo och ha den public.  
    > En repository (repo) är en plats där det lagrar vår kod.
    > Git är decentraliserad då det finns repon på flera ställen med samma kod i. Man kan därför skapa ett repo lokalt på ens egna dator, och sedan ladda upp det till GitHub. Så rent tekniskt har man då en repo på ens dator och en repo hos GitHub som blir tillgängligt för andra. 

2. _Se bild nedan_     
* Första delen med Git kommandon är om man ska skapa ett helt nytt repo.   
* Den andra delen med Git kommandon är att om vi redan har ett repo lokalt så kan man ladda det upp det till GitHub.  
* Den tredje delen så kan man importera från andra versionshanteringssystem som Subversion, Mercurial eller TFS  
![](https://serving.photos.photobox.com/71352895bdad9679d0a1875d3916441b01b3d21c5b2ebf443b35ddaf38a32df56c7364e2.jpg)

3. Det man kan göra sedan är att öppna IntelliJ, skapa ett nytt projekt, och döp det till vad som helst.
    > Koda något litet.

4. Gå sedan tillbaka till Git (Ubuntu) och se till att du står i samma filmapp som du skapade din IntelliJ projekt.
    > Testa skriv in `tree`. Det kan hjälpa oss att visa oss vad vi har framför oss. 

5. Skriv `cat src/Main.java` för att kolla vad Main.java innehåller.  
Kommandot `cat` kan kombineras endast med filer och inte directories.

6. Gå tillbaka till webbläsaren så som bilden ovan visar och följ instruktionerna med att lägga till en README.md file.  
Kopiera `echo "# JavaGitDockerDemo" >> README.md` och klista in i terminalen. ENTER.  
Kör `ls` igen och då kan du se att en README.md file har skapats i mappen. 

7. Nästa steg är att skriva `git init` i terminalen.  
Terminalen kommer då skriva ut:  
   > Initialized empty Git repository in....  

   Var vaksam på att det slutet av katalogadressen nu har lagt till .git i `JavaGitDockerDemo/.git/`  

8. Kommando `ls -a` visar de dolda mapparna som har en punkt framför.

9. Kommando `git status` visar mer info.   
 ![](https://serving.photos.photobox.com/110634800f1ca183ab9c78b1f62b81c81bef8b30d88d68106cb29d28f5388b05f2d1c6d9.jpg)
    >  Exempelvis i detta fall att man kommer vara på branch **master**, inga commits ännu 
    >      (inte gjort något med repot än)  

10. Vi kan börja lägga till `git add README.md` till att bli en del av nästa commit. Skriv `git status igen`.   
![](https://serving.photos.photobox.com/230038916d8012edd26d03b303efe8e38f7157ff84d4ec0eeb8883030ee491485945786a.jpg)
> Man jobbar alltså i flera steg med Git. Vad man nu kan se är att README.md har lagts till git och lade till den i våran **staging area**.   
"Ändringar som kommer att bli comittade" är alltså --> new files: README.md  

11. Kör kommandot `git commit` för att spara den här informationen och just skapa en commit. Tryck ENTER.

12. Vi är då inne på GNU Nano. Vi ska då skriva ett commit meddelande. Vad är det för sorts ändring vi har gjort? Skriv det och spar filen genom att trycka ^X och sedan ENTER.  
> Nu står det att en fil har ändrats, och att en ny rad har lagts till. 

13. Kör `git status` och `git log` för att se ändringarna som gjorts.

14. Man kan även köra kommandot `git commit -m "first comment"` för att slippa skriva i texteditorn Nano och istället direkt comitta och skriva meddelande samtidigt. 

15. Nästa steg med kommandot `git remote add origin git@github.com:helloworld899/JavaGitDockerDemo.git` gör att vi lägger till en remote (med andra ord, var vill du skicka koden någonstans?).  
> För så som det ser ut just nu så finns det ingen anslutning till varandra med det som gjorts i Git hittills och i GitHub.  
> `git remote add origin ssh://git@github.com:helloworld899/JavaGitDockerDemo.git` för att vi lägger till en remote/en adress till en plats vi vill skicka information till.
> Det ska alltid vara SSH för att ladda upp. 

16. Sista steget är att vi gör en Push. Push laddar upp koden.  
`git push -u origin main`  
> Vi har härmed lagt upp README filen men inte lagt upp vår kod ännu.

17. Vi gör om samma steg igen som i steg 10. och lägger till resten som är rödmarkerade. Kör sedan Git status igen. Kör sedan steg 11 igen osv. 


***

# Redigera sin wiki genom Git (Git clone)

1. Vi klonar ett repo första gången genom att skriva 
> `git clone git@github.com:helloworld899/Wiki.wiki.git` (ssh)

2. Det har nu laddats ner en mapp lokalt som heter **Wiki.wiki**.  
Med `ls` kan man se allt som laddats ner från vår egna wiki. 

3. Skriv `nano <filnamn.md>` för att kunna börja redigera och sedan spara.

4. Skriv sedan `git status` för se ändringarna.

5. `git commit` alternativt `git commit -m "textmeddelande"` för att committa. 

6. `git status`

7. `git push` för att skicka upp ändringen till GitHub.

Klart.

## Ändringar på IntelliJ

1. Hitta mappen där du laddade ner din wiki.

2. Högerklicka på en av md.filerna du vill ändra och öppna filen med IntelliJ. 

3. Alternativt att du i mappen skapar en tom txt.fil och öppnar i IntelliJ.   
Tips är att skriva ````shell```` och då hjälper IntelliJ att förlägga och strukturera din kod.


***

# Ladda ner andras repon (utan att göra ändringar i dem)

1. Kopiera HTTP adressen för den repon du vill ladda ner.

2. Gå till terminalen (ex. Ubuntu) och skriv `git clone https://github.com/zocom-bjorn-pettersson/CAWS21.wiki.git`.   
> Tänk på att skriva wiki före .git i adressen. Terminalen kommer inte heller efterfråga någon SSH nyckeln eller nåt annat då detta är en publikt repo, vem som helst kan ladda ner det. 

## Ladda upp andras repos

Efter stegen 1 och 2 ovan kan du börja med:

1. Skapa ett tomt repo.

2. Skriv in ` git remote add origin git@github.com:helloworld899/---namnpårepo---.git`   
    > Vid meddelande `fatal: remote origin already exists` så betyder det att det krockar 
    med en annan repo med samma namn. Då måste man sätta rätt url på rätt repo genom att 
    skriva `git remote set-url origin git@github.com:helloworld899/---namnpårepo---.git`

3. `git branch -M main`   

4. `git push -u origin main` 

KLART.

***

# Arbeta med grenar i filarkivet
_Källa: http://www.uedata.com/sv/teknik/gitman_

Innehållet i filarkivet utgörs hittills av de filer som finns efter att du i tur och ordning överlämnat ett antal ändringsmängder till filarkivet. Ett annat sätt att uttrycka detta är att det finns ett enda punkt där du gör ändringar i filarkivet och det finns en entydig stegvis väg från ett tomt filarkiv till det läge filarkivet nu befinner sig i och som du nu utvecklar.
Ibland finns det goda skäl att samtidigt bedriva utvecklingen på flera punkter i filarkivet. Varje sådan utvecklingspunkt sägs ligga på en separat gren i filarkivet. Ofta finns det då en gren som anses vara den huvudsakliga utvecklingsvägen mot framtiden. Den grenen kallas ofta för stam (på engelska: trunk) och andra grenar börjar ofta på stammen. Vanliga skäl för att ha grenar från stammen är att vi vill

* Experimentera med något nytt: Vi vill separera experimentella ändringar från utvecklingens huvudspår så vi lätt kan kassera dess experiment utan att för evigt spara historiken för dessa tillsammans med de utvecklingssteg som behålls för framtiden på stammen.   
* Underhålla något gammalt: Vi vill sprida en viss version av vårt projekt och därefter ha möjlighet att göra fixar på denna (gamla) version utan att blanda ihop dessa fixar med huvudutveckligen på stammen där problemet kan ha en helt annan lösning.

## Git branch
För att visa alla grenar som finns i filarkivet så använder du kommandot "git branch". I listan som då visas finns en stjärna framför namnet på den aktuella grenen på vilken du befinner dig. I ett git-arkiv finns alltid en gren som heter master. Du bör använda den som stam i dina filarkiv. För att skapa en ny gren med namnet GRENNAMN som börjar där du för tillfället står så använder du kommandot "git branch GRENNAMN".   

Om en gren har tjänat ut sitt syfte och du inte längre vill ha kvar den ens för referensändamål så kan du ta bort den med "git branch -d GRENNAMN" eller "git branch -D GRENNAMN". Skillnaden mellan dessa två alternativ är att "-d" har en automatiskt kontroll som gör att den bara fungerar om alla ändringsmängder som ingår i grenen även ingår i någon annan gren och borttagningen av grenen därför inte medför att några ändringar går förlorade. Om du istället väljer att använda "-D" så sker ingen sådan kontroll. Alla ändringar som finns endast på grenen du tar bort försvinner därför helt. Tänk efter noga innan du använder detta.   

För att visualisera vilka grenar som finns är det praktiskt att använda programmet "gitk". Normalt visas dock bara den aktuella grenen. För att se alla grenar kör du "gitk --all".

## Git checkout
För att byta från en utvecklingsgren till en annan så använder du kommandot "git checkout GRENNAMN". Detta är i det stora hela rakt fram men det underlättar ibland att förstå mer i detalj vad som händer när du byter gren. Till att börja med måste du då ha klart för dig att GRENNAMN i checkout-kommandot avser den senast överlämnade ändringsmängden (senaste "commit") för grenen ifråga. Detta kallas grenens huvud. Betydelsen av att byta till en annan grens huvud är därför entydig om du inte har gjort några ändringar i det aktuella trädet och den aktuella ändringsmängden är tom. Det aktuella trädet är då identiskt med den nuvarande grenens huvud och checkout-kommandot ändrar bara det aktuella trädets innehåll mellan de olika grenarnas huvud.   

Vad händer vid checkout om trädet inte är rent git stash och git pop (på samma gren) Markeringslistan är gemensamma för alla grenar. Listan över vilka filer som följs är gemensam för alla grenar. checkout av tag eller commitid kräver git branch för ändringar.   

## Git merge
Automatically commits if ok git reset --hard HEAD git reset --hard ORIG_HEAD
***



# Git kommando 

`git init` = Skapar en tom git-repository i mappen man vill ha den (typiskt mappen man har sin källkod i). ***

`git add` = Lägger till filen till repositorit    ***
> `add` används för att säga "vad ska vara en del av nästa commit?"

`git commit` = Gör en commit till repositorit ***

`git branch` = Skapar en branch/Listar alla branches  
En branch är alltid kopplad till en remote.   
 - `switch` = byter branches 

`git remote` = Kopplar lokalt repo till github repo så datorn vet var den ska skicka ändringar

`git pull` = Hämtar gjorda ändringar till lokalt repo från Github  ***

`git push` = Pushar gjorda commits till github  ***

`git status` = Visar vilka filer som har gjorts ändringar i, och vilka man valt ska läggas till git om man pushar  ***

`git log` = Visar commit loggar  ***

`git merge` = Slår ihop två stycken branches till en

`git clone` = Klonar ett repo från github  ***

`git show ` = visar detaljer om den senaste comitten 

`git blame <FILNAMN>` = Du får en radvis listning av filen FILNAMN med information om vem som skrivit varje rad och vilket datum respektive rad har lagrats in i filarkivet.

`git diff` = Kollar skillnaden mellan commits, filer och branches

`git diff --cached` = Kollar skillnader mellan den aktuella ändringsmängden och den senast lagrade versionen i filarkivet 

`git checkout` = Byter till en annan branch/Skapar ny branch och byter till den branchen

`git rebase` = Tar bort mina ändringar och lägger på ändringar i given branch och lägger på mina ändringar ovanför igen

`nano .gitignore` = skapas en fil där man skriver namnet på den filen man vill ignonera. 

`grep` = print lines matching a pattern
> Exempelvis:  `grep Scanner src/JavaTest.java`

`rebase` = reapply commits on top of another base tip

