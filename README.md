# Prowadzenie dokumentacji rozwoju nowej usługi medycznej przy użyciu GIT i GitHub
---
## 1. Opis usługi medycznej oraz dokumentów stworzonych w projekcie
   - Opisana usługa polega na **odpłatnym** wynajmowaniu prywatnych karetek w celu szybszego przetransportowania pacjenta zza granicy czy pomiędzy placówkami medycznymi na terenie kraju.
   - Dokumenty znajdujące się w repozytorium przedstawiają rozszerzony opis usługi, plan wdrożenia jej na rynek z uwzględnieniem dat poszczególnych terminów. W repozytorium znajduje się również plan marketingowy wdrażany już na etapie przygotowywania usługi do rozpoczęcia działalności a także ankieta dla potencjalnych pacjentów oraz logo stworzone przez wybitnego artystę.
## 2. Instrukcje dotyczące pracy w repozytorium
   - **Pobranie repozytorium:**
     * Klonowanie repozytorium `git clone https://github.com/mpdw13/new_service_PD5549.git`
     * Przejście do lokalnego repozytorium`cd ~/../new_service_PD5549.git`
   - **Nawigacja po gałęziach:**
     * Sprawdzanie dostępnych gałęzi: `git branch -a`
     * Przełączanie się na istniejące gałęzie: `git switch <nazwa gałęzi>`
     * Pobranie najnowszych zmian ze zdalnego repozytorium: `git pull origin <nazwa gałęzi>`
     * Przegląd historii commitów: `git log --oneline`
     * Cofanie zmian do stanu sprzed commita: `git restore <nazwa pliku>` lub Cofanie z staging area do obszaru roboczego: `git restore -cached <nazwa pliku>`
     * Cofniecie zmian dokonanych w ostatnim commicie: `git revert <hash danego commita>`. **UWAGA!** Tworzy nowy commit odwracający.
## 3. Informacje o wykorzystanych poleceniach GIT
   - `git add .` - dodanie zmian z obszaru roboczego do indeksu
   - `git commit -m` - rewizja zmian z opisem tego co zostało dokonane
   - `git merge` - scalenie zmian wprowadzonych na gałęzi marketing do gałęzi głównej
   - `git branch` - utworzenie gałęzi marketing
   - `git config --global init.defaultBranch main` - konfiguracja gałęzi głównej dla nowo utworzonego repozytorium
   - `git init` -stworzenie repozytorium
   - `git status` - wyświetlenie statusu zmian w repozytorium w celu rozpoznania w jakim obszarze się znajdują
   - `git log` - wyświetlenie dokonanych rewizji i ich haszy
   - `git tag` - utworzenie tagu na ostatniej rewizji w celu zaznaczenia pierwszej wersji projektu usługi medycznej
   - `git switch` - przejście z jednej gałęzi na drugą
   - `git push` - wypchnięcie repozytorium lokalnego do zdalnego 
   - `git remote add origin git@github.com:mpdw13/new_service_PD5549.git` - połączenie repozytorium lokalnego z zdalnym za pomocą połączenia zdalnego z skonfigurowanym kluczem ssh
## 4. Napotkane problemy
   - Przy pierwszym wypchnięciu repozytorium lokalnego do zdalnego: 
     * *fatal: The current branch master has no upstream branch.*
   *To push the current branch and set the remote as upstream, use*

    *git push --set-upstream origin master*

   *To have this happen automatically for branches without a tracking*
   *upstream, see 'push.autoSetupRemote' in 'git help config'.*

### **Rozwiązanie:** 
Za pomocą polecenia: `git push -u origin master`

## 5. Opis trybu scalania:
   - W projekcie wystąpiło scalanie fast-forward dzięki temu że nie zostały żadne rewizje wprowadzone na gałęzi głównej podczas rozdzielenia, git szybko półączył obie gałęzie bez tworzenia nowego commita.
   - W GIT_7 wywołany był specjalnie konflikt który trzeba było rozwiązać przez co powstał dodatkowy commit opisujący scalenie.
   
   GIT wybrał szybsze scalenie ponieważ nie potrzebował teraz tworzyć nowego commita dzięki temu, że gałąź główna jest docelowym przodkiem tej scalanej.








