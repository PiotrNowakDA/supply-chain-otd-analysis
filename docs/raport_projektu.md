# Praktyczne wyzwanie 2: Optymalizacja łańcucha dostaw - Supply Chain BI

**Zasoby projektu:**
* **Interaktywny dashboard (Tableau Public):** [Dashboard](https://public.tableau.com/app/profile/piotr.nowak8276/viz/SupplyChainOn-TimeDeliveryAnalysis/Dashboard1?publish=yes)
* **Kod analizy i wizualizacje Python (Google Colab):** [Google Colab](https://colab.research.google.com/drive/1Q0ywYyMC9gcKNeDpOWbH56L4dn49C-NU?usp=sharing)
* **Oryginalny dokument:** [Google Docs](https://docs.google.com/document/d/1nAowV9AMLJ5BbLCiN_Q5JiOHJ42qS8pRKUVPK7Pm9FA/edit?usp=sharing)

---

## Przygotowanie i czyszczenie danych

Analizę przeprowadzono w języku Python (środowisko Google Colab z wykorzystaniem bibliotek *pandas* i *numpy*) na historycznym zbiorze danych logistycznych obejmującym zamówienia, pozycje koszyka, metody wysyłki oraz dane geograficzne klientów i dostaw.

* **Audyt jakości i czyszczenie struktury:** Zweryfikowano kompletność rekordów oraz brak duplikatów na poziomie klucza pozycji zamówienia (*order_item_id*). Usunięto kolumny zbędne z punktu widzenia analityki logistycznej oraz dane wrażliwe/osobowe (m.in. imiona, nazwiska, adresy e-mail, hasła oraz linki do zdjęć produktów), redukując tabelę z 53 do 37 kluczowych kolumn.
* **Standaryzacja typów danych i nazewnictwa:** Ujednolicono nazwy wszystkich kolumn do formatu *snake_case*, a kolumny dat (*order_date* oraz *shipping_date*) przekonwertowano do typu *datetime*, wyodrębniając dodatkowe wymiary czasowe (rok i miesiąc zamówienia) na potrzeby filtrowania.
* **Obsługa zamówień anulowanych:** Zidentyfikowano zamówienia o statusie *Shipping canceled* i wykluczono je z kalkulacji wskaźników terminowości (*Late Delivery Rate*, *OTD Rate*, średnie opóźnienie), aby nie zniekształcać oceny wydajności zrealizowanych dostaw.

## Krótki opis modelu danych

Model analityczny (*supply_chain_ready.csv*) ma postać płaskiej tabeli faktów i wymiarów na poziomie **pojedynczej pozycji zamówienia (*order_item_id*)**, gdzie wiele pozycji może należeć do jednego zamówienia (*order_id*).

* **Wymiary analityczne:**
  * Czas (*order_year, order_month*)
  * Geografia dostawy (*market, order_region, order_country, order_city*)
  * Logistyka (*shipping_mode, delivery_status*)
  * Produkt (*category_name, product_name*)
  * Klient (*customer_id, customer_segment*)
* **Wyprowadzone kolumny analityczne:**
  * *shipping_delay_days* - różnica między rzeczywistym a planowanym czasem wysyłki (*days_shipping_real - days_shipment_scheduled*),
  * *is_late* - flaga binarna (*1* dla dostaw z opóźnieniem *shipping_delay_days > 0*, *0* dla dostaw terminowych i przed czasem),
  * *delay_category* - kategoryzacja odchylenia (*Przed czasem*, *Na czas*, *Opóźnienie 1–2 dni*, *Opóźnienie >2 dni*),
  * *revenue_at_risk* oraz *profit_at_risk* - wartość sprzedaży oraz zysku przypisana do pozycji zrealizowanych z opóźnieniem,
  * *poziom_priorytetu* - kategoria pilności interwencji wyznaczona na podstawie Indeksu Priorytetu Interwencji.
* **Zasada agregacji w raportowaniu:** Aby uniknąć wielokrotnego zliczania tego samego zamówienia wielopozycyjnego, wszystkie miary wolumenowe i procentowe liczono na poziomie unikalnych identyfikatorów zamówień (*COUNTD(order_id)*), natomiast miary finansowe agregowano na poziomie pozycji koszyka.

## Analiza przyczyn źródłowych (Root Cause Analysis)

W celu zidentyfikowania czynników powiązanych z opóźnieniami przeanalizowano rozkład odchyleń czasowych w przekroju metod wysyłki, rynków, regionów dostawy oraz kategorii produktowych:

* **Rozkład odchyleń czasowych:** Większość opóźnień mieści się w przedziale od 1 do 4 dni powyżej planu, przy czym rozkład ten jest silnie uzależniony od wybranej klasy wysyłki.
* **Metody wysyłki (*Shipping Mode*) a obietnice SLA:** Analiza wykazała, że w usługach ekspresowych rzeczywisty czas realizacji systematycznie przekracza czas deklarowany na wszystkich rynkach - dla **First Class** średni czas realizacji wynosi **2,0 dni** przy planowanym **1,0 dniu** (**100,0% opóźnień**), a dla **Second Class** wynosi **4,0 dni** przy planowanych **2,0 dniach** (**80,0% opóźnień**). Usługa **Standard Class** cechuje się najniższym odsetkiem opóźnień (**39,8%**), ale ze względu na ok. 60% udział w wolumenie zamówień generuje największą łączną ekspozycję finansową.
* **Wymiar geograficzny i produktowy:** Najwyższą skalę opóźnień pod względem wolumenu i wartości sprzedaży odnotowano na rynkach **Europe** oraz **LATAM** (szczególnie w regionach **Western Europe**, **Central America** i **South America**), a wśród grup produktowych największy udział w *Revenue at Risk* mają wysokowartościowe kategorie sportowe i rekreacyjne (**Fishing**, **Cleats**, **Camping & Hiking**, **Cardio Equipment**).

## Kluczowe wskaźniki efektywności (KPI): doprecyzowanie definicji

Wszystkie wskaźniki ilościowe oraz procentowe zostały obliczone na poziomie unikalnych, zrealizowanych zamówień (*COUNTD(order_id)*) z wyłączeniem przesyłek anulowanych o statusie *Shipping canceled*. W skali całego analizowanego okresu odnotowano **36 048 opóźnionych zamówień** (**Late Delivery Rate na poziomie 57,3%**, przy wskaźniku terminowości **OTD wynoszącym 42,7%**), które dotknęły **16 018 unikalnych klientów**, a średnie odchylenie dla przesyłek spóźnionych wyniosło **1,62 dnia**.

* **Revenue at Risk oraz Profit at Risk (interpretacja finansowa):** Wskaźniki te określają łączną wartość sprzedaży oraz marży powiązaną z zamówieniami dostarczonymi po deklarowanym terminie (odpowiednio **20 126 395 USD** wartości sprzedaży oraz odpowiadająca im marża). **Nie są to rzeczywiście poniesione ani zaksięgowane straty finansowe**, lecz **miara ekspozycji na ryzyko biznesowe** - wskazuje ona, jaka część przychodu i zysku firmy była narażona na reklamacje, zwroty lub utratę lojalności klientów (*churn*) wskutek niedotrzymania terminu dostawy. W raporcie oraz na dashboardzie kwota **20 126 395 USD** została wyliczona na podstawie wartości sprzedaży brutto (*Sales*), co stanowi górne oszacowanie ekspozycji.
* **Dobór miary sprzedaży (*Order Item Total* vs *Sales*):** W strukturze zbioru danych kolumna *Sales* reprezentuje wartość sprzedaży brutto przed rabatami (*cena katalogowa* × *liczba sztuk*), natomiast *Order Item Total* odzwierciedla rzeczywistą kwotę transakcyjną po uwzględnieniu rabatów (*Sales - Order Item Discount*). Do raportowania rzeczywistej ekspozycji przychodowej właściwszą miarą biznesową jest *Order Item Total* (przychód netto zapłacony przez klienta), natomiast *Sales* stanowi górne oszacowanie ekspozycji w cenach katalogowych.

## Ranking problematycznych obszarów: metodologia priorytetyzacji

Aby wskazać obszary wymagające interwencji w pierwszej kolejności, zbudowano wielokryterialny **Indeks Priorytetu Interwencji (0–100 pkt)** dla kombinacji *Rynek × Region dostawy × Metoda wysyłki* (z wykluczeniem tras niszowych poniżej 50 zamówień).

* **Dobór wag i progów decyzyjnych:** Wagi poszczególnych składowych - **40% dla *Revenue at Risk***, **35% dla liczby opóźnionych zamówień** oraz **25% dla *Late Delivery Rate (%)*** - mają charakter **ekspercki**. Zostały dobrane tak, aby zrównoważyć perspektywę finansową, obciążenie operacyjne obsługi klienta oraz procentową awaryjność procesu, eliminując ryzyko nadania najwyższego priorytetu małym trasom o marginalnym znaczeniu dla wyniku firmy. Na podstawie rozkładu wartości indeksu wyznaczono trzy umowne koszyki decyzyjne: **1. Krytyczny (od 55 pkt)**, **2. Wysoki (35–54 pkt)** oraz **3. Umiarkowany (poniżej 35 pkt)**.
* **Zachowanie rankingu przy filtrowaniu:** Flaga *poziom_priorytetu* została wyznaczona **statycznie** na etapie przygotowania danych w Pythonie dla pełnego zbioru. Takie rozwiązanie pozwala zachować stały punkt odniesienia podczas filtrowania dashboardu (np. po wybranym roku czy rynku menedżer nadal widzi, które trasy są krytyczne w skali całej firmy, bez zniekształcania skali przez mniejszą próbę). W przypadku potrzeby porównywania tras wyłącznie wewnątrz jednego regionu lub roku rekomendowanym rozszerzeniem jest dynamiczny ranking liczony w Tableau na bieżąco po zastosowaniu filtrów.

## Interaktywny dashboard analityczny (Tableau Public)

### Struktura dashboardu i zakres prezentowanych danych

* **Pasek kluczowych wskaźników (KPI Cards) - skala problemu:** Prezentuje zagregowane miary dla zrealizowanych zamówień: **Late Delivery Rate (57,3%)**, **OTD Rate (42,7%)**, **Late Orders (36 048)**, **Avg Delay dla przesyłek spóźnionych (1,62 dnia)**, **Revenue at Risk (20 126 395 USD)** oraz **Affected Customers (16 018)**.
* **Mapa geograficzna dostaw - lokalizacja opóźnień:** Wizualizacja została zbudowana w oparciu o pole *order_country*, które zgodnie ze strukturą zbioru oznacza **faktyczny kraj docelowy dostawy zamówienia** (w odróżnieniu od *customer_country*, czyli kraju rejestracji klienta). Wielkość punktów odzwierciedla *Revenue at Risk*, a kolor *Late Delivery Rate (%)*. Należy zaznaczyć, że mapa agreguje dane do poziomu **centroidów całych krajów** (nie dokładnych adresów dostawy), a **5 lokalizacji** o niestandardowym nazewnictwie nie zostało zmapowanych przez słownik geograficzny Tableau (*5 unknown*), pozostając jednak w pełni ujętymi w kartach KPI oraz pozostałych wykresach.
* **Analiza metod transportu (Shipping Mode) - porównanie czasu planowanego i rzeczywistego:** Zestawia średni czas deklarowany (*days_shipment_scheduled*) z rzeczywistym czasem realizacji (*days_shipping_real*) dla każdej klasy wysyłki:
  * **First Class:** planowany czas **1,0 dzień** vs rzeczywisty **2,0 dni** (**100,0% opóźnień**),
  * **Second Class:** planowany czas **2,0 dni** vs rzeczywisty **4,0 dni** (**80,0% opóźnień**),
  * **Same Day:** planowany czas **0,0 dni** vs rzeczywisty **0,5 dnia** (**48,4% opóźnień**),
  * **Standard Class:** planowany czas **4,0 dni** vs rzeczywisty **4,0 dni** (**39,8% opóźnień**).
* **Analiza kategorii produktowych (Top 10 wg Revenue at Risk):** Wskazuje grupy asortymentowe o najwyższej wartości zagrożonej sprzedaży, na czele z kategoriami **Fishing (~3,8 mln USD)**, **Cleats (~2,43 mln USD)**, **Camping & Hiking (~2,25 mln USD)** oraz **Cardio Equipment (~2 mln USD)**.
* **Macierz priorytetów interwencji:** Wykres punktowy zestawiający *Late Delivery Rate (%)* oraz *Revenue at Risk* dla kombinacji regionu i metody wysyłki, z podziałem na cztery kwadranty wyznaczone liniami średniej oraz kolorami przypisanymi do *poziom_priorytetu*.

## Wnioski i rekomendacje biznesowe

### Podsumowanie wyników analizy

1. **Systematyczna rozbieżność między czasem planowanym a rzeczywistym w usługach ekspresowych:** Dane pokazują, że w usłudze **First Class** rzeczywisty czas realizacji wynosi średnio **2,0 dni** wobec deklarowanego **1,0 dnia** (co skutkuje **100,0%** opóźnień), natomiast w **Second Class** rzeczywisty czas wynosi **4,0 dni** wobec planowanych **2,0 dni** (**80,0%** opóźnień). Zjawisko to powtarza się z niemal identycznym natężeniem na wszystkich rynkach. Ponieważ zbiór danych nie rozdziela czasu kompletacji magazynowej od czasu transportu u przewoźnika, wyniki te nie przesądzają jednoznacznie, czy problem wynika wyłącznie z błędnej konfiguracji SLA w systemie zamówień, czy ze stałego opóźnienia na etapie wydania paczki z magazynu. Wskazują jednak na **systemowe niedopasowanie obietnic terminu do faktycznej wydajności procesu**.
2. **Koncentracja ekspozycji finansowej w Europie i Ameryce Łacińskiej oraz w klasie Standard Class:** Najwyższe wartości *Revenue at Risk* generują regiony **Western Europe**, **Central America** oraz **South America**, szczególnie w ramach usługi **Standard Class**. Choć ma ona najniższy odsetek opóźnień (**39,8%**), odpowiada za największy wolumen zamówień, przez co generuje najwyższą łączną wartość przychodu narażonego na ryzyko.
3. **Wysokowartościowe kategorie sportowe i rekreacyjne jako główny nośnik zagrożonej marży:** Opóźnienia w kategoriach o wysokiej cenie jednostkowej (**Fishing**, **Cleats**, **Camping & Hiking**, **Cardio Equipment**) generują największą jednostkową ekspozycję finansową i wymagają priorytetowej ochrony operacyjnej.

### Rekomendacje biznesowe dla zarządu i zespołu logistyki

1. **Audyt podziału czasu realizacji (magazyn vs przewoźnik) oraz urealnienie SLA dla First Class i Second Class (horyzont: 1–2 miesiące):**
   * **Uzasadnienie z danych:** Skoro dla *First Class* średni rzeczywisty czas wynosi **2,0 dni** (przy planowanym 1 dniu), a dla *Second Class* wynosi **4,0 dni** (przy planowanych 2 dniach), obecne obietnice są niedotrzymywane w 80–100% przypadków.
   * **Działanie:** W pierwszym kroku należy rozdzielić w systemie WMS/TMS czas kompletacji w magazynie od czasu transportu, aby ustalić, czy opóźnienie o 1–2 dni powstaje przed wysyłką, czy w trasie. Jeżeli skrócenie czasu operacyjnego nie jest możliwe bez nieproporcjonalnego wzrostu kosztów, należy skorygować komunikowane klientom SLA w sklepie internetowym: dla **First Class z 1 na 2 dni** (co pokrywa historyczną średnią realizacji), a dla **Second Class z 2 na 3–4 dni** (poprzedzając zmianę testem A/B wpływu na konwersję w koszyku).
   * **Oczekiwany efekt:** Dopasowanie obietnic sprzedażowych do realnych możliwości logistycznych, ograniczenie liczby reklamacji oraz poprawa wiarygodności marki.
2. **Przegląd procesów logistycznych na kluczowych trasach w Europie i Ameryce Łacińskiej (horyzont: 1–3 miesiące):**
   * **Działanie:** Przeprowadzenie szczegółowego audytu wydajności przewoźników oraz harmonogramów wysyłek w regionach o najwyższym Indeksie Priorytetu Interwencji: **Western Europe**, **Central America** oraz **South America** (ze szczególnym uwzględnieniem wolumenowej usługi *Standard Class*).
   * **Oczekiwany efekt:** Redukcja opóźnień w obszarach generujących największą łączną wartość *Revenue at Risk*.
3. **Priorytetowa ścieżka kompletacji (Fast Track) i proaktywna komunikacja dla kategorii wysokowartościowych (horyzont: 1–2 miesiące):**
   * **Działanie:** Nadanie priorytetu kompletacji magazynowej zamówieniom zawierającym produkty z kategorii o najwyższej ekspozycji finansowej (**Fishing**, **Cleats**, **Camping & Hiking**, **Cardio Equipment**) oraz wdrożenie automatycznych powiadomień dla klienta w przypadku wykrycia opóźnienia na etapie wydania paczki.
   * **Oczekiwany efekt:** Ograniczenie ryzyka zwrotów i utraty klientów w najbardziej rentownych segmentach asortymentu.
