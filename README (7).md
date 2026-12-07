# Traffic Flow Optimization in a City Grid Using Dijkstra and A*

- **Lënda:** Design and Analysis of Algorithms
- **Ambienti:** Kaggle Notebook (Python)
- **Skedari kryesor:** `traffic-optimization-dijkstra-astar.ipynb`

## 1. Përshkrimi i problemit

Një qytet paraqitet si graf me peshë: **nyjet** janë kryqëzimet, **lidhjet** janë rrugët, ndërsa pesha e secilës lidhje është **koha e udhëtimit** (vonesa). Projekti gjen rrugën më të shpejtë mes dy kryqëzimeve me algoritmet **Dijkstra** dhe **A\***, dhe e rillogarit rrugën kur ndryshojnë kushtet e trafikut (ngjeshje, bllokime), duke ndryshuar dinamikisht peshat e lidhjeve.

### Kërkesat e detyrës dhe ku plotësohen

| Kërkesa | Ku plotësohet |
|---|---|
| Implementimi i Dijkstra dhe A* | Part 1 (Checkpoint 4–5) dhe Part 2 (Checkpoint 6–7) |
| Trafik dinamik përmes ndryshimit të peshave | Part 1 (Checkpoint 7), Part 2 (Checkpoint 10–12) |
| Dijkstra për rastin statik, A* për rastin dinamik me heuristikë të rregulluar sipas trafikut | `plan_route` (Part 2, Checkpoint 16) |
| Input: grid, rrugë, kongjestion | grid sintetik dhe rrjeti real nga OpenStreetMap, me ngjeshje dhe bllokime |
| Output: rruga më e shpejtë dhe koha e vlerësuar | `plan_route` jep rrugën, kilometrat, minutat, nyjet e zgjeruara dhe verifikimin e optimalitetit |

## 2. Struktura e projektit

### Part 1: rrjeti sintetik 30×30
- 900 kryqëzime, rrugë me pesha të rastësishme 1–9 (seed fiks për riprodhueshmëri).
- Dijkstra me radhë përparësie (`heapq`).
- A* me heuristikën Manhattan × peshë minimale (e lejueshme).
- Trafiku simulohet duke shumëzuar peshat e dy rreshtave qendrorë me një faktor (×5).
- Krahasim i kostos, nyjeve të zgjeruara dhe kohës së ekzekutimit (mediana e disa ekzekutimeve).

**Vërejtje:** Në këtë rrjet A* zgjeron të gjitha 900 nyjet, njësoj si Dijkstra. Destinacioni është në këndin e kundërt dhe heuristika Manhattan është shumë e dobët kur peshat shkojnë 1–9. Kostoja mbetet optimale, por avantazhi i heuristikës nuk shihet. Kjo e motivon Part 2.

### Part 2: rrjeti real Prishtinë–Pejë (OpenStreetMap)
- Rrjeti shkarkohet me **OSMnx** nga **Overpass API** në 4 pjesë, me disa servera si rezervë. Pastaj ruhet si `prishtine_peje.graphml` dhe herën tjetër ngarkohet pa internet.
- Grafi ka **1136 nyje** dhe **1932 lidhje**, i orientuar (rrugët me një kahje respektohen).
- **Pesha = koha e udhëtimit në sekonda** = gjatësia / shpejtësia. Shpejtësia vjen nga etiketa `maxspeed` e OSM, ose nga shpejtësi tipike sipas llojit të rrugës kur mungon.
- Tre algoritme: **Dijkstra**, **A\* me vijë të drejtë** (Haversine / shpejtësia maksimale) dhe **A\* me ALT**.
- Rezultati verifikohet me implementimin e pavarur të `networkx`.

## 3. Heuristika ALT (A*, Landmarks, Triangle inequality)

Heuristika me vijë të drejtë është e lejueshme por e dobët, sepse shumica e rrugëve nuk vozitet me shpejtësinë maksimale. ALT zgjedh 8 pika referuese (landmarks) të shpërndara në rrjet dhe llogarit një herë kohët më të shkurtra nga dhe drejt secilës. Nga pabarazia e trekëndëshit merret një kufi i poshtëm shumë më i ngushtë:

