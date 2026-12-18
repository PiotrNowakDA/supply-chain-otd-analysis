# Global Supply Chain - Analiza Opóźnień i Ryzyka Finansowego (OTD & BI)

[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-ETL%20%26%20KPI-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Tableau](https://img.shields.io/badge/Tableau%20Public-Dashboard-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/piotr.nowak8276/viz/SupplyChainOn-TimeDeliveryAnalysis/Dashboard1?publish=yes)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/1Q0ywYyMC9gcKNeDpOWbH56L4dn49C-NU?usp=sharing)

Kompleksowy projekt analityczny (End-to-End BI) badający przyczyny opóźnień w globalnym łańcuchu dostaw na zbiorze **DataCo Smart Supply Chain** (`180 519` pozycji zamówień, `2015–2018`). Projekt łączy czyszczenie danych i analizę przyczyn źródłowych (Python), interaktywny dashboard zarządczy (Tableau Public) oraz dokumentację biznesową z rekomendacjami dla zespołu logistyki.

---

## Zasoby projektu

| Zasób | Opis | Link |
| :--- | :--- | :--- |
| **Dashboard BI (Tableau Public)** | Interaktywna wizualizacja KPI, mapy dostaw, SLA, kategorii i macierzy priorytetów | [Otwórz dashboard](https://public.tableau.com/app/profile/piotr.nowak8276/viz/SupplyChainOn-TimeDeliveryAnalysis/Dashboard1?publish=yes) |
| **Notebook Python (Google Colab)** | Pełny pipeline ETL, budowa modelu, kalkulacja KPI i 5 zestawów wykresów RCA | [Otwórz w Google Colab](https://colab.research.google.com/drive/1Q0ywYyMC9gcKNeDpOWbH56L4dn49C-NU?usp=sharing) / [Plik `.ipynb` w repo](notebooks/supply_chain_otd_analysis.ipynb) |
| **Dokumentacja i wnioski (Google Docs)** | Pełny opis metodologii, dashboardu i rekomendacji biznesowych | [Otwórz Google Docs](https://docs.google.com/document/d/1nAowV9AMLJ5BbLCiN_Q5JiOHJ42qS8pRKUVPK7Pm9FA/edit?usp=sharing) / [Wersja Markdown w repo](docs/raport_projektu.md) |
| **Źródło danych (Kaggle)** | *DataCo Smart Supply Chain for Big Data Analysis* (`DataCoSupplyChainDataset.csv`) | [Pobierz z Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) |

---

## Interaktywny dashboard (Tableau Public)

![Dashboard Tableau - Analiza opóźnień w łańcuchu dostaw (Supply Chain OTD & Bottlenecks)](images/dashboard_overview.png)

*Interaktywna wersja z działającymi filtrami dostępna jest pod linkiem do [Tableau Public](https://public.tableau.com/app/profile/piotr.nowak8276/viz/SupplyChainOn-TimeDeliveryAnalysis/Dashboard1?publish=yes).*

### Elementy dashboardu
* **Filtry globalne:** `market`, `shipping_mode`, `poziom_priorytetu`, `order_year`.
* **Pasek KPI (6 kart):** `Late Delivery Rate (%)` (**57,3%**), `OTD Rate (%)` (**42,7%**), `Affected Customers` (**16 018**), `Avg Delay (Late Days)` (**1,62 dni**), `Late Orders` (**36 048**), `Revenue at Risk` (**20 126 395 USD**).
* **Gdzie występują opóźnienia? (mapa świata):** bazuje na `order_country` (faktyczny kraj docelowy dostawy; centroidy krajów). Wielkość punktu odpowiada *Revenue at Risk*, kolor (niebieski–czerwony) - *Late Delivery Rate (%)*. *Uwaga techniczna:* 5 lokalizacji o niestandardowym nazewnictwie (`5 unknown`) nie zostało zmapowanych w słowniku Tableau, ale są w pełni uwzględnione w KPI i pozostałych wykresach.
* **Weryfikacja obietnic SLA metod wysyłki:** porównanie `Planowany czas (dni)` vs `Rzeczywisty czas (dni)` dla `First Class`, `Second Class`, `Same Day` i `Standard Class`.
* **Top Kategorie (Top 10 wg Revenue at Risk):** `Fishing`, `Cleats`, `Camping & Hiking`, `Cardio Equipment`, `Women's Apparel`, `Water Sports`, `Indoor/Outdoor Games`, `Men's Footwear`, `Shop By Sport`, `Computers`.
* **Obszary wymagające natychmiastowej reakcji:** macierz priorytetów (`Late Delivery Rate %` vs `Revenue at Risk`) z liniami średniej (*Average*), wielkością punktu odpowiadającą `Late Orders` oraz kolorowaniem wg `poziom_priorytetu` (`1. Krytyczny`, `2. Wysoki`, `3. Umiarkowany`). Na wykresie wyraźnie wyodrębniają się trzy pionowe skupiska odpowiadające klasom wysyłki (`Standard Class` ok. 40%, `Second Class` ok. 80%, `First Class` 100%).

---

## Kluczowe wskaźniki (KPI)

Wszystkie miary ilościowe i procentowe wyliczono na poziomie unikalnych, zrealizowanych zamówień (`COUNTD(order_id)`), z wyłączeniem przesyłek anulowanych (`Shipping canceled`), aby nie zniekształcały oceny realnej terminowości transportu. Miary finansowe zagregowano na poziomie pozycji zamówienia (`order_item_id`).

| Wskaźnik KPI | Wartość |
| :--- | ---: |
| Zrealizowane zamówienia (bez anulowanych) | **62 897** |
| Anulowane zamówienia (wyłączone z OTD) | **2 855** |
| Liczba opóźnionych zamówień (`Late Orders`) | **36 048** |
| **Late Delivery Rate (%)** | **57,31%** *(57,3% na dashboardzie)* |
| **On-Time Delivery Rate (OTD %)** | **42,69%** *(42,7% na dashboardzie)* |
| Średnie odchylenie wysyłki (wszystkie paczki) | **0,57 dni** |
| Średni czas opóźnienia (tylko paczki spóźnione) | **1,62 dni** |
| **Revenue at Risk** *(brutto, wg `Sales`)* | **20 126 395,27 USD** *(57,15% sprzedaży)* |
| **Profit at Risk** | **2 140 051,68 USD** |
| Poszkodowani klienci (unikalni) | **16 018** *(z 20 261)* |

> **Interpretacja finansowa:** *Revenue at Risk* i *Profit at Risk* **nie oznaczają zaksięgowanych strat**, lecz miarę ekspozycji na ryzyko biznesowe (wartość sprzedaży i marży narażona na reklamacje, zwroty lub utratę klienta wskutek opóźnienia). Kolumna `Sales` stanowi górne oszacowanie ekspozycji brutto (przed rabatami), natomiast `Order Item Total` odzwierciedla rzeczywistą kwotę transakcyjną po rabatach.

---

## Analiza przyczyn źródłowych (Root Cause Analysis - Python / Colab)

### Rozkład odchyleń czasowych i matryca Rynek × Metoda wysyłki

![A. Rozkład odchylenia czasu wysyłki i B. Odsetek opóźnień: Rynek vs Metoda wysyłki](images/01_delay_distribution_heatmap.png)

* **Dominacja opóźnień 1–2-dniowych (1A):** Spośród `62 897` zrealizowanych zamówień `15 127` wysłano przed czasem (`-2` dni: `7 610`; `-1` dzień: `7 517`), a `11 722` dokładnie w terminie. Wśród `36 048` zamówień opóźnionych aż **31 140 (86,4%)** ma odchylenie **+1 dzień (`21 130`) lub +2 dni (`10 010`)**, a pozostałe `4 908` (**13,6%**) opóźnia się o **3–4 dni** (`2 452` i `2 456`).
* **Identyczny wzorzec na każdym rynku (1B):** Heatmapa dowodzi, że odsetek opóźnień jest niemal stały między wszystkimi 5 rynkami (*Africa, Europe, LATAM, Pacific Asia, USCA*), a silnie zależy wyłącznie od **metody wysyłki**:
  * **First Class:** `100,0%` na każdym rynku,
  * **Second Class:** `79,4%–80,4%`,
  * **Same Day:** `45,6%–50,8%`,
  * **Standard Class:** `39,3%–40,4%`.

---

### Metody wysyłki (`Shipping Mode`) vs obietnice SLA

![A. Awaryjność metod transportu i B. Planowany vs rzeczywisty czas dostawy](images/02_shipping_mode_sla.png)

| Metoda wysyłki | Zamówienia | Opóźnione | Late Rate (%) | OTD (%) | Udział w opóźnieniach (%) | Plan vs Rzeczywistość (dni) | Śr. opóźnienie spóźnionych (dni) | Revenue at Risk (USD) |
| :--- | ---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: |
| **First Class** | 9 602 | 9 602 | **100,00%** | 0,00% | 26,64% | `1,00d` vs `2,00d` | 1,0 | 5 408 068,56 |
| **Second Class** | 12 256 | 9 803 | **79,99%** | 20,01% | 27,19% | `2,00d` vs `4,00d` | 2,5 | 5 477 446,44 |
| **Same Day** | 3 407 | 1 648 | **48,37%** | 51,63% | 4,57% | `0,00d` vs `0,48d` | 1,0 | 876 276,89 |
| **Standard Class** | 37 632 | 14 995 | **39,85%** | 60,15% | 41,60% | `4,00d` vs `3,99d` | 1,5 | **8 364 603,38** |

* W usługach ekspresowych (**First Class** i **Second Class**) średni rzeczywisty czas dostawy jest **dokładnie 2× dłuższy od zadeklarowanego SLA** (odpowiednio `2,00d` vs `1,00d` i `4,00d` vs `2,00d`).
* Usługa **Standard Class** notuje najniższy odsetek opóźnień (`39,8%` na wykresie; średnia niemal idealnie pokrywa się z planem: `3,99d` vs `4,00d`), lecz ze względu na największy wolumen odpowiada za **41,6%** wszystkich opóźnień i najwyższy *Revenue at Risk* (**8,36 mln USD**).

---

### Wymiar geograficzny (23 regiony dostawy)

![A. Liczba opóźnionych zamówień według regionu i B. Odsetek opóźnień w regionach](images/03_regions_delay_analysis.png)

* **Duża koncentracja wolumenu (3A):** Najwięcej opóźnionych zamówień przypada na **Western Europe** (`5 585`), **Central America** (`5 156`) i **South America** (`2 696`).
* **Płaski profil awaryjności (3B):** Mimo ogromnych różnic w skali zamówień między regionami (od ponad 5,5 tys. w *Western Europe* do ~100–200 w *Central Asia* i *Canada*), odsetek opóźnień we wszystkich 23 regionach oscyluje blisko średniej globalnej **57,3%** (od ok. `52–53%` w *Canada* i *West Africa* do ok. `60%` w *Central Africa*). Potwierdza to **systemowy**, a nie lokalny charakter problemu.

| Top 10 regionów dostawy | Zamówienia | Opóźnione | Late Rate (%) | Udział w opóźnieniach (%) | Śr. opóźnienie spóźnionych (dni) | Revenue at Risk (USD) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Western Europe** | 9 563 | 5 585 | 58,40% | 15,49% | 1,63 | 3 292 013,64 |
| **Central America** | 9 001 | 5 156 | 57,28% | 14,30% | 1,61 | 3 110 260,23 |
| **South America** | 4 738 | 2 696 | 56,90% | 7,48% | 1,62 | 1 606 545,92 |
| **Southeast Asia** | 4 173 | 2 421 | 58,02% | 6,72% | 1,62 | 1 073 898,39 |
| **Oceania** | 4 175 | 2 382 | 57,05% | 6,61% | 1,61 | 1 079 244,38 |
| **Northern Europe** | 3 564 | 1 996 | 56,00% | 5,54% | 1,63 | 1 153 862,62 |
| **Southern Europe** | 3 390 | 1 895 | 55,90% | 5,26% | 1,59 | 1 100 896,57 |
| **South Asia** | 3 219 | 1 865 | 57,94% | 5,17% | 1,64 | 871 471,66 |
| **Eastern Asia** | 3 171 | 1 818 | 57,33% | 5,04% | 1,63 | 811 474,28 |
| **Caribbean** | 2 675 | 1 487 | 55,59% | 4,13% | 1,62 | 872 376,53 |

---

### Kategorie produktowe: wolumen pozycji vs odsetek opóźnień vs wartość sprzedaży

![A. Top 15 kategorii wg liczby opóźnionych pozycji i B. Top 15 kategorii wg odsetka opóźnień](images/04_categories_delay_analysis.png)

* **Wolumen opóźnionych pozycji (4A):** Zestawienie obejmuje pozycje zamówienia (*order items*). Wyraźnie dominuje **9 głównych kategorii sportowo-odzieżowych** - na czele z *Cleats*, *Men's Footwear*, *Women's Apparel*, *Indoor/Outdoor Games*, *Fishing*, *Water Sports*, *Camping & Hiking*, *Cardio Equipment* i *Shop By Sport* (od ~6 tys. do ~13,5 tys. opóźnionych pozycji), po czym następuje gwałtowny spadek do *Electronics* (poniżej 2 tys.) i kolejnych kategorii.
* **Jednolity odsetek opóźnień (4B):** Przy progu min. 100 pozycji najwyższy wskaźnik opóźnień mają *Lacrosse* (~62%), *Pet Supplies* (~61%) oraz *Cameras* (~61%) - jednak cała czołówka Top 15 mieści się tuż powyżej średniej dla pozycji (**57,3%**), co oznacza brak pojedynczej „toksycznej” kategorii.
* **Perspektywa finansowa (dashboard Tableau):** Po przeliczeniu na wartość sprzedaży zagrożonej opóźnieniami (*Revenue at Risk*) liderami stają się kategorie o wyższej wartości koszyka: **Fishing** (`~3,8 mln USD`), **Cleats** (`~2,43 mln USD`), **Camping & Hiking** (`~2,25 mln USD`) oraz **Cardio Equipment** (`~2 mln USD`).

---

### Wpływ biznesowy opóźnień: regiony na osi ryzyka finansowego

![Wpływ biznesowy opóźnień: Odsetek opóźnień vs Revenue at Risk (rozmiar = profit_at_risk)](images/05_revenue_vs_late_rate_bubble.png)

* Wykres bąbelkowy zestawia `Late Delivery Rate (%)` z `Revenue at Risk (USD)` dla wszystkich 23 regionów (kolor = `market`, wielkość punktu = `profit_at_risk`, przerywane linie = średnia globalna `57,3%` oraz próg ok. `750 tys. USD`).
* **Western Europe** znajduje się jako jedyny region o ogromnej skali w najbardziej krytycznym prawym górnym kwadrancie (`58,4%`, **3,29 mln USD**), a tuż za nim pod względem ekspozycji stoi **Central America** (`57,3%`, **3,11 mln USD**) oraz **South America** (`56,9%`, **1,61 mln USD**).

---

## Przygotowanie danych i model analityczny

### Etap ETL (Python / Google Colab)
| Parametr | Stan przed czyszczeniem (Raw) | Stan po czyszczeniu (Clean) |
| :--- | :--- | :--- |
| **Rozmiar zbioru** | 180 519 wierszy × 53 kolumny | **180 519 wierszy × 37 kolumn** (po dodaniu kolumn analitycznych: **43+**) |
| **Kodowanie i duplikaty** | `ISO-8859-1`; 0 duplikatów wierszy i klucza `Order Item Id` | Zweryfikowano unikalność (`drop_duplicates()`) |
| **Braki danych (`nulls`)** | `Product Description` (100%), `Order Zipcode` (86,24%), `Customer Lname` (8), `Customer Zipcode` (3) | **0 brakujących wartości** |
| **Usunięte kolumny** | Dane PII, `Product Image`, stała `Product Status`, 5 zduplikowanych kolumn | Usunięte (16 kolumn) |
| **Format dat i walidacja** | Tekst (`object`) | `datetime64[ns]`; 0 błędów chronologii i ujemnych czasów (`01.01.2015–31.01.2018`) |
| **Nazewnictwo kolumn** | Niespójne | Ujednolicone (`snake_case`) |

### Model danych (`supply_chain_ready.csv`)
Płaska tabela faktów i wymiarów (*One Big Table*) na poziomie pojedynczej pozycji zamówienia (`order_item_id`), wzbogacona o wyprowadzone miary i wymiary:
* `shipping_delay_days` - różnica `days_shipping_real - days_shipment_scheduled`,
* `is_late` - flaga binarna opóźnienia (`1` / `0`),
* `delay_category` - kategoryzacja terminowości,
* `revenue_at_risk` oraz `profit_at_risk` - wartość sprzedaży i zysku dla opóźnionych pozycji,
* `order_year`, `order_month` - wymiary czasowe,
* `poziom_priorytetu` - statyczna kategoria pilności interwencji (0–100 pkt).

### Indeks Priorytetu Interwencji (0–100 pkt)
Dla kombinacji *Rynek × Region dostawy × Metoda wysyłki* (z wykluczeniem tras < 50 zamówień) zastosowano eksperckie wagi:
* **40%** - *Revenue at Risk*,
* **35%** - liczba opóźnionych zamówień,
* **25%** - *Late Delivery Rate (%)*.

Koszyki decyzyjne: **1. Krytyczny** (`≥ 55 pkt`), **2. Wysoki** (`35–54 pkt`), **3. Umiarkowany** (`< 35 pkt`).

---

## Wnioski i rekomendacje biznesowe

1. **Audyt podziału czasu realizacji (magazyn vs przewoźnik) i urealnienie SLA (1–2 mies.)**
   * *Problem:* W usługach **First Class** (`2,00d` vs `1,00d`; **100%**) i **Second Class** (`4,00d` vs `2,00d`; **80%**) obietnice SLA są systematycznie niedotrzymywane na wszystkich rynkach.
   * *Działanie:* Rozdzielenie w WMS/TMS czasu kompletacji magazynowej od czasu transportu; przy braku możliwości skrócenia procesu - korekta SLA w sklepie (First Class: `1 → 2 dni`, Second Class: `2 → 3–4 dni` po teście A/B wpływu na konwersję).
   * *Efekt:* Dopasowanie obietnic do realiów operacyjnych, spadek reklamacji i ochrona wiarygodności marki.

2. **Przegląd tras kluczowych w Europie i Ameryce Łacińskiej (1–3 mies.)**
   * *Działanie:* Audyt przewoźników i harmonogramów wysyłek dla **Western Europe**, **Central America** oraz **South America**, ze szczególnym naciskiem na wolumenową usługę **Standard Class**.
   * *Efekt:* Redukcja opóźnień w obszarach generujących największą łączną wartość *Revenue at Risk*.

3. **Ścieżka Fast Track i proaktywna komunikacja dla kategorii wysokowartościowych (1–2 mies.)**
   * *Działanie:* Priorytetowa kompletacja magazynowa dla kategorii **Fishing**, **Cleats**, **Camping & Hiking** oraz **Cardio Equipment** + automatyczne powiadomienia klienta przy opóźnieniu na etapie wydania paczki.
   * *Efekt:* Mniejsze ryzyko zwrotów i utraty klientów w najbardziej wartościowych segmentach.

---

## Struktura repozytorium

```text
supply-chain-otd-analysis/
├── README.md                                  # Opis projektu, KPI, wykresy, wnioski i linki
├── .gitignore                                 # Wykluczenie lokalnych plików CSV/tmp
├── docs/
│   └── raport_projektu.md                     # Pełny opis projektu i wniosków (kopia Google Docs)
├── notebooks/
│   └── supply_chain_otd_analysis.ipynb        # Kompletny notebook z Google Colab (kod + wykresy)
└── images/
    ├── dashboard_overview.png                 # Zrzut ekranu dashboardu z Tableau Public
    ├── 01_delay_distribution_heatmap.png      # Wykres 1 A + B (rozkład odchylenia + heatmapa)
    ├── 02_shipping_mode_sla.png               # Wykres 2 A + B (awaryjność i SLA metod wysyłki)
    ├── 03_regions_delay_analysis.png          # Wykres 3 A + B (wolumen i % opóźnień wg regionu)
    ├── 04_categories_delay_analysis.png       # Wykres 4 A + B (Top 15 kategorii wg wolumenu i %)
    └── 05_revenue_vs_late_rate_bubble.png     # Wykres 5 (Late Rate vs Revenue & Profit at Risk)
```

---

## Technologie i uruchomienie

**Stack:** Python (`pandas`, `numpy`, `matplotlib`, `seaborn`, `kagglehub`), Google Colab, Tableau Public, Google Docs.

Aby odtworzyć analizę:
1. Otwórz [`notebooks/supply_chain_otd_analysis.ipynb`](notebooks/supply_chain_otd_analysis.ipynb) w **Google Colab** (lub kliknij przycisk na górze README).
2. Uruchom komórki po kolei - pierwsza komórka automatycznie pobiera zbiór `shashwatwork/dataco-smart-supply-chain-for-big-data-analysis` za pomocą `kagglehub`.
