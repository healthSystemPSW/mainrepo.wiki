### Branch naming convention

- feature/new-feature 
- bugfix/new-bugfix

Više reči se odvaja crticom. 

### Git Feature Branch Workflow

- Napraviti granu baziranu na develop-u za svaki feature i raditi na njoj
- Kada feature bude završen, rebase-ovati develop granu(najnoviju verziju sa origin-a) na feature granu i rešiti konflikte ukoliko ih ima
- Push-ovati feature **granu** na repozitorijum
- Otvoriti pull request za spajanje feature grane na develop
- Kada je pull request otvoren, scrum master i član devops tima koji je zadužen za to odobravaju ili odbijaju pull request nakon što odrade code review.


- za više inforamcija: https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow
- devops-tutorijal: [Git branch workflow - YouTube](https://www.youtube.com/watch?v=o2SNVWUDTUM)

### Conventional Commits

- Napomena: prefixi feat: i fix: se automatski dodaju pri kreiranja komita u zavisnosti od grane na kojoj se nalaze. U nastavku je opisana konvencija.
- Nazivi commit-a treba da poštuju konvenciju.

- ```
  <type>[optional scope]: <description>
  
  [optional body]
  
  [optional footer]
  ```

- Umesto <type> može stojati bilo šta od navedenog:

- ```
  fix:, feat:, chore:, docs:, style:, refactor:, perf:, test:
  ```

- Najčešće se koriste **feat:** i **fix:** prefiksi. **Feat** označava da se commit odnosi na novi feature, dok **fix** označava da se commit odnosi na ispravku baga. 

  

  #### Primeri:

- ```
  feat: added new feature
  fix: fixed a bag
  feat(auth): added authentication
  docs(spelling): changed something in documentation
  ```

za više inforamcija: https://www.conventionalcommits.org/en/v1.0.0-beta.2/



### 	Migriranje baze

- Pozicionirati se u folder ClassLib projekta, kroz Developer PowerShell u sklopu Visual Studio-a (nalazi se na dnu ekrana)

- Ukucati komandu: dotnet ef database update

- Napomena: Isto se može postići i kroz file explorer, pozicioniranjem u folder ClassLib projekta,

  shift + desni klik i otvoriti power shell, a potom ukucati istu komandu 

### Paketiranje

- Napomena: koristiti git bash za navedene radnje
- Napomena: obrisati stari repozitorijum i napraviti novi novom skriptom

- Napravljene su dve nove grane, **nuget/integration** i **nuget/hospital** i one služe samo za paketiranje i na njima će se uvek nalaziti najnovija verzija ClassLib-a. Kada radite na svojoj feature grani, i napravite izmenu u ClassLib projektu pa vam bude potreban novi nuget, potrebno je prebaciti se na nuget granu(u zavisnosti od tima integration ili hospital), odraditi **pull** te grane, zatim vratiti se na feature granu i odraditi **rebase** nuget grane i rešiti konflikte ukoliko ih ima. Zatim je potrebno vratiti se na nuget granu i odraditi **merge** feature grane na nuget granu. Potom će se ispisati poslednji tag sa verzijom nugeta (u zavisnosti od modula, npr. v1.1.1-beta za integration, odnosno v1.1.1-snapshot za hospital moduo). Potrebno je tagovati poslednji commit sa novom verzijom u zavisnosti od toga šta si pravio/la i koji si modul(ukoliko si pravio/la novi feature na integration modulu nova verzija bi bila v1.2.0-beta , tj. povećava se srednja verzija, a ukoliko je u pitanju bila ispravka baga, nova verzija bi bila v1.1.2-beta, tj. povecava se poslednja verzija). Tag se pravi komandom **git tag -a v1.1.2-beta**. Zatim se odradi push i tada se okida automatska akcija koja kreira novi nuget, i za otprilike 2 minuta će ta nova verzija moći da se koristi u API-ju.
- Napomena: nakon komande **git tag -a v1.1.2-beta** otvoriće se VIM editor, i potrebno je napisati ukratko šta ste dodali u novoj verziji. VIM editor se zatvara tako što se pritisne **ESC** i zatim **:wq**
- Napomena: prvi sledeći nugeti treba da budu verzionirani od 1.2.0-beta(odnosno 1.2.0-snapshot) jer su 1.1 verzije korišćene za testiranje
- Napomena: Pre nego što radite ovo proverite da li je neko drugi u procesu pravljenja jer je moguce da se stvari ponavljaju/verzije brkaju i trebalo bi da jedna instanca akcije bude pokrenuta u jednom trenutku