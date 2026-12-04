---
title: Foglio dei dettagli dell'iscrizione
description: Scopri come interpretare i campi nella scheda Dettagli iscrizione del rapporto Utilizzo apprendimento.
hold: true
product_v2:
  - id: dcfc91be-f1ae-5a16-961d-a05847361ced
    internal-label: Premium Learning
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: a767aca02eae9d0aaf54d84aca075333516a3396
workflow-type: tm+mt
source-wordcount: '404'
ht-degree: 0%
---

# Foglio dei dettagli dell&#39;iscrizione

## Cosa viene visualizzato nel foglio Dettagli iscrizione?

Il foglio **Dettagli iscrizione** fornisce i dati dettagliati dietro il foglio di riepilogo. Include informazioni sull’Allievo, dettagli del corso, avanzamento, partecipazione, stato di completamento, date chiave di iscrizione e di classe.

Un riferimento rapido per la lettura della scheda &quot;Dettagli iscrizione&quot; del rapporto Utilizzo apprendimento. Questo foglio rappresenta i dati sottostanti il foglio di riepilogo, ovvero una riga per ogni iscrizione allievo.

- **Allievo/E-mail** — A chi appartiene l&#39;iscrizione.
- **Modalità** — Formato del corso di formazione: ILT standalone (corso per istruttori dal vivo), coorte (programma multisessione) o self-service/on-demand.
- **Formato**: modalità di distribuzione, ad esempio classe virtuale o self-service.
- **Prodotti** — Quali prodotti Adobe sono trattati nel corso. Un corso può elencarne più di uno.
- **Corso/Formazione**: titolo del corso specifico.
- **Istanza/Sessione**: l&#39;esecuzione/sessione di classe specifica a cui è iscritto l&#39;Allievo (o &quot;Istanza predefinita&quot; per il contenuto autonomo, che non dispone di una sessione pianificata).
- **Stato** — Se l&#39;Allievo si trova in quel corso: Completato, In corso o Non avviato.
- **Avanzamento** — Avanzamento completamento decimale (1 = Completato al 100%, 0 = Non avviato, valori intermedi per parziale).
- **Tempo trascorso (min)** — minuti registrati dall&#39;Allievo nel corso.
- **Data di iscrizione** - Quando l&#39;Allievo è stato iscritto.
- **Avviato** — Quando l&#39;Allievo ha iniziato il corso (vuoto se non iniziato).
- **Scadenza** — Data di completamento prevista, se impostata.
- **Completato** — Data/ora di fine dell&#39;Allievo, se completata.
- **Scaduto** — Contrassegno per indicare se la scadenza è stata superata senza completamento.
- **Stato consegna classe** - Indica se la classe stessa è già stata eseguita: Consegnata, Pianificata o In corso. Applicabile solo a ILT/Coorte; vuoto per il self-service.
- **Partecipazione ILT/coorte** - L&#39;Allievo è comparso alla sessione in diretta: Partecipazione avvenuta, Partecipazione parziale, Nessuna presentazione, Pianificato o In corso. Applicabile solo a ILT/coorte.
- **Inizio classe / Fine classe** - Date pianificate per la sessione live.
- **Mese-Anno**: il mese in cui cade la classe/sessione. Questo è ciò che alimenta la tabella &quot;Tendenze di iscrizione per mese&quot; sul foglio di riepilogo.
- **Fuso orario** — Fuso orario in cui è stata eseguita la classe.

## Alcune cose da notare

- Ogni riga = una registrazione corso, non un Allievo. Un Allievo con 3 corsi viene visualizzato 3 volte.
- Le righe con ritmo personalizzato mostreranno sempre spazi vuoti per Stato consegna classe, Frequenza, Inizio/Fine classe e Fuso orario, colonne applicabili solo alle sessioni in tempo reale.

**Domanda non elencata qui?** [Contattaci](https://experienceleague.adobe.com/support/v2/en/open-case?lang=it).
