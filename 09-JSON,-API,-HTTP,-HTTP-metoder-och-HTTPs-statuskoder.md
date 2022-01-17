## Vad är JSON?  

JSON eller JavaScript Object Notation som det heter, är en öppen standard format som använder läsbar text för att sända dataobjekt som består av attributvärdespar. JSON filformatet används för att överföra strukturerad data över olika nätverksanslutningar.

Låt oss säga att jag har en ballong och du vill ha min ballong. Ett sätt att få det att hända skulle vara att faktiskt packa upp ballongen och skicka den till dig via post. Men en alternativ metod skulle vara att beskriva mina ballons attribut, vilket gör att du kan återskapa samma exakta ballong utan att behöva skicka den fysiska ballongen.

Min ballong kan ha en materiell egenskap av värde gummi . Det kan ha en färgattribut av värdet rött . Det kan ha en diameter attribut på värdet tio tum . Det kan ha ett gasattribut av värde helium . Dessa fyra attributvärdespar är tillräckligt för att du ska visualisera min ballong, eller hur?

Det är ganska mycket hur JSON fungerar när det överför data över Internet.

Men JSON var inte det första som använde attributvärdespar som ett sätt att överföra data via Internet. Den tekniskt kunniga bland dig kanske märker att det låter väldigt mycket som XML. Tja, som det visar sig, utför JSON och XML många av samma uppgifter. Så varför välja JSON över XML?

I dagens webb är asynkron lastning av data viktig. Med andra ord vill webbsidor kunna ladda nya data utan att behöva uppdatera hela sidan för att få den. Detta resulterar i en mjukare och mer gynnsam webbläsarupplevelse. JSON är utmärkt för att skicka och ta emot asynkron data eftersom det är enkelt och enkelt att använda.

En annan anledning är att JSON är mer läsbar än XML. Visst, det är lätt att vänja sig på XML när du har använt det för ett tag, men titta på en XML-fil kan vara överväldigande med alla dess taggar och verbositet. JSON är renare, lättare för nybörjare att förstå, och ganska flexibla med sina grundläggande datatyper.


Källa: _https://sv.tipsandtrics.com/what-is-json-layman-s-overview-760179_

## Vad är API?

API(Application Program Interface), är ett slags protokoll som används för att program (även kallat applikationer) enklare ska kunna prata med varandra. En slags tolk, som kommunikationen går genom.

> Exempel 1: En app hämtar information eller funktioner från en annan app.

Säg att du har en väderapp i din telefon. För att den ska kunna fungera måste den hämta väderprognoser. Kanske vänder den sig till SMHI:s webbapp. Väderappen kan förstås ha programmerats till att gå in på SMHI.se för att hämta informationen därifrån, ungefär som du eller jag själv kan göra. Men detta hade lätt kunnat leda till problem. Om SMHI ändrar sin hemsida till exempel. Appen är programmerad att hämta information från förstasidan, men informationen har flyttats till en annan sida.

Här är API en mer robust lösning. Eftersom väderappen är ett program kan den prata med SMHI:s API för att hämta ut data. Detta sker enligt API:ets regler (också kallat dokumentation) som säger ”så här ska du prata för att jag ska förstå” och ”så här förstår du det svar jag kommer skicka tillbaka”.

> Exempel 2. Ett program på datorn snackar med operativsystemet.

API:er finns inte bara på www, utan även i din dator. Exempelvis kommunicerar ditt ordbehandlingsprogram (t.ex. Word) med ditt operativsystem (t.ex. Windows) när du vill skriva ut något på din skrivare. Kommunikationen sker då via operativsystemets API.

Word säger ”Hallå Windows, jag vill skriva ut det här receptet på sötpotatissoppa”. Windows säger ”Okok, jag ska snacka med skrivaren” och beordrar sedan skrivaren att printa ut receptet.

API:er gör att program som är bra på en sak får göra just den saken. Windows är bra på att hantera flera program samtidigt och på att snacka med skrivaren. Word kan då koncentrera sig på att göra vad Word gör bäst, till exempel göra konstiga indrag i en text utan att man bett om det.

### Vad är öppna API:er?
Om ett program har ett öppet API så kan vem som helst använda sig av det i sina egna program. Som i det första exemplet med väderappen. Och API:er är ju lite som byggstenar, som kan användas tillsammans med varandra. Ju fler byggstenar som finns tillgängliga, desto fler grymma projekt kan byggas. Man kan till exempel tänka sig ett program som använder sig av SMHI:s API och Booli:s API för att visa vilket hus man bör köpa för att få flest soltimmar per år.

Källa: _https://www.tjejerkodar.se/blogg/vad-ar-api/_


## Vad är HTTP?

HTTP är ett kommunikationsprotokoll som används för att ladda webbsidor på Internet via World Wide Web (WWW). Med hjälp av HTTP kan din dator, smartphone, surfplatta eller annan enhet kommunicera med servrar så att din webbläsare kan läsa in innehållet (content) från olika hemsidor.

### Vad betyder HTTP?
HTTP betyder HyperText Transfer Protocol. Vi kan dela upp det i sina beståndsdelar:

* **Hypertext:** En text som har så kallade hyperlänkar (eller kort och gott ”länkar”) vilka kopplar ihop texten med andra texter. Den vanligaste användningen av hypertexter är på World Wide Web men de används även bland annat på intranät.
* **Transfer:** Ordet transfer i HTTP indikerar att det handlar om att skicka och ta emot information.
* **Protocol:** Ett protokoll är en slags överenskommelse mellan två eller fler enheter om hur kommunikationen ska gå till. För att HTTP ska fungera måste det finnas regler och det är det ”protocol” i namnet syftar på.

