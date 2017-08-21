Tramite il portale è possibile ricevere le notifiche anche sul proprio account Telegram. La funzione non è abilitata di default.
# Configurazione
## Requisiti
* un bot Telegram;
* Postman ([www.getpostman.com](https://www.getpostman.com/), questo programma serve per la configurazione del webhook, nulla vieta l'utilizzo di un programma equivalente).

## Installazione
1. tramite Bot Father, richiedi il token del tuo bot;
2. seguendo [la documentazione](https://core.telegram.org/bots/api#setwebhook) ufficiale (in inglese) imposta il webhook a ```[URL_SITO]/ajax/social/telegram/telegram.php``` (sostituendo ```[URL_SITO]``` con l'url della tua installazione). In in questo passaggio ti servirà Postman;
3. vai in Gestione -> Generale -> Dizionario;
4. crea un nuovo elemento nel dizionario, nel campo chiave inserisci ```telegramKey``` e nel campo valore inserisci il token che ti ha rilasciato Bot Father;
5. crea un nuovo elemento nel dizionario, nel campo chiave inserisci ```telegramBotName``` e nel campo valore inserisci il nome utente del tuo bot.

# Utilizzo
## Requisiti
* un account Telegram;
* un client con Telegram installato.

## Utilizzo
1. utilizzando un client con Telegram installato apri le impostazioni dell'account e clicca sulla voce ```Social Networks```;
2. clicca sul link generato dal sistema;
3. conferma l'apertura dell'applicazione esterna;
4. clicca su ```Avvia```.

Da questo momento riceverai tutte le notifiche anche sul tuo account Telegram.
Se vuoi eliminare il collegamento nella stessa pagina comparirà la voce ```Disconnetti```.