# Diagrama ER - Sistem Preluare Comenzi

```mermaid
erDiagram
    direction LR

    CLIENT ||--o{ COMANDA : "plaseaza"
    ANGAJAT ||--o{ COMANDA : "preia"
    COMANDA ||--|{ DETALII_COMANDA : "contine"
    PRODUS ||--o{ DETALII_COMANDA : "apare in"
    CATEGORIE ||--o{ PRODUS : "contine"
    COMANDA ||--o| LIVRARE : "are"
    CURIER ||--o{ LIVRARE : "efectueaza"

    CLIENT {
        INT ID_Client PK
        VARCHAR Denumire_Firma
        VARCHAR CUI UK
        VARCHAR Persoana_Contact
        VARCHAR Email
        VARCHAR Telefon
        VARCHAR Adresa
    }

    ANGAJAT {
        INT ID_Angajat PK
        VARCHAR Nume
        VARCHAR Prenume
        VARCHAR Email
        VARCHAR Telefon
        VARCHAR Functie
    }

    COMANDA {
        INT ID_Comanda PK
        DATETIME Data_Plasare
        VARCHAR Status
        DECIMAL Total_Comanda
        INT ID_Client FK
        INT ID_Angajat FK
    }

    DETALII_COMANDA {
        INT ID_Comanda PK,FK
        INT ID_Produs PK,FK
        INT Cantitate
        DECIMAL Pret_Unitar
    }

    PRODUS {
        INT ID_Produs PK
        VARCHAR Nume_Produs
        TEXT Descriere
        DECIMAL Pret_Unitar
        INT Cantitate_Stoc
        INT ID_Categorie FK
    }

    CATEGORIE {
        INT ID_Categorie PK
        VARCHAR Nume_Categorie
        TEXT Descriere
    }

    LIVRARE {
        INT ID_Livrare PK
        VARCHAR AWB UK
        VARCHAR Adresa_Livrare
        DATETIME Data_Expediere
        DATETIME Data_Estimata
        VARCHAR Status_Livrare
        INT ID_Comanda FK,UK
        INT ID_Curier FK
    }
    CURIER {
        INT ID_Curier PK
        VARCHAR Companie
        VARCHAR Telefon_Contact
    }
```
