# Aplicație pentru Preluarea și Prelucrarea Comenzilor
**Proiect Baze de Date**

## Scop
Acest proiect urmărește crearea unei baze de date și a unei aplicații software pentru un magazin de tip Cash & Carry, după modelul Metro. Sistemul ajută echipa din depozit să preia, să pregătească și să livreze comenzi en-gros pentru clienți comerciali, precum firme, restaurante, hoteluri și magazine de cartier, care au nevoie de aprovizionare constantă.
Într-un magazin cu volum mare de marfă, evidența manuală pe hârtie sau în fișiere separate duce la blocaje. Angajații pierd timp căutând datele clienților, fac greșeli la verificarea stocurilor și riscă să trimită comenzi incomplete sau cu întârziere. O bază de date centralizată rezolvă aceste probleme, deoarece păstrează toate informațiile la zi într-un singur loc.
Sistemul stochează și administrează datele despre clienți, angajați, categorii, produse, comenzi, firme de curierat și livrări. Prin aplicație, angajații introduc comenzile primite, verifică pe loc stocul din depozit și actualizează stadiul fiecărei comenzi pe măsură ce pregătesc marfa. Operatorii evită astfel comenzile pentru produse lipsă și scurtează timpul de pregătire.
Firmele de curierat partenere asigură transportul mărfurilor. Angajații alocă fiecare comandă unui curier, trec în sistem datele de expediere și codul AWB, apoi urmăresc livrarea până când produsele ajung la client în aceeași zi. Această soluție ușurează munca zilnică din depozit, elimină greșelile din evidența manuală și aduce ordine în gestionarea comenzilor și a livrărilor.
## Obiective
1. **Realizarea unei baze de date bine structurate**\. Crearea unei baze de date care să permită stocarea și organizarea informațiilor despre clienți, produse, categorii, angajați, comenzi și livrări\.
2. **Implementarea operațiilor CRUD**\. Dezvoltarea funcționalităților de adăugare, vizualizare, modificare și ștergere a înregistrărilor din baza de date\.
3. **Gestionarea clienților**\. Înregistrarea și administrarea informațiilor despre clienți, precum numele, prenumele, adresa, numărul de telefon și adresa de e\-mail\.
4. **Gestionarea produselor**\. Adăugarea și modificarea produselor comercializate de magazin, împreună cu informațiile despre denumire, descriere, preț, stoc și categorie\.
5. **Gestionarea comenzilor**\. Înregistrarea comenzilor primite de la clienți, cu păstrarea datei, a valorii totale și a angajatului care a preluat comanda\.
6. **Asocierea produselor cu comenzile**\. Permiterea introducerii mai multor produse într\-o singură comandă, cu specificarea cantității și a prețului fiecărui produs\.
7. **Calcularea valorii comenzilor**\. Calcularea automată a valorii totale pe baza produselor și cantităților introduse\.
8. **Verificarea și actualizarea stocurilor**\. Verificarea cantităților disponibile înainte de confirmarea unei comenzi și actualizarea stocului după înregistrarea acesteia\.
9. **Urmărirea statusului comenzilor**\. Actualizarea comenzilor în funcție de etapa în care se află, de la înregistrare până la finalizare sau anulare\.
10. **Gestionarea livrărilor și a transportului**\. Înregistrarea informațiilor despre livrări, inclusiv adresa de destinație, data expedierii, data estimată a livrării, costul transportului și statusul livrării\.
11. **Gestionarea șoferilor**\. Evidența șoferilor și repartizarea acestora pentru efectuarea livrărilor\.
12. **Facilitarea căutării și filtrării informațiilor**\. Identificarea rapidă a clienților, produselor, comenzilor și livrărilor pe baza unor criterii specifice\.
13. **Asigurarea integrității datelor**\. Utilizarea cheilor primare, a cheilor externe și a regulilor de validare pentru menținerea corectitudinii informațiilor\.
14. **Asigurarea securității datelor**\. Limitarea accesului la operațiile disponibile în funcție de utilizator și protejarea informațiilor stocate în baza de date\.

## Structura Proiectului
- `docs/`: Documentația proiectului
- `db/`: Scripturi SQL și diagrame
- `app/`: Aplicația practică conectată la BD
- `teste/`: Scripturi pentru testarea constrângerilor
