# Thule

Thule è lo strumento per lo schermo di Windows: catture con Stamp e Clip, appunti, galleria ed editor delle foto, montaggio. App per Windows di **WanMine**.

Questa pagina contiene **solo i rilasci firmati** di Thule: l'exe, il manifesto e la sua firma. Il codice non è pubblico.

## Installare
1. Scarica `Thule.exe` dall'ultimo rilascio (sezione *Releases*).
2. Aprilo: si apre l'installatore. Non servono permessi di amministratore; l'app va in `%LOCALAPPDATA%\Programs$n`.
3. Windows può avvisare una volta (SmartScreen): «Ulteriori informazioni › Esegui comunque». Gli exe non hanno ancora la firma Authenticode.

Si disinstalla da *Impostazioni › App* o con `Uninstall_Thule.exe`, senza lasciare resti.

## Requisiti
Windows 10 o 11 a 64 bit. **Microsoft Edge WebView2** (già presente in Windows 11; se manca, l'app lo dice e porta alla pagina di Microsoft).

## Aggiornamenti e sicurezza
L'app controlla da sola se c'è una versione nuova e la installa solo se il manifesto ha una firma ECDSA P-256 valida e l'impronta SHA-256 dell'exe corrisponde. Se la versione nuova non parte, torna da sola a quella di prima.

## Privacy
Thule non raccoglie né invia dati personali. L'unica connessione è a GitHub, per controllare e scaricare gli aggiornamenti firmati.

## Condizioni d'uso
Uso gratuito; non è consentito rivendere o ridistribuire l'app modificata. È fornita **così com'è, senza garanzia di alcun tipo**. Le licenze dei componenti di terzi sono nella finestra *Informazioni* dell'app.

© WanMine
