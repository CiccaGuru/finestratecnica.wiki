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