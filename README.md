# Sviluppo web MVC in Java

Questo repository contiene risorse ed esercizi pensati per aiutarti ad apprendere le basi dello sviluppo web in Java, utilizzando **servlet** e **pagine JSP**.

> [!SUGGERIMENTO]
> **Accedi al corso completo:** [https://stahe.github.io/it-java-web-mvc-mai-2006/](https://stahe.github.io/it-java-web-mvc-mai-2006/)

---

## 📖 Introduzione

Lo scopo di questa risorsa è quello di trattare i concetti fondamentali della programmazione web in Java attraverso un'architettura **MVC a 3 livelli**. Questo documento si basa sull'articolo del gennaio 2005 "Sviluppo web in Java con Eclipse e Tomcat", aggiungendo:
* L'uso del plugin **Eclipse WTP**.


* Una struttura basata sull'**architettura a 3 livelli**.


* Un esempio pratico che utilizza un **DBMS**.



## 🏗️ Architettura dell’applicazione

Il progetto segue una struttura a tre livelli per garantire la modularità e la stabilità del codice:

**Livello web [web]** | Interfaccia che consente all’utente di controllare l’applicazione e ricevere informazioni.

**Livello business [business]** | Contiene la logica di business. Indipendente dall'interfaccia (web, console, ecc.), è il livello più stabile.

**Livello di accesso ai dati [DAO]** | Gestisce l'accesso ai dati persistenti (DBMS) o ai dati esterni (sensori, rete).


## 🚀 Metodi di apprendimento

Esistono diversi approcci possibili a questo contenuto, che vanno dal più veloce al più efficace:

1. **Approccio per esperti:** Installa gli strumenti e prova direttamente il codice scaricato (solo per sviluppatori che hanno familiarità con Eclipse/WTP).


2. **Approccio rapido:** Copia e incolla il codice seguendo il documento. Ti permette di progredire rapidamente, ma alcuni concetti potrebbero rimanere "misteriosi".


3. **Approccio guidato:** identico al metodo 2, ma consulta il documento di riferimento `[ref1]` (Introduzione alla programmazione web in Java) ogni volta che viene consigliato.


4. **Approccio consigliato:** digita manualmente l'intero codice leggendo attentamente. Questo è il metodo più efficace per comprendere la logica e correggere i propri errori di sintassi.

