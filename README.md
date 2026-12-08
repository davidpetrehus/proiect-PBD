# Aplicație pentru Preluarea și Prelucrarea Comenzilor
**Proiect Baze de Date**

## Scop
Acest proiect urmărește crearea unei baze de date și a unei aplicații software pentru un magazin de tip Cash & Carry, după modelul Metro. Sistemul ajută echipa din depozit să preia, să pregătească și să livreze comenzi en-gros pentru clienți comerciali, precum firme, restaurante, hoteluri și magazine de cartier, care au nevoie de aprovizionare constantă.
Într-un magazin cu volum mare de marfă, evidența manuală pe hârtie sau în fișiere separate duce la blocaje. Angajații pierd timp căutând datele clienților, fac greșeli la verificarea stocurilor și riscă să trimită comenzi incomplete sau cu întârziere. O bază de date centralizată rezolvă aceste probleme, deoarece păstrează toate informațiile la zi într-un singur loc.
Sistemul stochează și administrează datele despre clienți, angajați, categorii, produse, comenzi, firme de curierat și livrări. Prin aplicație, angajații introduc comenzile primite, verifică pe loc stocul din depozit și actualizează stadiul fiecărei comenzi pe măsură ce pregătesc marfa. Operatorii evită astfel comenzile pentru produse lipsă și scurtează timpul de pregătire.
Firmele de curierat partenere asigură transportul mărfurilor. Angajații alocă fiecare comandă unui curier, trec în sistem datele de expediere și codul AWB, apoi urmăresc livrarea până când produsele ajung la client în aceeași zi. Această soluție ușurează munca zilnică din depozit, elimină greșelile din evidența manuală și aduce ordine în gestionarea comenzilor și a livrărilor.
## Obiectivele proiectului

1. **Realizarea unei baze de date centralizate și bine structurate.** Sistemul organizează într-un singur loc informațiile despre clienți comerciali, angajați, categorii, produse, comenzi, firme de curierat și livrări. Baza de date înlocuiește evidența pe hârtie și fișierele separate.
2. **Implementarea operațiilor CRUD.** Aplicația oferă angajaților funcții de adăugare, vizualizare, modificare și ștergere a datelor. Echipa introduce clienți și produse noi, consultă comenzile active, actualizează informațiile și elimină înregistrările greșite.
3. **Gestionarea clienților comerciali.** Sistemul păstrează datele firmelor, restaurantelor, hotelurilor și magazinelor de cartier, precum denumirea, codul CUI, persoana de contact, adresa, telefonul și adresa de e-mail. Angajații găsesc imediat datele și istoricul fiecărui client la preluarea unei comenzi.
4. **Gestionarea produselor și a categoriilor.** Aplicația permite adăugarea și modificarea articolelor din depozit, împreună cu denumirea, descrierea, prețul, stocul și categoria aferentă.
5. **Verificarea și actualizarea stocurilor în timp real.** Operatorii verifică pe loc cantitățile disponibile înainte să confirme o comandă. Sistemul scade automat stocul după înregistrarea comenzii și previne vânzarea produselor epuizate.
6. **Gestionarea comenzilor și evidența angajaților.** Angajații înregistrează comenzile en-gros, păstrând data, valoarea totală și operatorul care a preluat și pregătit marfa. Conducerea urmărește ușor volumul de muncă al echipei din depozit.
7. **Asocierea produselor cu comenzile.** Baza de date permite adăugarea a oricâtor produse într-o singură comandă. Sistemul salvează separat cantitatea și prețul unitar pentru fiecare articol.
8. **Calcularea automată a valorii comenzilor.** Aplicația calculează totalul fiecărei comenzi pe baza produselor și a cantităților introduse. Echipa elimină greșelile de calcul la comenzile voluminoase.
9. **Urmărirea statusului comenzilor.** Angajații actualizează fiecare comandă pe măsură ce pregătesc marfa în depozit, de la înregistrare până la expediere, finalizare sau anulare.
10. **Gestionarea firmelor de curierat și a livrărilor.** Operatorii alocă fiecare comandă pregătită unui curier partener. Sistemul salvează adresa de destinație, data expedierii, codul AWB și statusul livrării, apoi urmărește transportul până când marfa ajunge la client în aceeași zi.
11. **Facilitarea căutării, filtrării și generării de rapoarte.** Baza de date permite identificarea rapidă a clienților, produselor, comenzilor și livrărilor după criterii specifice. Sistemul extrage rapid situații despre stocurile scăzute, cele mai vândute produse și activitatea curierilor.
12. **Păstrarea datelor corecte și fără greșeli.** Baza de date verifică automat informațiile înainte să le salveze și leagă tabelele între ele prin chei primare și externe. Astfel, sistemul oprește din start greșelile umane și nu permite stocuri pe minus, coduri AWB dublate sau comenzi fără un client asociat.## Structura Proiectului
- `docs/`: Documentația proiectului
- `db/`: Scripturi SQL și diagrame
- `app/`: Aplicația practică conectată la BD
- `teste/`: Scripturi pentru testarea constrângerilor
