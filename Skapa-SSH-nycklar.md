### Hur går man tillväga?

1. Besöka denna sida [SSH nycklar](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

2. Kopiera bara den delen som är markerad med public: Your public key has been saved in **/c/nsfs/delta/.ssh/id_xxxxxx.pub**

3. Skriv in cat /c/nsfs/delta/.ssh/id_xxxxxx.pub

4. Kopiera sedan den långa texten in på GitHubs settings --> SSH and GPG Keys


* Tänk på att SSH nycklar som skapas i en viss terminal endast fungerar för den terminalen.  
Därför behöver man skapa SSH nyckel för Ubuntu, GitBash seperatat. Det går dock att skapa en gemensam SSH nyckel för alla men det är mer klurigare att ordna.