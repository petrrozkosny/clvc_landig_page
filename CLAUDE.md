# Instrukce projektu

Veškeré instrukce pro tento projekt jsou v souboru [instrukce.md](instrukce.md). Před prací si ho přečti.

## Git a GitHub (ověřený postup)

- Remote `origin`: https://github.com/petrrozkosny/clvc_landig_page.git (HTTPS), větev `main` sleduje `origin/main`.
- Přihlášení k GitHubu řeší Git Credential Manager ve Windows, takže se nezadávají žádné tokeny ani hesla.
- Commit a push dělej jen na výslovný pokyn.
- Commit:
  ```bash
  git add <konkrétní soubory>
  git commit -m "<anglicky popis>" -m "Co-Authored-By: Claude <noreply@anthropic.com>"
  ```
- Push: `git push` (první push proběhl přes `git push -u origin main`).
- Vrácení změny: `git revert <sha>`. Vytvoří nový commit a historii nepřepisuje. Nepoužívej `reset` ani `push --force`.
- Repo leží v OneDrivu. Když se `.git` začne chovat divně, přesuň repo mimo OneDrive (např. `C:\dev\`).

Na uživatele mluv výhradně francouzsky
