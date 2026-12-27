# Skeleter — Add-in per Autodesk Fusion 360

Add-in per **Autodesk Fusion 360** progettato per il flusso di lavoro **top-down configurabile** che supera i limiti del comando nativo `Deriva`:

- **Scheletro configurato -> Componente configurato**: collega la configurazione dello scheletro direttamente alla tabella delle configurazioni del componente figlio.
- **Assiemi e sottoassiemi a tutti i livelli + Montaggio libero**: riconosce ricorsivamente corpi, schizzi e parametri di tutti i livelli di assiemi/sottoassiemi e consente di assemblare prima con **Termina montaggio**.
- **Converti in superfici / Copia corpi + Finalizza Remove**: mantiene aggiornamenti e associatività anche dopo la rimozione (`Remove`) dello scheletro, senza trasferire la massa dello scheletro al componente figlio.
- **Parametri bloccati ma utilizzabili**: i parametri importati dallo scheletro (`[BLOCCATO - Scheletro: ...]`) sono protetti da modifiche accidentali e sincronizzati con la configurazione attiva.
- **Sincronizza Scheletro in un clic**: mostra temporaneamente gli scheletri, carica le versioni più recenti, ripara eventuali superfici `REF_` e riapplica `Finalizza Remove`.

---

## Installazione (Windows)

### Requisiti
- **Windows 10 / Windows 11**
- **Autodesk Fusion 360**

### Procedura
1. Scarica **`SkeleterSetup.exe`** direttamente dalla sezione **[Releases](https://github.com/dariomandolesi-hash/Skeleter-Fusion360/releases/latest)** oppure dal file **[SkeleterSetup.exe](https://github.com/dariomandolesi-hash/Skeleter-Fusion360/raw/main/SkeleterSetup.exe)** presente in questo repository.
2. Chiudi Autodesk Fusion 360 (consigliato).
3. Avvia **`SkeleterSetup.exe`** facendo doppio clic.
   - *(Se Windows SmartScreen mostra un avviso perché il file non è firmato digitalmente, clicca **Ulteriori informazioni** → **Esegui comunque**).*
4. Verifica il percorso di destinazione predefinito:
   ```text
   %APPDATA%\Autodesk\Autodesk Fusion 360\API\AddIns\InserisciIntelligente
   ```
   *(puoi cambiarlo con **Sfoglia...** solo se usi una cartella Add-ins personalizzata)*.
5. Clicca **Installa / Aggiorna** e attendi il messaggio di conferma.
6. Apri (o riavvia) **Autodesk Fusion 360**: **Skeleter** si avvierà automaticamente.

---

## Dove trovare i comandi in Fusion 360

Dopo il riavvio di Fusion 360, il pannello **Skeleter** compare automaticamente nelle schede:
- **Solido**
- **Superficie**
- **Lamiera**
- **Utilità**

Comandi disponibili:
- **Skeleter...**: seleziona lo scheletro o l'assieme, scegli configurazione, corpi, schizzi e parametri da importare e la modalità di inserimento.
- **Termina montaggio** *(pulsante verde in alto a destra)*: compare quando usi *Assembla prima, genera dopo* per completare l'estrazione dopo aver posizionato/vincolato il componente.
- **Finalizza Remove**: sposta/crea il `Remove` dello scheletro alla fine della timeline mantenendo attivi i corpi e le superfici `REF_`.
- **Mostra / Nascondi Scheletro**: mostra o nasconde temporaneamente lo scheletro originale.
- **Sincronizza Scheletro**: aggiorna lo scheletro all'ultima versione, ripara le superfici `REF_`, sincronizza i parametri e riapplica `Finalizza Remove`.

---

## Aggiornamento e Disinstallazione

- **Aggiornare**: scarica la nuova versione di **`SkeleterSetup.exe`** e clicca nuovamente **Installa / Aggiorna** (sovrascrive automaticamente la versione precedente).
- **Disinstallare**: avvia **`SkeleterSetup.exe`** e clicca **Disinstalla** (oppure elimina la cartella `%APPDATA%\Autodesk\Autodesk Fusion 360\API\AddIns\InserisciIntelligente`), poi riavvia Fusion 360.