### När används HTTP?
HTTP används när en webbläsare (HTTP-klient) ska hämta innehåll från en webbserver. Vanligtvis handlar det om HTML-filer och bilder, men det kan även handla om andra typer av filer, till exempel video eller zip-filer.

Hela World Wide Web är uppbyggt av denna typ av nätverkskommunikation (samt det nyare protokollet HTTPS – se nedan). HTTP styr hur data hämtas och skickas mellan hemsidor och servrar runt hela världen. Man kan säga att HTTP fungerar som en slags sändare mellan din dator och den server som har informationen som eftersöks – en slags mellanhand.

### Vem använder HTTP?
Varje gång HTTP används finns det alltid två parter; en klient och en server:

* Klienten är vanligtvis en webbläsare, till exempel Safari, Chrome, Microsoft Edge eller Firefox.
* HTTP-server är mjukvara som finns på en webbserver. Denna webbserver kan i sin tur innehålla en eller flera webbsidor, till exempel genom webbhotell, VPS eller dedikerad server.

### HTTP-metoder

Så här använder klient och server HTTP steg för steg:

1. Du som användare anger en webbadress i adressfältet eller klickar på en länk i din webbläsare.
2. Klienten (webbläsaren) skickar en HTTP-förfrågan till en HTTP-server.
3. HTTP-servern tar emot förfrågan.
4. Servern bearbetar förfrågan.
5. Därefter skickar servern tillbaks ett HTTP-svar till klienten (webbläsaren).
6. Klienten (webbläsaren) tar emot svaret och visar innehållet på skärmen.

> I själva verket fungerar HTTP genom olika slags förfrågningar:

* GET: Klienten ber servern att skicka en viss fil, till exempel en HTML-sida eller en bild. Detta är det vanligaste HTTP-kommandot.
* HEAD: Klienten ber servern att berätta mer om innehållet utan att skicka över det.
* POST: Klienten ber servern att lagra viss information, till exempel i samband med uppladdning av fil eller då ett formulär skickas.
* PUT: Klienten laddar upp en fil på servern. Det kan hända att servern nekar förfrågan.
* DELETE: Klienten säger åt servern att ta bort en fil. Används nästan aldrig.
* TRACE: Klienten ber servern att skicka tillbaks förfrågan. Kan användas för att kontrollera ifall tredje part manipulerat den ursprungliga förfrågan.
* OPTIONS: Visar en lista över serverns samtliga HTTP-kommandon.
* CONNECT: Omvandlar förfrågan till en TCP/IP-tunnel, till exempel för att möjliggöra SSL/HTTPS.
* PATCH: Ett sätt att delvis byta ut innehållet i en fil på servern.

> Visste du att det endast är GET och HEAD som samtliga HTTP-servrar måste ha stöd för?


### HTTP statuskoder

HTTP statuskoder är koder som webbservrar använder som svar på en förfrågan från klienten (till exempel en webbläsare) som görs via HTTP-protokollet.

Fem kategorier av statuskoder
Den första siffran i statuskoden anger i vilken av de fem standardiserade kategorierna av respons som servern kan ge:

* **1xx:** Information – meddelandet mottaget. Processen fortsätter.
* **2xx:** Godkänt – meddelandet mottaget. Det har uppfattats och accepteras.
* **3xx:** Omdirigering (redirect) – ytterligare åtgärder är nödvändiga för att fullfölja förfrågan.
* **4xx:** Fel hos klienten – meddelandet innehåller fel eller kan inte fullföljas.
* **5xx:** Serverfel – meddelandet verkar vara OK men servern lyckas inte svara på det.


Vanliga HTTP-statuskoder
De två xx-en i listan ovan ersätts av nummer, vilka varierar beroende på vad exakt statusmeddelandet handlar om.

De vanligaste statuskoderna är:

* **200:** En vanlig statuskod som betyder att HTTP-förfrågan är OK och att det har accepterats av servern.
* ** 301:** Permanent omdirigering av klientens förfrågan till en annan URI (Uniform Resource Identifier). Denna kod används för att omdirigera trafik från en adress till en annan. Omdirigeringen kan ske internt på en sajt eller till en annan webbsida. Enligt 301 ska klienten använda den nya URI:n för framtida förfrågningar.
* **302, 303, 307:** Olika former av tillfällig omdirigering. Klienten ska enligt denna inte automatiskt vända sig till den nya URI:n för framtida förfrågningar.
* **403:** Korrekt förfrågan, men servern accepterar den inte. Detta kan inträffa om klienten inte har tillräckliga rättigheter för att komma åt servern.
* **404:** Målsidan kunde inte hittas.
* **500:** Internt serverfel. Detta felmeddelande är generellt och specificerar inte exakt vilken typ av fel det rör sig om.
* **503:** Servern kan inte hantera anropet, till exempel på grund av överbelastning eller för att servern håller på att uppdateras.
* **504:** Gateway timeout – uppstår på grund av ett nätverksfel där servern inte får tillräckligt med respons i tid från en annan server.

Källa: _https://topdog.nu/ordlista/http/_ 
_https://viseo.se/kunskapsbank/http-statuskoder/_




