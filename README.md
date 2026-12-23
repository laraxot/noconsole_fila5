# NoConsole — Laravel senza console

Strumento web per installare e gestire applicazioni Laravel/Filament quando non c’è accesso alla console: hosting condiviso senza SSH, dove Artisan e Composer non sono eseguibili da terminale.

## Perché esiste

Molti hosting economici non danno SSH: NoConsole porta le operazioni essenziali (installer, Artisan, Composer, `.env`, log, Filament) in pagine web, così un’app Laraxot si può installare e mantenere anche lì.

## Cosa fa

- `installer.php` e `index.php`: ingresso web dell’installer.
- Pagine dedicate per operazione: `mainArtisan.php`, `mainComposer.php`, `mainEnv.php`, `mainFilament.php`, `mainLog.php`, `mainNoConsole.php` (più Bower/ReactPHP/PHPUnit GUI da verificare).
- `DotEnv.php` e `common.php`: supporto a configurazione e funzioni comuni.
- `.env.example` in root come modello di configurazione.

## Confini — cosa non fa

- Non sostituisce una console vera: operazioni non previste dalle pagine restano fuori portata.
- Non è un modulo di dominio Laraxot: è un tool operativo di installazione/gestione.
- Sicurezza da verificare prima di lasciarlo esposto in produzione: uno strumento che esegue Artisan/Composer da web va protetto o rimosso dopo l’uso.

## Stack e requisiti

- PHP con applicazione Laravel/Filament da installare o gestire.
- `composer.json` presente ma vuoto (`{}`): nessuna dipendenza dichiarata.

## Installazione e uso

Si carica sul server insieme all’applicazione e si apre `installer.php` dal browser seguendo le pagine `main*.php`. Procedura dettagliata da verificare in `docs/`. Dopo l’installazione valutare rimozione o protezione dell’accesso.

## Documentazione

Documentazione in `docs/`.

## Sviluppo

- Branch di lavoro: `dev`.
- Prima di modificare: leggere `docs/` se presente e rispettare le convenzioni Laraxot (moduli grandi e chiari, niente duplicati di dominio).
- Contributi via issue e pull request su GitHub, con descrizione del cambiamento e verifica effettuata.

## Licenza

Nessuna licenza dichiarata in root: da verificare prima di riuso o redistribuzione.
