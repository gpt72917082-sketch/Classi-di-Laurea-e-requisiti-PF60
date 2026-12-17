# 🎓 Valutatore Requisiti Accesso Docenti & Portfolio CFU (UNISI & PF60)

Un'applicazione web interattiva sviluppata in **Python** e **Streamlit** per la verifica automatizzata dei requisiti curriculari d'accesso alle classi di concorso per l'insegnamento nella scuola secondaria di I e II grado e per i percorsi abilitanti ex **Art. 13 DPCM 23 agosto 2023**.

L'applicazione integra le più recenti riforme e tabelle ministeriali (**D.P.R. 19/2016**, **D.M. 259/2017**, **D.M. 255/2023**, **D.M. 221/2023**, **D.Lgs. 59/2017**, **D.Lgs. 61/2017**), con un modulo di tracciabilità normativa puntuale ed interfacciato con l'**Università degli Studi di Siena (UNISI)**.

---

## 🌟 Caratteristiche Principali

* **📝 Portfolio Unico Cumulativo**: Accumula ed analizza l'intera carriera universitaria del candidato (Lauree Magistrali LM, Specialistiche LS, Vecchio Ordinamento DL, Lauree Triennali L, Master, Dottorati e Corsi Singoli).
* **📄 Estrazione Multi-Formato (PDF, MD, TXT, DOCX)**: Supporto nativo per certificati in formato PDF, file Markdown (), testo semplice () e documenti Word (), con avviso di diagnosi per PDF da scansione immagine.
* **📋 Nota di Tracciabilità Normativa Puntuale**: Ogni credito o sotto-soglia validata/mancante porta la citazione esatta del riferimento normativo (D.M. 255/2023 Tabella A/1, D.M. 259/2017 Nota 5, Art. 13 DPCM 23/08/2023, D.I. 9 luglio 2009).
* **⚡ Motore di Calcolo Data-Driven**: Algoritmo di backtracking per l'allocazione ottimale dei crediti alle sotto-soglie senza *double-counting*. Gestisce la dicitura ministeriale **"e / o"** (D.M. 255/2023).
* **🎯 Piano di Recupero UNISI**: Calcolo dei debiti formativi con link dinamici al **UNISI Course Catalogue (CINECA)**.
* **📚 Tabella A/1 & Equiparazioni DL-LS-LM**: Omogeneità degli esami storici (Tabella A/1) ed equiparazione legale dei vecchi Diplomi di Laurea (D.I. 9 luglio 2009).
* **🏫 Nuovi Istituti Professionali (D.Lgs. 61/2017)**: Mappatura dei quadri orari per le cattedre teoriche () ed ITP ().
* **📄 Generazione Report PDF Ufficiale**: Esportazione dell'esito della valutazione in PDF con tabella di Audit Trail Normativo.

---

## 📁 Struttura del Repository



---

## 🚀 Guida all'Installazione ed Esecuzione

### Esecuzione in Locale


### Deployment su Streamlit Community Cloud
1. Carica i file su GitHub nel repository .
2. Accedi a [share.streamlit.io](https://share.streamlit.io/).
3. Seleziona il nuovo repository, ramo , file principale  e clicca su **"Deploy!"**.
