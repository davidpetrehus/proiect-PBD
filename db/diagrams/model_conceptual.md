# Diagrama ER Chen - Sistem Preluare Comenzi
```mermaid
flowchart TB
    CLIENT["CLIENT"]
    ANGAJAT["ANGAJAT"]
    COMANDA["COMANDA"]
    PRODUS["PRODUS"]
    CATEGORIE["CATEGORIE"]
    DETALII_COMANDA["DETALII_COMANDA"]
    LIVRARE["LIVRARE"]
    CURIER["CURIER"]

    R1{"PLASEAZA"}
    R2{"PREIA"}
    R3{"CONTINE"}
    R4{"APARE IN"}
    R5{"APARTINE"}
    R6{"ARE"}
    R7{"EFECTUEAZA"}

    CLIENT ---|"1"| R1
    R1 ---|"N"| COMANDA
    ANGAJAT ---|"1"| R2
    R2 ---|"N"| COMANDA
    COMANDA ---|"1"| R3
    R3 ---|"N"| DETALII_COMANDA
    PRODUS ---|"1"| R4
    R4 ---|"N"| DETALII_COMANDA
    CATEGORIE ---|"1"| R5
    R5 ---|"N"| PRODUS
    COMANDA ---|"1"| R6
    R6 ---|"0..1"| LIVRARE
    CURIER ---|"1"| R7
    R7 ---|"N"| LIVRARE

    CLIENT --- C1(["ID_Client PK"])
    CLIENT --- C2(["Denumire_Firma"])
    CLIENT --- C3(["CUI"])
    CLIENT --- C4(["Persoana_Contact"])
    CLIENT --- C5(["Email"])
    CLIENT --- C6(["Telefon"])
    CLIENT --- C7(["Adresa"])

    ANGAJAT --- A1(["ID_Angajat PK"])
    ANGAJAT --- A2(["Nume"])
    ANGAJAT --- A3(["Prenume"])
    ANGAJAT --- A4(["Email"])
    ANGAJAT --- A5(["Telefon"])
    ANGAJAT --- A6(["Functie"])

    COMANDA --- CO1(["ID_Comanda PK"])
    COMANDA --- CO2(["Data_Plasare"])
    COMANDA --- CO3(["Status"])
    COMANDA --- CO4(["Total_Comanda"])

    PRODUS --- P1(["ID_Produs PK"])
    PRODUS --- P2(["Nume_Produs"])
    PRODUS --- P3(["Descriere"])
    PRODUS --- P4(["Pret_Unitar"])
    PRODUS --- P5(["Cantitate_Stoc"])

    CATEGORIE --- CA1(["ID_Categorie PK"])
    CATEGORIE --- CA2(["Nume_Categorie"])
    CATEGORIE --- CA3(["Descriere"])

    DETALII_COMANDA --- D1(["ID_Comanda PK, FK"])
    DETALII_COMANDA --- D2(["ID_Produs PK, FK"])
    DETALII_COMANDA --- D3(["Cantitate"])
    DETALII_COMANDA --- D4(["Pret_Unitar"])

    LIVRARE --- L1(["ID_Livrare PK"])
    LIVRARE --- L2(["AWB"])
    LIVRARE --- L3(["Adresa_Livrare"])
    LIVRARE --- L4(["Data_Expediere"])
    LIVRARE --- L5(["Data_Estimata"])
    LIVRARE --- L6(["Status_Livrare"])

    CURIER --- CU1(["ID_Curier PK"])
    CURIER --- CU2(["Companie"])
    CURIER --- CU3(["Telefon_Contact"])

    classDef entity fill:#dbeafe,stroke:#2563eb,color:#111827,stroke-width:2px
    classDef relation fill:#fef3c7,stroke:#d97706,color:#111827,stroke-width:2px
    classDef attribute fill:#ffffff,stroke:#64748b,color:#111827

    class CLIENT,ANGAJAT,COMANDA,PRODUS,CATEGORIE,DETALII_COMANDA,LIVRARE,CURIER entity
    class R1,R2,R3,R4,R5,R6,R7 relation
    class C1,C2,C3,C4,C5,C6,C7,A1,A2,A3,A4,A5,A6,CO1,CO2,CO3,CO4,P1,P2,P3,P4,P5,CA1,CA2,CA3,D1,D2,D3,D4,L1,L2,L3,L4,L5,L6,CU1,CU2,CU3 attribute
```
