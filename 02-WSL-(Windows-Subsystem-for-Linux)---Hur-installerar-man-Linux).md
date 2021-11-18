Hur installerar man Linux på datorn?

1. Gå in via Windows Poweshell.
2. Skriv in ” wsl –install” ELLER ”wsl --install -d Ubuntu”.
3. Vid info om privilegiehöjning, så högerklicka på Window Powershell för att köra som administratör och skriv in samma text från steg 2. för att installera wsl. 
4. Efter installation måste datorn startas om för att ändringarna skall träda i kraft. 
5. Vid felmeddelande: _WslRegisterDistribution failed with error: 0x80370102_
så bör man öppna BIOS --> gå till Settings och se till att **Hyper-V** är tillgänglig (från Disable to Enable).
