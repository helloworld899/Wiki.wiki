### Hur går man tillväga?

1. Besöka denna sida [SSH nycklar](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

2. Kopiera bara den delen som är markerad med public: Your public key has been saved in **/c/nsfs/delta/.ssh/id_xxxxxx.pub**

3. Skriv in cat /c/nsfs/delta/.ssh/id_xxxxxx.pub

4. Kopiera sedan den långa texten in på GitHubs settings --> SSH and GPG Keys


* Tänk på att SSH nycklar som skapas i en viss terminal endast fungerar för den terminalen.  
Därför behöver man skapa SSH nyckel för Ubuntu, GitBash seperatat. Det går dock att skapa en gemensam SSH nyckel för alla men det är mer klurigare att ordna.



***  


### Om SSH

SSH (Secure Shell) är ett protokoll och program som är till för att göra säkra anslutningar över nätverk. Den första versionen kom 1995, och föregångaren till SSH är telnet. En av de stora skillnaderna mellan SSH och telnet är att SSH-anslutningar är krypterade.

SSH används mycket ofta i Linux-miljöer, och används också ofta med Git.

Med SSH har du inget användarnamn, egentligen. Vad du har är en publik och en privat nyckel. Den publika nyckeln används för att kryptera information, och den privata används för att dekryptera information. Om du har den privata nyckeln har du rätt att logga in på platser.

- Den publika nyckeln får du dela med dig till vem som helst
- Den privata nyckeln ska du hålla hemlig

Vad vi ska göra är att generera ett nyckelpar - en privat och en publik nyckel.

Den privata kommer sparas på vår dator, och den publika kommer vi ladda upp på GitHub för att att autentisera oss mot GitHub.

Läs mer här: https://docs.github.com/en/authentication/connecting-to-github-with-ssh