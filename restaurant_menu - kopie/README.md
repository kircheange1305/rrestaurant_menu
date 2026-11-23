# Jídelní lístek restaurace

Tento projekt jsem vytvořila jako závěrečnou práci v kurzu ENGETO Web Developer.

Jedná se o jednoduchou webovou aplikaci pro zobrazení jídelního lístku restaurace. Návštěvníci si mohou prohlížet jednotlivé kategorie a nabídku jídel včetně popisu a ceny.

Součástí aplikace je také administrace, kde se správce může přihlásit a přidávat nová jídla, upravovat stávající nebo je mazat.

Při tvorbě projektu jsem použila:
- Node.js a Express.js
- PostgreSQL pro ukládání dat
- EJS pro zobrazování stránek
- HTML a CSS pro vzhled a responzivní zobrazení
- Express Session pro přihlášení správce

## Příprava databáze

1. V PostgreSQL vytvořte databázi s názvem `menuapp`.
2. V DBeaveru se připojte k této databázi a otevřete soubor `seed.sql`.
3. Spusťte celý SQL skript pomocí **SQL Editor → Execute SQL Script**.

Skript vytvoří potřebné tabulky (`categories`, `menu_items`, `admins`) a vloží do nich ukázková data.

## Spuštění projektu

1. Otevřete projekt ve VS Code.
2. V terminálu spusťte:

   ```bash
   npm install
   ```

3. Ve složce projektu vedle `app.js` vytvořte soubor `.env`:

   ```dotenv
   PGHOST=localhost
   PGPORT=5432
   PGDATABASE=menuapp
   PGUSER=postgres
   PGPASSWORD="vase_heslo_do_postgresql"
   SESSION_SECRET=vygenerovana_hodnota
   ```

4. Doplňte své přihlašovací údaje k PostgreSQL.

   Pro vytvoření hodnoty `SESSION_SECRET` můžete použít:

   ```bash
   node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
   ```

5. Spusťte aplikaci:

   ```bash
   npm start
   ```

6. V prohlížeči otevřete http://localhost:3000.

## Přihlášení správce

Pro vyzkoušení administrace je připravený testovací účet.

- **E-mail:** `admin@restaurace.cz`
- **Heslo:** je uvedené v komentáři v souboru `seed.sql` nad příkazem `INSERT INTO admins`.

Po přihlášení je možné zobrazit seznam jídel, přidávat nová jídla, upravovat jejich údaje a mazat je.

## Co jsem si na projektu vyzkoušela

Na projektu jsem si procvičila propojení Express.js s PostgreSQL, práci s databází, vytváření stránek pomocí EJS a základní CRUD operace.

Také jsem si vyzkoušela přihlašování správce pomocí sessions a úpravu vzhledu aplikace pomocí CSS.

Projekt mi pomohl lépe pochopit, jak spolu fungují frontend, backend a databáze v jedné webové aplikaci.