`h(n) = max( d(L→qëllimi) − d(L→n), d(n→L) − d(qëllimi→L) )` mbi të gjitha landmarks L, dhe krahas tij vija e drejtë.

- **E lejueshme dhe konsistente:** maksimumi i kufijve të poshtëm është përsëri kufi i poshtëm. Projekti e verifikon empirikisht për çdo nyje (0 shkelje).
- **Sa e ngushtë:** raporti mesatar h / kostoja reale është 0.463 për vijën e drejtë dhe 0.972 për ALT.
- **Vlen me trafik dinamik:** kur trafiku vetëm rrit kostot ose heq rrugë, kufijtë e poshtëm mbeten të vlefshëm, prandaj tabelat ALT nuk rillogariten pas çdo ngjarjeje. Faktori bazë i trafikut (≥ 1) e shkallëzon edhe heuristikën.

## 4. Trafiku dinamik

Të gjitha ndryshimet bëhen mbi peshat e lidhjeve:

- **Faktori bazë sipas orës** (p.sh. ora 17 → ×1.35), që aplikohet në të gjithë rrjetin.
- **Ngjeshje:** koha e udhëtimit shumëzohet me një faktor (p.sh. ×4 ose ×5) për lidhjet brenda një rrezeje (3 km) rreth një pike.
- **Bllokim:** hiqen lidhjet rreth një pike (300 m), për shembull në mesin e rrugës bazë.
- **Timeline me ngjarje** (Checkpoint 12): trafik bazë, ngjeshje, aksident, bllokim i dytë, pastrim i aksidentit. Pas çdo ngjarjeje A* + ALT e rillogarit rrugën.

### Funksioni `plan_route`
- `mode="static"`: Dijkstra mbi rrjetin normal.
- `mode="dynamic"`: A* + ALT mbi grafin me trafik aktual. Për skenar me ngjeshje ose aksident, parametri `graph` duhet të jetë grafi i përditësuar (p.sh. pas `apply_block` ose `apply_congestion`); pa të, përdoret vetëm trafiku bazë.
- Kthen rrugën, km, minutat, nyjet e zgjeruara, kohën e llogaritjes dhe një flamur që konfirmon se kostoja përputhet me Dijkstra mbi të njëjtin graf.

## 5. Rezultatet kryesore (Prishtinë → Pejë)

| Madhësia | Vlera |
|---|---|
| Rruga bazë | 84.0 km, 68.8 min |
| Me trafik bazë (ora 17, ×1.35) | 92.9 min |
| Pas bllokimit në 50% të rrugës | 81.6 min (+12.8 min) pa trafik bazë, 110.2 min me trafik bazë |
| Nyje të zgjeruara (rruga bazë) | Dijkstra 1035 · A\* vijë e drejtë 1007 · **A\* ALT 326** |
| 30 çifte të rastësishme, me bllokim | A* ALT zgjeron në medianë **66.0% më pak nyje** se Dijkstra (25.8%–87.1%) |
| Kostoja optimale | e njëjtë për të tre algoritmet në të gjitha rastet; përputhet me `networkx` |

Pas ekzekutimit të ri në Kaggle, numrat e rrugës dhe të skenarëve finalë mund të dalin pak ndryshe sepse OpenStreetMap përditësohet. Numrat në notebook janë ata të ekzekutimit të fundit.

**Koha e ekzekutimit:** ALT zvogëlon ndjeshëm nyjet e zgjeruara, por në Python llogaritja e heuristikës kushton kohë për çdo nyje, prandaj nyjet e zgjeruara dhe koha në milisekonda janë dy kritere të ndryshme. Në ekzekutimin e fundit në Kaggle, në eksperimentin me 30 çifte A* me ALT ishte rreth 1.7 ms kundrejt 1.3 ms për Dijkstra, ndërsa në rrugën Prishtinë–Pejë rreth 3.7 ms kundrejt 1.3 ms. Heuristika e vijës së drejtë, vlerat e ruajtura të ALT dhe ndërtimi i grafit live pa `deepcopy` e ulën kohën e A* (p.sh. A* me vijë të drejtë nga rreth 3.9 në 2.1 ms), por ALT mbetet më i ngadalshëm se Dijkstra në ms; përfitimi i tij është numri i nyjeve të zgjeruara.

