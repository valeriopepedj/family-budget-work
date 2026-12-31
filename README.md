# Family Budget — prototipo Android

## Funzioni presenti in questa versione
- Saldo iniziale modificabile, accrediti e uscite con storico.
- Calendario mensile con spese future inserite manualmente e ricorrenze mensili.
- Promemoria locali per spese manuali e ricorrenze manuali (richiedono il permesso notifiche Android); le scadenze SEPA non generano promemoria.
- Salvadanaio con obiettivi, accantonamenti e prelievi interni. Gli accantonamenti non vengono conteggiati come spese.
- Budget mensile, riepilogo per categoria e backup JSON importabile/esportabile.
- Salvataggio locale sul dispositivo; nessun backend necessario.

## Limiti attuali da completare prima della pubblicazione
- Le ricorrenze vengono mostrate nel calendario, ma non generano automaticamente movimenti contabili: l'utente registra il movimento quando l'operazione avviene.
- Il calendario mostra le ricorrenze mensili e gli elementi pianificati; la gestione di promemoria ricorrenti oltre la prossima scadenza va ulteriormente verificata e completata.
- Lettura automatica AI/OCR delle bollette, sezione utenze completa, sincronizzazione tra dispositivi e acquisti Premium non sono ancora implementati.
- La versione attuale è un prototipo funzionale locale: prima di Google Play servono test su dispositivi reali, privacy policy, schermate e asset store, verifica notifiche/backup e configurazione release firmata.

## Creazione APK con GitHub Actions
1. Caricare tutti i file del progetto nel repository GitHub (ramo `main` o `master`).
2. Aprire **Actions** e selezionare **Build Family Budget APK**.
3. Avviare **Run workflow** oppure fare un push sul ramo principale.
4. A build completata, scaricare l'artefatto `family-budget-debug-apk`.

L'APK generato dal workflow è una build di debug per test, non il pacchetto firmato pronto per la pubblicazione su Google Play.
