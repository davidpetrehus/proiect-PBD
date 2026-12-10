# Diagramele Bazei de Date - Cash & Carry (Model Metro)

## 1. Diagrama ER în notație Chen (Model conceptual)

```mermaid
flowchart TB
    %% Entitati
    CLIENT[CLIENT]
    ANGAJAT[ANGAJAT]
    CATEGORIE[CATEGORIE]
    PRODUS[PRODUS]
    COMANDA[COMANDA]
    DETALII_COMANDA[DETALII_COMANDA]
    CURIER[CURIER]
    VEHICUL[VEHICUL]
    RUTA[RUTA]
    LIVRARE[LIVRARE]

    %% Relatii
    R1{PLASEAZA}
    R2{PREIA}
    R3{APARTINE}
    R4{CONTINE}
    R5{"APARE IN"}
    R6{ARE}
    R7{DETINE}
    R8{PARCURGE}
    R9{INCLUDE}

    %% Legaturi si cardinalitati
    CLIENT ---|1| R1
    R1 ---|N| COMANDA

    ANGAJAT ---|1| R2
    R2 ---|N| COMANDA

    CATEGORIE ---|1| R3
    R3 ---|N| PRODUS

    COMANDA ---|1| R4
    R4 ---|N| DETALII_COMANDA

    PRODUS ---|1| R5
    R5 ---|N| DETALII_COMANDA

    COMANDA ---|1| R6
    R6 ---|"0..1"| LIVRARE

    CURIER ---|1| R7
    R7 ---|N| VEHICUL

    VEHICUL ---|1| R8
    R8 ---|N| RUTA

    RUTA ---|1| R9
    R9 ---|N| LIVRARE

    %% Atribute CLIENT
    CLIENT --- CL1(["<u>ID_Client</u>"])
    CLIENT --- CL2(["Denumire_Firma"])
    CLIENT --- CL3(["CUI (UQ)"])
    CLIENT --- CL4(["Persoana_Contact"])
    CLIENT --- CL5(["Email"])
    CLIENT --- CL6(["Telefon"])
    CLIENT --- CL7(["Adresa"])

    %% Atribute ANGAJAT
    ANGAJAT --- AN1(["<u>ID_Angajat</u>"])
    ANGAJAT --- AN2(["Nume"])
    ANGAJAT --- AN3(["Prenume"])
    ANGAJAT --- AN4(["Email (UQ)"])
    ANGAJAT --- AN5(["Telefon"])
    ANGAJAT --- AN6(["Functie"])

    %% Atribute CATEGORIE
    CATEGORIE --- CA1(["<u>ID_Categorie</u>"])
    CATEGORIE --- CA2(["Nume_Categorie (UQ)"])
    CATEGORIE --- CA3(["Descriere"])

    %% Atribute PRODUS
    PRODUS --- PR1(["<u>ID_Produs</u>"])
    PRODUS --- PR2(["Nume_Produs"])
    PRODUS --- PR3(["Descriere"])
    PRODUS --- PR4(["Pret_Unitar"])
    PRODUS --- PR5(["Greutate_Kg"])
    PRODUS --- PR6(["Cantitate_Stoc"])
    PRODUS --- PR7(["ID_Categorie (FK)"])

    %% Atribute COMANDA
    COMANDA --- CO1(["<u>ID_Comanda</u>"])
    COMANDA --- CO2(["Data_Plasare"])
    COMANDA --- CO3(["Status"])
    COMANDA --- CO4(["Total_Comanda"])
    COMANDA --- CO5(["ID_Client (FK)"])
    COMANDA --- CO6(["ID_Angajat (FK)"])

    %% Atribute DETALII_COMANDA
    DETALII_COMANDA --- DC1(["<u>ID_Comanda</u> (PK, FK)"])
    DETALII_COMANDA --- DC2(["<u>ID_Produs</u> (PK, FK)"])
    DETALII_COMANDA --- DC3(["Cantitate"])
    DETALII_COMANDA --- DC4(["Pret_Unitar"])

    %% Atribute CURIER
    CURIER --- CU1(["<u>ID_Curier</u>"])
    CURIER --- CU2(["Companie (UQ)"])
    CURIER --- CU3(["Telefon_Contact"])

    %% Atribute VEHICUL
    VEHICUL --- VE1(["<u>ID_Vehicul</u>"])
    VEHICUL --- VE2(["Numar_Inmatriculare (UQ)"])
    VEHICUL --- VE3(["Tip_Vehicul"])
    VEHICUL --- VE4(["Tonaj_Maxim_Kg"])
    VEHICUL --- VE5(["ID_Curier (FK)"])

    %% Atribute RUTA
    RUTA --- RU1(["<u>ID_Ruta</u>"])
    RUTA --- RU2(["Denumire_Ruta"])
    RUTA --- RU3(["Data_Rutei"])
    RUTA --- RU4(["Punct_Plecare"])
    RUTA --- RU5(["ID_Vehicul (FK)"])

    %% Atribute LIVRARE
    LIVRARE --- LI1(["<u>ID_Livrare</u>"])
    LIVRARE --- LI2(["AWB (UQ)"])
    LIVRARE --- LI3(["Adresa_Livrare"])
    LIVRARE --- LI4(["Ordine_Oprire"])
    LIVRARE --- LI5(["Distanta_Km"])
    LIVRARE --- LI6(["Data_Expediere"])
    LIVRARE --- LI7(["Data_Estimata"])
    LIVRARE --- LI8(["Status_Livrare"])
    LIVRARE --- LI9(["ID_Comanda (FK, UQ)"])
    LIVRARE --- LI10(["ID_Ruta (FK)"])

    %% Stiluri
    classDef entity fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#000
    classDef rel fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#000
    classDef attr fill:#f5f5f5,stroke:#616161,stroke-width:1px,color:#000

    class CLIENT,ANGAJAT,CATEGORIE,PRODUS,COMANDA,DETALII_COMANDA,CURIER,VEHICUL,RUTA,LIVRARE entity
    class R1,R2,R3,R4,R5,R6,R7,R8,R9 rel
    class CL1,CL2,CL3,CL4,CL5,CL6,CL7,AN1,AN2,AN3,AN4,AN5,AN6,CA1,CA2,CA3,PR1,PR2,PR3,PR4,PR5,PR6,PR7,CO1,CO2,CO3,CO4,CO5,CO6,DC1,DC2,DC3,DC4,CU1,CU2,CU3,VE1,VE2,VE3,VE4,VE5,RU1,RU2,RU3,RU4,RU5,LI1,LI2,LI3,LI4,LI5,LI6,LI7,LI8,LI9,LI10 attr
```

