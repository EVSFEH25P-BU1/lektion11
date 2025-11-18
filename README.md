---
author: Lektion 11
date: MMMM dd, YYYY
paging: "%d / %d"
---

# Lektion 11

God morgon!

## Dagens agenda

1. Frågor och repetition
2. Projektbygge: blogg
3. Eget arbete med handledning

---

# Fråga

Har en fullständig kod med API, JS och SQL. Kan du gå igenom hur man gör för att "starta" den så att man kan testa koden? Med alla kommandon som behövs osv. Får inte igång det..

# Svar

Det är egentligen bara två saker: starta databasen och starta API:et:

```bash
# Starta databas container
docker start <container>

# Navigera till projektet
cd <project>
node main.js
```
