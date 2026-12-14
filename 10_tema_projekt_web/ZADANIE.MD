# ThrowSnow – Mobilné odpratávanie snehu na Orave
**Podnázov značky:** *Mobilné odpratávanie snehu • Orava*

## 1. Účel
Jednostránkový web pre odpratávanie snehu na celej Orave, hlavne v okresoch Tvrdošín, Námestovo a Dolný Kubín. Zákazník si vie na webe pozrieť ponúkané služby, orientačný cenník, ukážky prác pred a po odhrnutí a nájde tu kontaktné údaje (telefónne číslo na rýchlu rezerváciu) alebo formulár na nezáväznú objednávku. *(Sekcia recenzií sa doplní až v ďalšej verzii.)*

## 2. Hlavný návštevník stránky a CTA
- **Návštevník:** majiteľ pozemku, domu alebo areálu, ktorý nemá čas si odhrnúť sneh, prípadne majiteľ chatky mimo svojho bydliska (napr. v rekreačných oblastiach), ktorý ju prenajíma.
- **Hlavné CTA:**
  - **Primárne:** Zavolať na XXX (rýchly kontakt / urgentný výjazd)
  - **Sekundárne:** Nezáväzná objednávka (presmerovanie na formulár, ktorý v 1. verzii nasmeruje zákazníka na kontaktné údaje)

## 3. Používateľské príbehy
1. Ako majiteľ chatky na Kubínskej holi chcem vidieť ponúkanú službu a orientačnú cenu za ňu.
2. Ako nový potenciálny zákazník chcem vidieť predošlé práce, ktoré boli robené (pred a po odhrnutí).
3. Ako návštevník chcem vidieť, čo všetko firma ponúka a ako sa dá jednoducho kontaktovať.

## 4. Štruktúra sekcií
- [ ] Hlavička (logo s podnázvom, navigácia, telefónne číslo)
- [ ] Hero sekcia s jemným padajúcim snehom (iba v hornej časti) a 2 CTA tlačidlami (*Zavolajte na XXX* + *Nezáväzná objednávka*)
- [ ] Služby (karty služieb + fotky odhrnutých pozemkov)
- [ ] Ako to funguje (jednoduché kroky od kontaktu po odhrnutie)
- [ ] CTA (výzva na zavolanie / objednanie)
- [ ] Orientačný cenník
- [ ] Fotografie pred a po odhrnutí
- *(Plánované pre v2: Recenzie – hneď za sekciou Pred a po, tesne pred formulárom)*
- [ ] Formulár (v 1. verzii ukážkový – po vyplnení/odoslaní nasmeruje na kontaktné údaje)
- [ ] Kontakt + päta

### Orientačný cenník (návrh)
*Poznámka: Ceny sú orientačné a konečná suma závisí od rozlohy, výšky snehovej pokrývky a dostupnosti terénu.*
- **Rodinný dom (dvor, chodník, vjazd):** od 30 €
- **Chata a rekreačný objekt (napr. Kubínska hoľa a okolie):** od 45 €
- **Parkoviská, firemné areály a väčšie plochy:** od 70 € (alebo individuálne podľa m²)
- **Doplnkové služby (posyp soľou/štrkom, odvoz snehu):** od 15 € / dohodou

## 5. Postup tvorby webu
1. Pôjdeme postupne krok po kroku.
2. Najprv vizuálna identita (logo dizajn, farby, typografia), až potom samotné kódovanie.
3. Sekcie budeme tvoriť postupne.
4. Prvá verzia bude statická – žiadne prihlasovanie, online platby kartou, recenzie ani backendové odosielanie formulára (formulár v 1. verzii presmeruje/odkáže na kontaktné údaje).

## 6. Inšpirácia
- Páči sa mi web:
  - https://www.odpratavanie-snehu.sk/kontakt/
  - Celkom sa mi páčia farby a čistota, ale nepáči sa mi celkové rozloženie stránky – použijeme vlastnú štruktúru.
  - https://snowdaycalculator.io/snow-accumulation-calculator/
  - Na tejto stránke sa mi páči efekt pohybujúceho sa snehu a rozloženie cez „okná“ (karty). **Padajúci sneh bude iba hore v Hero sekcii, nie na celej stránke.**

## 7. Technicky
- Web bude v **HTML + CSS**.
- **JavaScript** použijeme na:
  - jemný efekt padajúceho snehu v Hero sekcii,
  - interaktívny posuvník pre fotografie **Pred a po odhrnutí**,
  - obsluhu formulára (validácia a v 1. verzii nasmerovanie na kontaktné údaje).
