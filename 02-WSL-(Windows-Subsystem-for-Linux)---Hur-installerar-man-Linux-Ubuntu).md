Hur installerar man Linux på datorn?

1. Gå in via Windows Powershell via Windows sökning.
2. Skriv in ”**wsl –install**” ELLER ”**wsl --install -d Ubuntu**”.
3. Vid info om privilegiehöjning, så högerklicka på Windows Powershell för att köra som administratör och skriv in samma text från steg 2. för att installera wsl. 
4. Efter installation måste datorn startas om för att ändringarna skall träda i kraft. 
5. Vid felmeddelande: _WslRegisterDistribution failed with error: 0x80370102_
så bör man öppna BIOS --> gå till Settings och se till att **Hyper-V** är tillgänglig (från Disable to Enable). För att komma in på BIOS måste vi starta om datorn och därefter slå på funktionaliteten VT-d och VT-x.
6. När allt är klart så är appen Ubuntu skapad på datorn.
7. Öppna Ubuntu och skapa ett användarnamn och lösenord.
Lösenordsprompter ger ingen visuell feedback i Linuxterminaler. Därför ser man ingenting när man skriver. Det är viktigt med små och stora bokstäver i Linnux (case sensitive). 

*På Mac datorer har man redan något som heter Terminal och behöver därför inte göra dessa steg ovan.


***

**Bios** användes förr vid start av Windows genom att trycka F10, F12 eller annan knapp. BIOS är en liten mjukvara som körs alltså innan operativsystemet och står för BASIC INPUT OUTPUT SYSTEM. 

**UEFI** används på senare år istället och är samma sak som BIOS fast med lite nyare teknik. 

**Vad är Powershell?**
PowerShell är en plattformsoberoende lösning för uppgiftsautomatisering som består av ett kommandoradsgränssnitt, ett skriptspråk och ett ramverk för konfigurationshantering. PowerShell körs på Windows, Linux och macOS.