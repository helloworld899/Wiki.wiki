## Vad är en dator?

Består av **processor, minne, lagring**.

Processor (CPU) = datorns hjärna som utför beräkningar:
-	Kan vara byggda på olika sätt, vilket kallas för olika sorters arkitektur.
-	Varje arkitektur har sin egen uppsättning instruktioner. 

Minne (RAM):
-	Dators minne-arbetsminne är väldigt snabbt men info försvinner när strömmen stängs av till datorn.
-	Mängden minne i datorn kan vara olika, 8GB eller 16GB.
-	Alla program man har ingång har laddats in till minnet. Och processer hämtar och lagrar info i minnet när du använder datorn.
-	Startar man för många program samtidigt kan ens dator bli långsam. Det kan bero på att ditt arbetsminne tagit slut.

Lagring = HDD (mekanisk hårddisk)/SSD (solid-state drive):
-	Dessa hårddiskar finns i datorn för att spara info som sparas en längre tid.
-	När din dator startar så läses info från HD till arbetsminnet.
-	När du sparar ditt arbete sparas det till HD.
-	I en modern laptop har du mellan 100GB och 500GB lagring. 
-	För o nackdelar: 
        SSD är mycket snabbare och drar mindre ström än HDD. 
        Men SSD håller inte lika längre i kvalité än HDD. HDD kan låter mer än SSD men är billigare än SSD avseende pris.
        Till skillnad från arbetsminnet så försvinner inte info från en HDD eller SSD.

Övrigt: 
-       En dator har flera interna och externa komponenter, ex:
        Grafikkort, nätverket, högtalare, mus etc. 


## Vad är ett OS?

Ett OS består av program drivrutiner och annan mjukvara som gör vår vardag enklare.
Drivrutiner är kod skriver för att datorn ska ha stöd för specifik hårdvara.
Alla exempel på hårdvara från tidigare presentationer kräver drivrutiner.
(Hårdvara, mjukvara, firmware).

Mjukvara är kod som lätt kod att skriva
Hårdvara är ....
Firmware är ....

Olika ex. på OS:
 *  Microsoft Windows
 *  Linux (Ubuntu)
 *  Apple OSX
 *  Apple iOS
 *  Android
 *  BSD (NetBSD körs ofta på disk/tvättmaskiner), OpenBSD, FreeBSD används utav PS4) = detta kommer vi inte titta så mkt på i kursen.


## Vad är Linux?

Linnux är en OS men andra kanske säger att tekniskt så är Linux bara en relativ liten men viktig del av ett OS.
-	Tekniskt sätt är Linux en kärna, skalet som användaren kan se.

* Det finns mer än 600 olika OS (distros) för Linux som man kan välja mellan.   
I vår klass har vi laddat ner senaste ver. av Ubuntu. Läs längre ner vid Linuxdistar.

Det pratas ofta om två olika områden gällande till OS:
-	Kernel-space = mjukvaran pratar med hårdvaran. 
-	User-space =
Kärnan är den som tar hand om resurshantering och partar med hårdvaran. 
User- space är det program presenternas för användaren. 

Linnux (vår kernel) är ett lager mellan vår hårdvara och alla program vi kör på datorn.

Linnuzkärnan innehåller alla drivrutiner och agerar schemanläggare (Scheduler) som säger till när vilket program får prata med processorn.

4 kärnor.

Linuxkärnan styr när processorn pratar minnet och när saker skrivs till hårddisken.

Linnux är open-source = öppen källkod vilket menas att vem som helst kan titta på koden och göra sina egna ändringar till den. Detta skiljer sig starkt…

## Vad är Linuxdistar?

En Linux distribution är en samling mjukvara som löser ett specifikt problem. En dist heter Ubuntu och ett av syften med den är att fler ska kunna byta från sina Windows- och Apple datorer.

Annan linuxdistribution är RedHat som många företag använder sig av på sina servrar. Mot en licenskostnad så kan du få support. 
CentOS är en annan dist. Exakt samma sak som RedHat fast utan licenskostnader och ”branding”. Så det är alltså en gratisalternativ till RedHat, men då också utan support. 
ScientificLinux gör samma sak som CentOS, men kommer utifrån CERN.

Skillnad mellan Ubuntu och RedHat/CentOS/ScientificLinux är att den förstnämnda främst är till för folks arbetsdatorer (ex. ha bra webbläsare, bra Office-paket, spela spel och titta på video) medan RedHat osv. är till för att köras på servrar (bra för att köra databaser, drifta hemsidor, låta servera video-filer samt musik).

I grunden gör de samma sak men det skiljer sig alltså hur det paketeras till användaren och vad som prioriteras i utvecklingen. 

## Licenser: GPL och MIT

Licenser bestämmer vad vi får göra med andras kod.

**GPL** betyder kort att om du gör ändringar och delar med dig av dessa ändringar till någon annan så måste du även ge dem källkoden.

**MIT** betyder att du får göra ändringar men du måste ej dela med dig av den ändrade källkoden. 

**Andra licenser**
* Apache Licence 
* Creative Commons 
* AGPL


