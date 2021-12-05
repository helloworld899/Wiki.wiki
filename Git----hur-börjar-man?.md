Komma igång med Git, så hur gör man?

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