## 6. Kompleksiteti

- **Dijkstra** me binary heap: `O((V + E) log V)`.
- **A\*:** rasti më i keq i njëjtë, por një heuristikë e mirë zvogëlon numrin e nyjeve të zgjeruara.
- **ALT:** paraprocesimi `O(k (V + E) log V)` për k landmarks, hapësira `O(kV)`, vlerësimi i heuristikës `O(k)` për nyje.
- Hapësira e grafit dhe e strukturave ndihmëse: `O(V + E)`.

## 7. Si ekzekutohet

1. Instalo varësitë: `pip install -r requirements.txt` (në Kaggle instalohet automatikisht me `%pip install osmnx`).
2. Në Kaggle ndize **Internet** te Settings (nevojitet për OpenStreetMap).
3. Bëj **Restart & Run All**. Ekzekutimi duhet të jetë nga lart poshtë, sepse Part 2 i ridefinon disa funksione të Part 1 (`dijkstra`, `a_star`, `START`, `GOAL`).
4. Skedari `prishtine_peje.graphml` është në këtë repo. Që notebook-u ta gjejë, vendose në të njëjtin dosje me notebook-un (ose në Kaggle shtoje si Dataset me **Add Input**). Nëse skedari nuk gjendet, rrjeti shkarkohet nga Overpass dhe ruhet si `prishtine_peje.graphml`; nëse serveri jep gabim 502, prit 10–15 minuta dhe provo përsëri, pjesët e shkarkuara ruhen.

### Qytet tjetër
Në Part 2, Checkpoint 2 ndrysho `CITY_KEY`. Opsionet e gatshme janë `prishtine_peje`, `beograd` dhe `sarajeve`. Për qytet të ri shto një hyrje në fjalorin `CITIES` me qendër, rreze dhe pikat e nisjes e të destinacionit. Beograd dhe Sarajevë janë konfiguruar, por nuk janë testuar në këtë notebook.

## 8. Të dhënat e trafikut dhe kufizimet

- **Trafiku është i simuluar, jo live.** OpenStreetMap jep rrjetin rrugor, jo trafikun në kohë reale. Faktorët sipas orës, ngjeshjet dhe aksidentet janë të simuluara; "kohë reale" këtu do të thotë që rruga rillogaritet menjëherë pas çdo ndryshimi të peshave. Për pikat e provuara në Kosovë nuk gjetëm API falas me të dhëna live për trafik.
- Integrimi me **TomTom Routing API** është opsional dhe në ekzekutimin e paraqitur është i çaktivizuar (`USE_TOMTOM = False`). Për ta përdorur vendos `USE_TOMTOM = True` dhe çelësin në Kaggle Secrets si `TOMTOM_API_KEY`; mund të përdoret vetëm në zonat ku API jep rezultate të vlefshme, p.sh. Beograd ose Sarajevë.
- Shpejtësitë bazohen në `maxspeed` ose në vlera tipike sipas kategorisë së rrugës.
- Nuk modelohen semaforët, vonesat në kryqëzime dhe pritjet gjatë kthesave.
- Bllokimet modelohen duke hequr lidhjet pranë zonës; faktori bazë i trafikut aplikohet njëtrajtësisht në të gjithë rrjetin.
- Nëse ka disa lidhje paralele mes dy nyjeve, mbahet ajo me kohën më të vogël.

**Harta interaktive:** GitHub nuk e shfaq hartën `folium` brenda notebook-ut. Ajo shihet në Kaggle, ose duke e shkarkuar skedarin `harta_prishtine_peje.html` dhe duke e hapur në shfletues. Në notebook ka edhe një hartë statike (imazh) që shfaqet edhe në GitHub.

## 9. Skedarët në repo

| Skedari | Përshkrimi |
|---|---|
| `traffic-optimization-dijkstra-astar.ipynb` | notebook-u i plotë (Part 1 dhe Part 2) |
| `prishtine_peje.graphml` | rrjeti i shkarkuar nga OSM (që të punojë pa shkarkim) |
| `harta_prishtine_peje.html` | harta interaktive (folium); GitHub nuk e shfaq, ndaj shkarkoje dhe hape në shfletues |
| `requirements.txt` | varësitë |
| `README.md` | ky dokument |
