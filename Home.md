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