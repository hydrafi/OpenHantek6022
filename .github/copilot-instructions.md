# Copilot Instructions - OpenHantek Serie 2000

Queste istruzioni guidano Copilot durante il lavoro su questo workspace.

## Obiettivo principale

Adattare OpenHantek6022 per strumenti Hantek serie 2000 (priorita: DMSO2D72) mantenendo stabilita, leggibilita del codice e compatibilita con quanto gia funzionante.

## Priorita tecniche

1. Prima stabilita di connessione/acquisizione USB.
2. Poi correttezza di sample rate, trigger e canali.
3. Poi calibrazione verticale (gain/offset).
4. Solo dopo ottimizzazioni non essenziali.

## File chiave da considerare

- `OpenHantek6022/openhantek/src/hantekdso/models/modelDMSO2D72.cpp`
- `OpenHantek6022/openhantek/src/usb/scopedevice.cpp`
- `OpenHantek6022/openhantek/src/usb/usbdevicedefinitions.h`
- `OpenHantek6022/openhantek/src/main.cpp`

## Regole operative

- Fare modifiche piccole e testabili, evitando refactor grandi non richiesti.
- Non cambiare API pubbliche se non necessario.
- Non toccare file non collegati alla richiesta.
- Mantenere lo stile C++ esistente del progetto.
- Preferire patch minime con contesto chiaro.
- proponi la compilazione una volta fatte le modifiche

## Diagnostica e verifica

Quando si cambia codice USB/protocollo/modello:

1. Verificare compilazione del target OpenHantek.
2. Controllare log di rilevamento dispositivo e assenza di timeout ripetuti.
3. Eseguire smoke test: CH1, CH2, dual-channel, trigger AUTO/NORMAL/SINGLE, cambio sample rate.
4. Riportare sempre esito e limiti dei test eseguiti.

## Comunicazione

- Rispondere in italiano, in modo concreto.
- Spiegare sempre cosa e stato cambiato e perche.
- Se manca contesto hardware, proporre il comando preciso da eseguire (es. `lsusb`) e come leggere il risultato.

## Non fare

- Non introdurre dipendenze nuove senza necessita.
- Non rimuovere funzionalita esistenti per altri modelli.
- Non usare workaround opachi senza nota esplicita nel codice o nella risposta.
