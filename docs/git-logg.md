# Git-logg

Klistra in utskrifter och svara på frågorna. Det här är din dokumentation av dagens arbete.

## 1. Utgångsläget

Skriv ut `git log --oneline --graph --all` direkt efter att du klonat. Klistra in här:

```
* 5a5841d (HEAD -> main, origin/main, origin/HEAD) Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit
```

## 2. Merge utan konflikt

Klistra in `git log --oneline --graph --all` efter merge:

```
*   dc5c900 (HEAD -> main, origin/main, origin/HEAD) Merge branch 'meny-nyheter'
|\
| * 19e54c1 (meny-nyheter) Add kanelbulle on menu
* | 67c5631 Add phone number
|/
* 80f70d6 Step 1
* 5a5841d Modul 5 i TypeScript med Vite
* 3804533 Add files via upload
* f7a13a4 Add files via upload
* c9a0075 Initial commit
```

Fråga: Vad är skillnaden mellan en _fast-forward_-merge och en merge som skapar en egen merge-commit? Svara med egna ord: A fast-forward merge simply moves the branch pointer forward without creating a new commit. A non-fast-forward merge generates a dedicated merge commit to preserve branch history.

## 3. Konflikten

Klistra in filen med konfliktmarkörerna, precis som den såg ut innan du löste den:

```
<<<<<< HEAD
Helger: 10–17
=======
Helger: 09–18
>>>>>> opening-hours-summer
```

Fråga: Vad betyder `<<<<<<< HEAD`, `=======` och `>>>>>>> grennamn`?

- <<<<<<< HEAD marks the start of the current branch’s version. ======= separates the two versions, while >>>>>>> branch-name marks the end of the incoming branch’s version.

Hur löste du den, och varför blev det så?

- I kept the current value (Helger: 10–17), removed all conflict markers, added the file, and committed the merge. This happened because both branches changed the same line differently.

## 4. Ångra

Vad är skillnaden mellan `git restore`, `git revert` och `git reset`? Vilken är säkrast när ändringen redan är pushad?

- restore is for discarding uncommitted files.
- revert is for discarding changes from a commit. (safest)
- reset is for discarding uncommitted and staged files.

## 5. Pull request

Länk till din pull request (på ditt eget repo): https://github.com/dainan78910jj/dainan-m5-dag09-git-grenar/pull/1

## 6. Reflektion

Vad är det värsta som kan hända om man kör `git push --force` på en gren som andra använder?

- The worst case is losting the new commits the branch owner newly uploaded.
