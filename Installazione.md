# Installazione (Guida per l'amministrazione)
> Attenzione! E' consigliato leggere prima con attenzione tutta la procedura, assicurarsi di aver compreso i passaggi ed essere in grado di replicarli, in modo da evitare di provocare danni al server! Lo sviluppatore rimane a completa disponibilità per risolvere eventuali dubbi.

## Cosa ci serve
1. Un server a cui possano collegarsi gli studenti. Può andare benissimo quello che ospita il sito della scuola, altrimenti su Internet si trovano numerosi servizi di hosting gratuito e a pagamento. Il server deve avere le seguenti caratteristiche:
  * PHP 5.4 o superiore
  * Un database MySql
2. L'ultima release di _Finestratecnica_, che si può scaricare da [qui](http://foo.html)

## 1. Caricare Finestratecnica
Dopo aver scaricato Finestratecnica, è necessario decomprimere l'archivio .zip e caricare il suo contenuto nella posizione del server in cui si vorrà installare Finestratecnica (generalmente, la cartella principale, attenzione che non ci siano già altri software, come il sito della scuola, Joomla, Drupal, Wordpress, Moodle ...). Per fare ciò, se non si ha accesso fisico, è consigliato usare una connessione FTP. Quando è terminato il caricamento, controllare che siano stati copiati tutti i file

## 2. L'installer
Adesso che si ha Finestratecnica sul proprio server, bisogna avviare la procedura automatica di installazione. Questa procedura serve a configurare il database, l'utente di amministrazione, a verificare che il proprio server sia compatibile. 
Per avviare la procedura automatica di installazione basta connettersi al server. Ad esempio, se l'indirizzo a cui poi in futuro sarà accessibile Finestratecnica sarà www.finestratecnica.it, sarà sufficiente connettersi a questo sito. Al primo accesso, si verrà automaticamente reindirizzati alla pagina dell'installer.
### 2.0 Step 0: presentazione dell'installer
E' sufficiente premere "Procedi" per accedere all'installer
###2.1: Licenza
Il primo step dell'installazione è l'accettazione della licenza. Per poter installare Finestratecnica, ci si deve dichiarare d'accordo con i termini della licenza, riassunti nella schermata di installazione ma comunque disponibili [qui](https://www.gnu.org/licenses/gpl-3.0.txt) in inglese e [qui](http://katolaz.homeunix.net/gplv3/gplv3-it-final.html) in italiano. La licenza sotto cui è rilasciata finestratecnica è la GNU/GPL v3, che consente all'utilizzatore di godere della massima libertà per quanto riguarda l'uso, la modifica e la redistribuzione del software, purché sia mantenuta la licenza. Per proseguire, è necessario porre il segno di spunta accanto "Accetto i termini della licenza" e fare click su "Procedi"
### 2.2: Controllo dei requisiti
Il secondo passo è un controllo delle caratteristiche del server. L'installer testerà alcune funzionalità del server e valuterà se le caratteristiche sono tali da permettere il funzionamento di finestratecnica. I risultati saranno mostrati nella schermata 2, in cui c'è un elenco di caratteristiche con accanto un segno di spunta verde, se il sistema è compatibile, o una x rossa, se il sistema non è compatibile. Qualora non dovesse essere raggiunta la compatibilità anche per una sola caratteristica, l'installer non potrà proseguire l'installazione. 
Sarà tuttavia possibile installare ugualmente Finestratecnica tramite però l'installazione manuale. 
**Se il controllo ha avuto esito positivo, fare click su "Proced"**
### 2.3: Configurazione del database
In questo step è necessario fornire all'installer i dati necessari per connettersi al **database. 
* **Posizione database**: l'indirizzo a cui si trova il database. Solitamente è _localhost_, viene in ogni caso fornito dal gestore del servizio di hosting (se ne si sta usando uno) e, in linea di massima, è lo stesso per ogni database del server.
* **Username** e **password**: Per accedere al database, per ragioni di sicurezza, è bene che ci sia bisogno di un nome utente e di una password. Sono credenziali già esistenti e dipendono dal server di database, non da Finestratecnica; non sono cioè delle credenziali da scegliere al momento.
* **Nome del database**: L'installer creerà un nuovo database con questo nome, che verrà configurato e poi usato per gestire il software. Non è necessario che sia un database esistente. 
> Attenzione! Se il database esiste già, verrà cancellato per creare il nuovo database. Assicurarsi che non contenga dati importanti, perché andranno persi definitivamente.
* **Username admministratore** e **password amministratore** : fondamentale per la gestione del sito è l'utente amministratore, che ne ha il controllo completo. Queste sono credenziali nuove, *meglio se diverse da quelle del database* per ragioni di sicurezza. La password è bene che sia composta da lettere maiuscole e minuscole, numeri e almeno un carattere speciale.

Compilato il form, fare click su continua.
####Frequenti messaggi di errore:
##### Impossibile connettersi a ...
*Cause frequenti:* 
* La posizione specificata non esiste: ad esempio, se si è scritto l'indirizzo in maniera errata
* E' negato l'accesso alla posizione specificata: ad esempio, se è un server accessibile solo a pochi utenti
* La posizione specificata è offline/non funzionante: contattare l'assistenza del fornitore del database.  

##### Accesso negato per l'utente con la password specificata
*Cause frequenti:* 
* Nome utente e password errati: controllare che il nome utente e la password siano corretti

Quando si sono risolti gli errori, il software procede alla schermata seguente

### 2.4: Generazione del database
Questo step è automatico. Verranno create le tabelle necessarie del database, come anche l'utente amministratore con le credenziali sopra specificate. Se non ci sono errori, l'installer comunicherà l'avvenuta installazione di Finestratecnica.
Facendo click su "Termina" si viene reindirizzati alla pagina di login. L'unico utente attivo sarà l'utente di amministrazione appena creato.
COMPLIMENTI! HAI INSTALLATO FINESTRATECNICA! Adesso bisogna iniziare a usarla.