## 2. Diagrama ER / Schema relațională (Model logic)

```mermaid
erDiagram
    CLIENT ||--o{ COMANDA : PLASEAZA
    ANGAJAT ||--o{ COMANDA : PREIA
    CATEGORIE ||--o{ PRODUS : APARTINE
    COMANDA ||--|{ DETALII_COMANDA : CONTINE
    PRODUS ||--o{ DETALII_COMANDA : "APARE IN"
    COMANDA ||--o| LIVRARE : ARE
    CURIER ||--|{ VEHICUL : DETINE
    VEHICUL ||--o{ RUTA : PARCURGE
    RUTA ||--|{ LIVRARE : INCLUDE

    CLIENT {
        INT ID_Client PK "AUTO_INCREMENT"
        VARCHAR Denumire_Firma "VARCHAR(150), NOT NULL"
        VARCHAR CUI UK "VARCHAR(20), NOT NULL"
        VARCHAR Persoana_Contact "VARCHAR(100), NOT NULL"
        VARCHAR Email "VARCHAR(100), NOT NULL"
        VARCHAR Telefon "VARCHAR(20), NOT NULL"
        VARCHAR Adresa "VARCHAR(255), NOT NULL"
    }

    ANGAJAT {
        INT ID_Angajat PK "AUTO_INCREMENT"
        VARCHAR Nume "VARCHAR(50), NOT NULL"
        VARCHAR Prenume "VARCHAR(50), NOT NULL"
        VARCHAR Email UK "VARCHAR(100), NOT NULL"
        VARCHAR Telefon "VARCHAR(20), NOT NULL"
        VARCHAR Functie "VARCHAR(50), NOT NULL"
    }

    CATEGORIE {
        INT ID_Categorie PK "AUTO_INCREMENT"
        VARCHAR Nume_Categorie UK "VARCHAR(100), NOT NULL"
        VARCHAR Descriere "VARCHAR(255), NULL"
    }

    PRODUS {
        INT ID_Produs PK "AUTO_INCREMENT"
        VARCHAR Nume_Produs "VARCHAR(150), NOT NULL"
        VARCHAR Descriere "VARCHAR(255), NULL"
        DECIMAL Pret_Unitar "DECIMAL(10,2), CHECK > 0"
        DECIMAL Greutate_Kg "DECIMAL(6,2), CHECK > 0"
        INT Cantitate_Stoc "DEFAULT 0, CHECK >= 0"
        INT ID_Categorie FK "NOT NULL"
    }

    COMANDA {
        INT ID_Comanda PK "AUTO_INCREMENT"
        DATETIME Data_Plasare "DEFAULT CURRENT_TIMESTAMP"
        VARCHAR Status "VARCHAR(30), CHECK 5 valori"
        DECIMAL Total_Comanda "DECIMAL(12,2), CHECK >= 0"
        INT ID_Client FK "NOT NULL"
        INT ID_Angajat FK "NOT NULL"
    }

    DETALII_COMANDA {
        INT ID_Comanda PK,FK "ON DELETE CASCADE"
        INT ID_Produs PK,FK "NOT NULL"
        INT Cantitate "CHECK > 0"
        DECIMAL Pret_Unitar "DECIMAL(10,2), CHECK > 0"
    }

    CURIER {
        INT ID_Curier PK "AUTO_INCREMENT"
        VARCHAR Companie UK "VARCHAR(100), NOT NULL"
        VARCHAR Telefon_Contact "VARCHAR(20), NOT NULL"
    }

    VEHICUL {
        INT ID_Vehicul PK "AUTO_INCREMENT"
        VARCHAR Numar_Inmatriculare UK "VARCHAR(20), NOT NULL"
        VARCHAR Tip_Vehicul "VARCHAR(60), NOT NULL"
        DECIMAL Tonaj_Maxim_Kg "DECIMAL(8,2), CHECK > 0"
        INT ID_Curier FK "NOT NULL"
    }

    RUTA {
        INT ID_Ruta PK "AUTO_INCREMENT"
        VARCHAR Denumire_Ruta "VARCHAR(100), NOT NULL"
        DATE Data_Rutei "NOT NULL"
        VARCHAR Punct_Plecare "VARCHAR(150), DEFAULT Depozit"
        INT ID_Vehicul FK "NOT NULL"
    }

    LIVRARE {
        INT ID_Livrare PK "AUTO_INCREMENT"
        VARCHAR AWB UK "VARCHAR(50), NOT NULL"
        VARCHAR Adresa_Livrare "VARCHAR(255), NOT NULL"
        INT Ordine_Oprire "CHECK > 0, UNIQUE cu ID_Ruta"
        DECIMAL Distanta_Km "DECIMAL(6,2), CHECK > 0"
        DATE Data_Expediere "NOT NULL"
        DATE Data_Estimata "CHECK >= Data_Expediere"
        VARCHAR Status_Livrare "VARCHAR(30), CHECK 4 valori"
        INT ID_Comanda FK,UK "NOT NULL"
        INT ID_Ruta FK "NOT NULL"
    }
```
