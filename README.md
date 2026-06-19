# Centro Sportivo Universitario

## Descrizione del progetto

Questo progetto è stato sviluppato nell'ambito del corso di Basi di Dati e ha l'obiettivo di progettare e realizzare un sistema informativo dedicato alla gestione di un Centro Sportivo Universitario.

L'applicazione consente di centralizzare la gestione delle attività sportive universitarie attraverso un'unica piattaforma web, sostituendo procedure manuali e frammentate. Il sistema permette agli utenti di consultare i corsi disponibili, prenotare lezioni, iscriversi agli eventi sportivi e lasciare recensioni sui corsi frequentati.

Il progetto è stato sviluppato utilizzando il framework Django seguendo il paradigma Model-View-Template (MVT).

---

## Obiettivi del progetto

Gli obiettivi principali del sistema sono:

- automatizzare la gestione amministrativa del centro sportivo;
- semplificare l'organizzazione delle attività sportive;
- consentire agli utenti di accedere facilmente ai servizi offerti;
- garantire l'integrità e la sicurezza dei dati memorizzati;
- ridurre errori e ridondanze nella gestione delle informazioni.

---

## Funzionalità implementate

Il sistema implementa le seguenti funzionalità:

- Registrazione e autenticazione degli utenti.
- Gestione di profili differenziati.
- Consultazione del catalogo dei corsi sportivi.
- Prenotazione delle lezioni.
- Iscrizione agli eventi sportivi.
- Inserimento e consultazione delle recensioni.
- Gestione del personale del centro sportivo.
- Visualizzazione delle attività sportive disponibili.

---

## Attori del sistema

Sono stati individuati i seguenti attori:

### Studente
Può consultare i corsi disponibili, prenotare lezioni, iscriversi agli eventi e inserire recensioni.

### Docente
Possiede funzionalità analoghe a quelle dello studente.

### Istruttore
Gestisce e tiene i corsi sportivi, organizzando le attività previste.

### Staff
Supporta la gestione organizzativa del centro sportivo e supervisiona le attività.

---

## Tecnologie utilizzate

Il progetto è stato sviluppato utilizzando:

- Python 3
- Django
- SQLite
- HTML5
- CSS3
- Bootstrap
- Git
- GitHub

---

## Architettura software

L'applicazione segue il paradigma Model-View-Template (MVT) previsto dal framework Django.

- **Models:** rappresentano la struttura dei dati e le entità del dominio applicativo.
- **Views:** implementano la logica applicativa del sistema.
- **Templates:** gestiscono la presentazione delle informazioni all'utente.

---

## Modello concettuale

La progettazione concettuale è stata realizzata mediante diagramma Entità-Relazione (E-R).

L'entità principale del sistema è **UTENTE**, dalla quale derivano le sottoclassi:

- Studente
- Docente
- Istruttore
- Staff

La generalizzazione adottata è **totale e disgiunta**, poiché ogni utente appartiene ad una sola categoria specifica.

Le principali entità del sistema sono:

- Utente
- Corso Sportivo
- Lezione
- Impianto Sportivo
- Evento Sportivo
- Prenotazione
- Recensione Corso

---

## Vincoli di business

Sono stati definiti i seguenti vincoli:

- un utente non può prenotare due volte la stessa lezione;
- la capienza di corsi ed eventi non può essere superata;
- un istruttore non può tenere due lezioni nello stesso orario;
- il voto di una recensione deve essere compreso tra 1 e 5;
- una recensione può essere inserita solo dopo la partecipazione al corso.

---

## Struttura del progetto

```text
centro_sportivo/
│
├── accounts/
├── corsi/
├── eventi/
├── prenotazioni/
├── recensioni/
├── staff/
├── centro_sportivo/
├── manage.py
├── db.sqlite3
└── README.md
