# esphome-kospel

🇬🇧 [English version](README.md)

**Pełna lokalna kontrola kotła elektrycznego Kospel EKCO.MN3 (+ moduł mieszający C.MG3) po RS485 —
z opcjonalnym „AI-opiekunem" na lokalnym LLM, który steruje ogrzewaniem według dynamicznych cen prądu.**

Projekt powstał, gdy oryginalny moduł internetowy Kospel **C.MI** zaczął umierać. Zamiast go
wymieniać, na szynę RS485 trafił ESP32 (Kincony **KC868-A6**) jako Modbus master, a cała
funkcjonalność C.MI została odtworzona w [ESPHome](https://esphome.io) — i rozszerzona:
harmonogramy sterowane cenami energii, failsafe otwartych okien per pokój, rozliczanie kosztów
z dokładnością wystarczającą do rozliczeń z lokatorami oraz nadzorowany tryb autonomiczny
z twardymi guardrailami.

> ⚠️ **Zastrzeżenie**: ten projekt steruje prawdziwym urządzeniem grzewczym po nieudokumentowanym
> (zreverse-engineerowanym) protokole. Mapa rejestrów pochodzi z lokalnej aplikacji webowej C.MI
> i podsłuchu szyny na EKCO.MN3 + C.MG3. Używasz na własną odpowiedzialność. Nigdy nie uruchamiaj
> jednocześnie ESP-mastera i C.MI na tej samej szynie (firmware ma przekazywanie szyny przez
> przekaźniki, jeśli podłączysz C.MI przez przekaźniki 5/6).

## Co dostajesz

- **Port funkcji C.MI 1:1** — temperatury, moc, ciśnienie/przepływ, tryby pracy, programy
  tygodniowe + edytor programów dziennych (wszystkie 4 harmonogramy: CO / CWU / cyrkulacja /
  C.MG3), krzywe grzewcze, dezynfekcja (anty-legionella), konfiguracja pompy, tryby specjalne
  (party/urlop/turbo), synchronizacja RTC z NTP, dekodowanie błędów — ~150 encji w Home Assistant.
- **Framework pending/confirm dla zapisów** — zmienione ustawienie *trzyma się* w UI, aż kocioł
  je potwierdzi (koniec z odskakiwaniem); nieudane zapisy pokazują się jako czerwony banner
  + powiadomienie.
- **AI-opiekun (opcjonalny)** — aplikacja AppDaemon napędzana lokalnym LLM (Ollama): analizuje
  stan, prognozę pogody, trendy z 6 h i godzinowe ceny ([pstryk.pl](https://pstryk.pl)); zapisuje
  proponowane programy dzienne do nieużywanego **programu 8** kotła (tryb shadow) albo aktywnie
  przełącza na nie tydzień (**Autonomiczny**) z watchdogiem i automatycznym rollbackiem. Uczy się
  rytmu poboru ciepłej wody z detekcji spadków temperatury zasobnika — bez wodomierza.
- **Dwa planery do wyboru (v2)** — `input_select.kospel_planer`: **LLM** (model językowy projektuje
  programy), **Silnik** (silnik deterministyczny: dopasowany model termiczny domu + model zasobnika +
  klastry poboru ciepłej wody + ceny, bez GPU) albo **Hybryda** (silnik planuje, LLM audytuje i może
  poprawić). Plan silnika jest zawsze publikowany do porównania. Suwak preferencji (Oszczędność /
  Balans / Komfort), tryb eco wg obecności, przyciski „za zimno / za ciepło", dzienne oszczędności vs
  taryfa płaska, podsumowanie tygodnia, diagnostyka ciśnienia i degradacji zasobnika oraz backtest
  jednym kliknięciem — patrz [docs/ENGINE.pl.md](docs/ENGINE.pl.md). Na kotle autora działa w trybie
  **Hybryda** od 2026-09-04.
- **Twarde reguły + samonaprawczy strażnik (v2.1)** — cokolwiek wyprodukuje planer (LLM, silnik,
  poprawka hybrydowa), przechodzi przez `enforce_rules()`, zanim trafi do kotła: normalizacja
  poziomów CWU (harmonogram CWU zna tylko *brak grzania* i *komfort*), brak grzania wyłącznie
  w adaptacyjnym oknie nocnym (2 h po ostatnim wieczornym poborze → 05:00), godzinne ładowania
  w dziennym budżecie (3/4/6 h wg preferencji), ładowanie w ostatniej tańszej godzinie przed
  prawdziwym szczytem cen (blok ≤5 h wokół maksimum, a nie flaga `is_expensive` Pstryk), cyrkulacja
  ograniczona na klaster / w szczycie / na dobę oraz **próg zasobnika** (<35 °C przy spodziewanym
  poborze → podtrzymanie ekonomiczne, <30 °C → grzej teraz niezależnie od ceny). Monitor co 20 s
  nakłada reguły na program faktycznie zapisany w kotle i w razie potrzeby przepisuje tylko CWU —
  niezależnie od tego, czy flaga autonomii przeżyła restart HA. Korekty widać w sensorach
  harmonogramów (`zrodlo`, `korekty_regul`).
- **Plan mocy wg cen (opt-in)** — kocioł nie ma natywnego harmonogramu mocy, więc AI wypycha
  kroczący plan 24 h do ESP (drogie godziny 12 kW, typowe 20, tanie 24), a ESP wykonuje go
  z lokalnymi guardami nawet przy leżącym HA: próg komfortu, zasobnik poniżej 35 °C (intensywny
  pobór ciepłej wody w szczycie → pełna moc na odbudowę, potem znów limit) i dezynfekcja zawsze
  wygrywają; przeterminowany plan (>26 h) bezpiecznie wraca do pełnej mocy; Twoje własne
  ustawienie wraca przy wyjściu z autonomii.
- **Stos energetyczno-kosztowy klasy rozliczeniowej** — rozdział mocy CO/CWU → liczniki kWh →
  sumy PLN po dokładnych cenach godzinowych (gotowe pod Energy Dashboard, statystyki trzymane
  bezterminowo).
- **Dashboard na panel ścienny** (tablet 1080p landscape) + karta z poradą o AGD
  („Prąd drogi — nastaw zmywarkę na 13:00, o 60% taniej").
- **Opcjonalnie: integracja TRV Fibaro** — temperatury per pokój i detekcja otwartych okien przez
  Pi z Z-Wave JS; ESP dostaje dane bezpośrednio z Pi po UDP, więc failsafe
  *otwarte okna → wstrzymaj grzanie* działa nawet przy wyłączonym Home Assistant.

## Zrzuty ekranu

Analiza i sterowanie AI-opiekuna na głównym dashboardzie:

![Główny dashboard — analiza AI](docs/img/piec.png)

Widok panelu ściennego (tablet 1080p landscape, bez scrollowania) z doradcą cenowym AGD:

![Panel ścienny](docs/img/panel.png)

Widok ustawień — silnik Ollama, klucz API Pstryk, guardraile autonomii, zdrowie kontrolerów Z-Wave:

![Ustawienia](docs/img/settings.png)

## Sprzęt

| Element | Uwagi |
|---|---|
| Kospel EKCO.MN3 | slave `0x65`; moduł mieszający C.MG3 slave `0x69` |
| Kincony KC868-A6 (ESP32) | wbudowany RS485; 9600 8N1, Modbus RTU, func 0x03/0x10, little-endian na drucie |
| RS485 A/B | do złącza C.MI w kotle; opcjonalnie C.MI przez przekaźniki 5/6 (przekazywanie szyny) |
| *(opcjonalnie)* Raspberry Pi + Z-Wave stick | zwavejs2mqtt/Z-Wave JS UI dla głowic Fibaro FGT-001 |
| *(opcjonalnie)* dowolna maszyna z GPU | Ollama dla AI-opiekuna (model klasy ~30B działa dobrze) |

## Instalacja

**→ Nowy w projekcie? Szczegółowy przewodnik krok po kroku: [docs/INSTALL.pl.md](docs/INSTALL.pl.md)**
(okablowanie, pierwszy flash po USB, pakiety HA, import dashboardów, konfiguracja Ollama +
AppDaemon, opcjonalny Z-Wave, checklist weryfikacyjna, troubleshooting).

W skrócie:

### 1. Firmware (wymagane)

```bash
cd esphome
cp secrets.yaml.example secrets.yaml     # uzupełnij; nigdy nie commituj
# Przejrzyj znaczniki EDIT ME w gen_master.py (statyczne IP, adres feeda UDP)
python3 gen_master.py                    # generuje kc868-a6-heater-master.yaml
esphome run kc868-a6-heater-master.yaml
```

Dodaj urządzenie w Home Assistant (integracja ESPHome, zaszyfrowane API). **Fizycznie odłącz
C.MI** (albo podłącz go przez przekaźniki 5/6 i używaj przełącznika „Bus owner").

### 2. Pakiety Home Assistant (wymagane dla kosztów/AI)

Włącz packages w `configuration.yaml`, potem skopiuj z `homeassistant/packages/`:

- `kospel_helpers.yaml` — input helpery, których oczekuje AI (tryby, progi, adres Ollama)
- `kospel_energia.yaml` — rozdział mocy CO/CWU, liczniki kWh, całki kosztów PLN + liczniki
  dzienne/miesięczne. W Energy Dashboard wskaż `sensor.kospel_energia_co/cwu` ze swoją encją
  ceny godzinowej. Sumy żyją w statystykach długoterminowych → rozliczenie sezonu = koniec
  minus początek.

`homeassistant/automations/` (każdy plik wklej jako nową automatyzację w trybie YAML) — powiadomienia
o mocy/cenie i awariach (oraz ich kontrola po starcie HA), ochrona przeciwmrozowa, synchronizacja krzywej kocioł ↔ C.MG3, wznowienie CO po
wietrzeniu, TRV: baterie / zawieszone alarmy / harmonogram nastaw. `homeassistant/scripts/` to przyciski
krzywej *za zimno / za ciepło / reset*, których używają dashboardy. Zamień
`notify.mobile_app_luke_iphone` na swój telefon.

`homeassistant/dashboards/wall_panel.json` to gotowy widok panelu ściennego (wklej do dashboardu
przez raw editor; mieści się na tablecie 1080p landscape bez scrollowania). Odwołuje się do dwóch
zagregowanych sensorów z opcjonalnego setupu TRV (`sensor.dom_otwarte_okna`,
`sensor.dom_temperatura_min`) — usuń te dwa kafelki albo podepnij własne sensory, jeśli pomijasz
Z-Wave.

### 3. Włączenie AI-opiekuna (opcjonalne)

1. Uruchom [Ollama](https://ollama.com) gdzieś w LAN (load balancer przed kilkoma maszynami Ollama, np. HAProxy
   routujący po nazwie modelu, działa przezroczyście — aplikacja potrzebuje tylko bazowego URL; wysyła
   `think: false` i nigdy nie nadpisuje `num_ctx`) i pobierz model
   (np. `ollama pull gemma4:26b-a4b-it-qat`).
2. Zainstaluj add-on **AppDaemon**. Skopiuj `appdaemon/kospel_llm.py` i `apps.yaml.example`
   (jako `apps.yaml`) do folderu `apps/` add-onu AppDaemon (`/addon_configs/a0d7b954_appdaemon/apps/`,
   albo `/app_configs/...` widziane z add-onu Terminal & SSH 10.5.0+).
3. Skonfiguruj aplikację kanonicznie po AppDaemonowemu — argumenty w `apps.yaml` z `!secret`
   (patrz `apps.yaml.example` + `secrets.yaml.example`): `ollama_host` i `pstryk_api_key`.
   Widok **Ustawienia** na dashboardzie daje nadpisania działające od ręki (pole typu password
   `input_text.kospel_pstryk_api_key` i pole hosta Ollama) — wygodne, ale pamiętaj, że stan
   input_text może odczytać każdy zalogowany użytkownik HA; secrets.yaml to bardziej prywatne
   miejsce na klucz. Kolejność rozstrzygania: pole UI > apps.yaml > stary plik `.pstryk-key`.
4. Ustaw `input_text.kospel_llm_host` na URL Ollamy, wybierz model i przechodź
   `input_select.kospel_llm_tryb` po drabince dojrzałości:
   - **Doradca** — tylko tekst analizy, nic nie zapisuje;
   - **Propozycje (shadow)** — dodatkowo zapisuje proponowane programy dzienne do **programu 8**
     (nieaktywnego, dopóki nie wskaże go któryś dzień tygodnia) — pojeźdź tak kilka dni
     i czytaj jego plany;
   - **Autonomiczny** — robi backup przypisań tygodniowych, wskazuje CO/CWU/cyrkulację na
     program 8 i na bieżąco go odświeża. Wyjście z trybu (lub zadziałanie watchdoga) przywraca
     backup automatycznie.

   Guardraile w trybie autonomicznym: alarm kotła (z debounce), minimalna temperatura pokojowa
   (`input_number.kospel_ai_min_pokoj`), okres karencji przy niedostępnym ESP, dzienny budżet
   zapisów — a AI może się wyłącznie *zdegradować*; nigdy samo nie włącza autonomii.

### 4. TRV Fibaro przez Z-Wave (opcjonalne)

Pomiń spokojnie, jeśli nie masz głowic Z-Wave — wszystko powyżej działa bez tego.

1. Na Pi z Z-Wave JS: zainstaluj `zwave-agent/zwave_agent.py` (patrz
   `zwave-agent.service.example`; przeedytuj mapę `TRV` node-id→pokój).
   Agent serwuje `/trv.json` + `/health`, samo-naprawia kontener zwave-js
   (restart/rollback-safe update) i **pushuje** `{okna, min_temp}` do ESP po UDP co 30 s —
   celowo push-po-UDP: HTTP-pull z ESP udowodnił, że zrywa jego połączenie API z HA
   (patrz Lekcje).
2. Skopiuj `homeassistant/packages/kospel_zwave.yaml` (przeedytuj IP Pi) — sensory zdrowia +
   REST commands restart/update; opcjonalnie uruchom `zwave-agent/selfheal_automations.py`,
   który tworzy automatyzacje down→restart / stale→update / cotygodniowy update.

## Mapa Modbus (najważniejsze)

Wszystkie wartości little-endian **na drucie** (byte-swap względem konwencji Modbus). Slave'y:
kocioł `0x65`, C.MG3 `0x69` (odrzuca szerokie scalone odczyty — używaj komend
pojedynczo-rejestrowych).
Odczyty używają typów ESPHome z zamianą bajtów (2026.8+): `S_WORD_S` dla wartości ze znakiem
(temperatury, przesunięcia krzywej) i `U_WORD_S` dla słów stanu i liczników. Zwykły `S_WORD` wziąłby
znak z niewłaściwego bajtu. Zapisy składają słowo z zamienionymi bajtami w generatorze.
Kocioł przyjmuje szerokie odczyty, więc generator czyta go w 5 blokach (`0x0AF7…0x0AF8`,
`0x0B32…0x0B8D`, `0x0C94…0x0C9A`, `0x0D16…0x0D1C`, `0x0D98…0x0D9E`). Każdy element kotła po
pierwszym w bloku ma `reuse_previous_range: true`, więc ESPHome czyta nieużywane rejestry w lukach
i je pomija.

| Obszar | Rejestry |
|---|---|
| Temperatury (CO zasilanie/powrót, CWU, pokój, zewnętrzna…) | okolice `0x0B3B…0x0B50` |
| Słowa statusu / trybu / błędów | `0x0B51`, `0x0B55` (bit3 = Lato, bit5 = Zima), `0x0B52` |
| Nastawy (CWU eko/komfort, pokój, CO max/ręczne, krzywe) | `0x0B62…0x0B8D` |
| Programy dzienne (5 przedziałów × start/stop/poziom) | baza CO `0x0C1C`, CWU `0x0C9E`, cyrkulacja `0x0D20`, C.MG3 `0x0B90`; program *N* = baza + 15·(N−1) |
| Przypisania tygodniowe (pn..nd) | CO `0x0C94-0x0C9A`, CWU `0x0D16-0x0D1C`, cyrk. `0x0D98-0x0D9E`, C.MG3 `0x0C08-0x0C0E` |
| Zegar | **broadcast**, adres `0x00`, funkcja `0x01`, co 60 s: `00 01 08 RR MM DD DT gg mm ss 00` + CRC (RR = rok−2000, DT 0 = poniedziałek). Ustawia zegar kotła i C.MG3. Odczyt: `0x0AF6…0x0AFC` (s, min, godz., dz. tyg., dzień, miesiąc, rok). **Bezpośredni zapis do `0x0AF6` kocioł odrzuca wyjątkiem 2** — C.MI nigdy tego nie robi |
| Przekaźnik żądania ciepła | zapis 2 słów do `0x0BAE` co ~10 s: spoczynek `[0, 1]`; C.MG3 chce ciepła `[T×10, 3]`, T = nastawa modułu + 5 K |
| Stan kotła → C.MG3 | **broadcast**, adres `0x00`, funkcja `0x02`, 18 słów co ~10 s — jedyne źródło, z którego moduł zna temperaturę pokojową/zewnętrzną, poziomy pokojowe i tryb kotła |
| Restart | kocioł: zapis 1 do `0x0B53` (MSK restartuje się i nigdy nie odpowiada, więc wysyłaj raz, bez ponowień); C.MG3: zapis 1 do `0x0C12` |
| Identyfikacja | funkcja `0x11` (Report Slave ID): kocioł odpowiada `13 FF 00 01 32 01 14 01` → `01 32` = MSK 1.50, `01 14` = PW 1.20 (stąd C.MI pokazuje wersje programu) |

Część rejestrów konfiguracyjnych zatrzaskuje się tylko, gdy słowo konfiguracyjne
(`0x0B55`/`0x0B54`) zostanie ponownie zapisane w tej samej serii — generator obsługuje te
„gated" zapisy.

Oba broadcasty to obowiązek mastera magistrali (C.MI je wysyła, więc ESP też musi). Hub modbus
w ESPHome odmawia ramek na adres 0, więc firmware zapisuje je wprost do UART-a (z CRC) w wolnej
przerwie między odpytaniami, a `turnaround_time` huba jest skrócony do 50 ms.
Testowane na MSK 1.50 / PW 1.20, 9600 8N1.

## Flagi konfiguracyjne i sezon

Sezon i flagi włączające podsystemy siedzą w jednym słowie (`0x0B55`). Jest nieoczywista
zasada kolejności (włącz zasobnik CWU *przed* wyborem trybu Lato) oraz bezpieczna procedura
odzysku — patrz **[docs/CONFIG-FLAGS.md](docs/CONFIG-FLAGS.md)**.

## Lekcje (te drogie)

- **C.MI nigdy nie zapisuje rejestru zegara kotła — rozgłasza czas.** Pierwsze wydanie zapisywało blok
  RTC `0x0AF6` co godzinę; kocioł odrzuca to wyjątkiem 2, a zegar tylko wyglądał dobrze, bo własny zegar
  kotła był już poprawny. Zanim zaufasz mapie rejestrów, posłuchaj oryginalnego mastera dłużej: co 10 s rozgłasza też stan
  kotła do C.MG3 i przekazuje żądanie ciepła modułu — te obowiązki przejmujesz, zastępując go.
- **Hub modbus w ESPHome nie wyśle broadcastu** („a broadcast (address 0) is never answered"), a domyślny
  `turnaround_time` 600 ms trzymał go zajętym ~85 % czasu. Ramki broadcast zapisuj do UART-a sam, gdy
  `tx_blocked()` jest false, i skróć turnaround do 50 ms.
- **Cykliczne odpytywanie `http_request` w ESPHome potrafi resetować połączenie API.**
  Okresowe 0,5-sekundowe „unavailable" w HA kwantowały się *dokładnie* do okresu odpytywania
  (dowód: zmiana interwału na pierwsze 127 s). Fix: odwrócenie na UDP push. Widzisz kropkowane
  wykresy? Najpierw podejrzewaj każdą cykliczną aktywność sieciową we własnym firmware.
- `post_connect_roaming` i `power_save_mode: light` (default ESP32) powodują zrywki przy słabym
  RSSI u urządzeń stacjonarnych — wyłącz oba.
- API ESPHome przyjmuje **5 równoczesnych połączeń** — wiszące sesje `esphome logs` potrafią
  zagłodzić samego Home Assistanta.
- Sensor alarmu kotła liczony z jeszcze-nieodczytanego rejestru przez chwilę po każdym reboocie
  zwraca śmieci — zabezpiecz NaN i debounce'uj watchdogi, które na nim działają.
- **Sezon wymaga wcześniej włączonego zasobnika CWU** — zapis lata przy wyłączonym zasobniku po cichu
  się cofa (patrz docs/CONFIG-FLAGS.md). Słowo `0x0B55` należy do kotła: najpierw warunki, potem sezon.
- **W harmonogramie CWU poziom 1 znaczy „w ogóle nie grzej zasobnika"**, a nie temperaturę ochronną.
  Reguła wstawiająca poziom 1 w każdą godzinę oznaczoną przez Pstryk jako droga (tego dnia 13 godzin)
  wystudziła zasobnik do 20 °C w czasie wieczornych poborów. Nigdy nie opieraj zachowania na
  względnej fladze dostawcy — sam wylicz prawdziwy szczyt cen i zawsze trzymaj próg temperatury
  zasobnika.
- **Podtrzymanie ekonomiczne przez całą noc to impuls 20 kW co ~4 h; 2-godzinny przedział Komfort
  dodaje kolejny.** Zasobnik ładuje się w ~10 minut, więc przedziały Komfort trwają godzinę, a noc
  jest oknem bez grzania. Ale okno musi być adaptacyjne: sztywny start 22:00 trafił na kąpiel o 22:15
  i zostawił wodę 24 °C na 2,5 godziny.
- **Helper Home Assistant utworzony z wartością `initial:` wraca do niej przy każdym restarcie.** Tak był
  utworzony nasz select trybu AI, więc każdy restart HA po cichu przestawiał go z Autonomiczny na shadow,
  a aplikacja posłusznie wyłączała autonomię „na życzenie użytkownika" i „przywracała" kopię, która sama
  była samymi ósemkami. Nie ustawiaj `initial` na helperze trzymającym stan, na którym Ci zależy, i zachowuj
  kopię sprzed AI, gdy mapy już wskazują program AI.
- **Pilnuj tego, co kocioł faktycznie wykonuje, a nie własnych flag.** Awaria sieci (aktualizacja
  firmware routera) zgasiła flagę autonomii, choć mapy tygodnia dalej wskazywały program AI; strażnik
  oparty na fladze stał bezczynnie. Oparty na mapach tygodnia — działa.
- **Sprawdź, które urządzenie naprawdę wykonuje harmonogram.** Przy kotle ustawionym jako źródło ciepła obieg
  grzewczy wykonywał własne programy C.MG3, więc przez tygodnie plan CO od AI niczego nie zmieniał. A C.MG3 po
  cichu ignoruje harmonogram zapisany jednym blokiem 15 rejestrów, bez błędu, przyjmując te same dane rejestr po
  rejestrze. Zanim zaufasz zapisowi, odczytaj go z urządzenia.
- **Dziel energię po fladze, której można ufać.** Licznik CO liczył moc tylko przy włączonej fladze
  zapotrzebowania CO kotła, ale przy zewnętrznym regulatorze pokojowym albo sterowniku obiegu C.MG3 ta flaga
  nigdy się nie włącza, więc energia ogrzewania wynosiła zero. Flaga zapotrzebowania CWU jest wiarygodna, więc
  CO to teraz wszystko, co kocioł spala poza ładowaniem zasobnika, a każda kWh trafia do dokładnie jednego koszyka.
- **Po utracie łączności zawieszaj, nie wyłączaj.** Gdy ESP był offline, watchdog wyłączał autonomię i próbował
  przywrócić programy tygodniowe tym samym łączem, które nie działało, więc przywrócenie przepadało, a kocioł
  dalej wykonywał program AI przy wyłączonej autonomii. Awaria łącza teraz zawiesza i wznawia sterowanie, a
  przywrócenie zlecone w trakcie awarii czeka na powrót ESP.
- **Audyt LLM to druga opinia, nie ostatnie słowo.** W trybie hybrydowym wskazał realne problemy, ale
  też sam sobie zaprzeczył („za dużo bloków Komfort", po czym dodał kolejny). Deterministyczne reguły
  są ostatnią bramką dla każdego autora.

## Historia zmian

**v2.6.3 (2026-12-26)**
- **Krytyczne alerty nie giną już przy restarcie HA.** Alarm, kod błędu, niskie ciśnienie, zimny zasobnik albo
  niedostępny ESP, które trwały już w chwili startu HA (lub przeładowania automatyzacji), nigdy nie uruchamiały
  `heater_critical_notify`. Nowa `heater_critical_recheck` sprawdza bieżące wartości po starcie HA, po
  przeładowaniu automatyzacji i co 15 minut, i zgłasza awarię, która się utrzymuje: każdy rodzaj najwyżej raz
  na 24 godziny (po restarcie: 6 godzin).
- **Inne alerty nie wyciszają już alertu o ciśnieniu.** Limit 6 godzin liczył się od ostatniego alertu dowolnego
  rodzaju; teraz liczy się od ostatniego alertu o ciśnieniu.
- **Energia i koszt CO liczone w całości.** `packages/kospel_energia.yaml` pomijał pierwsze 45 sekund każdego
  startu CO. Kocioł startuje około 100 razy na dobę, więc brakowało 10–13 % energii CO (zmierzone: 8–12 kWh
  dziennie), a koszt CO był zaniżony o tyle samo. CO + CWU daje teraz tyle, co cały kocioł. Dane historyczne się
  nie zmienią, więc od dnia aktualizacji zużycie będzie wyższe.
- **Nowy pomocnik:** obie automatyzacje alertów wymagają `input_text.kospel_alerty_pamiec` (w `packages/kospel_helpers.yaml`).
- **`kospel_antifreeze`:** warunek na bieżących wartościach dotyczy teraz tylko wyzwalaczy kontrolnych, więc próg
  zmieniony tylko w jednym miejscu nie zablokuje automatyzacji. Podziękowania dla EFRUvrVGE9 z forum.

**v2.6.2 (2026-12-20)**
- **Automatyzacja przeciwmrozowa sprawdza też po restarcie.** Wyzwalacz progowy działa tylko wtedy, gdy
  wartość przekracza próg. Jeśli już była poniżej (na zewnątrz < 2 °C, w pokoju < 7 °C albo zasilanie
  CO < 6 °C) w chwili startu HA, przeładowania lub edycji automatyzacji, nic się nie działo, dopóki
  wartość nie wzrosła i znów nie spadła. `kospel_antifreeze` uruchamia się teraz także po starcie HA, po
  przeładowaniu automatyzacji i co 15 minut, a warunek na bieżących wartościach pilnuje każdej ścieżki.
  Na tych ścieżkach wystarczy jeden odczyt poniżej 2 °C na zewnątrz (bez 15-minutowego opóźnienia);
  akcje zmieniają coś tylko wtedy, gdy trzeba, więc ich powtarzanie niczego nie psuje. Dzięki za
  zgłoszenie na forum.
- **Bez `command_throttle`.** Od ESPHome 2026.8 ta opcja modbus_controller jest ignorowana (z
  ostrzeżeniem), a od 2027.2 kompilacja się na niej zatrzyma. Odstępy między komendami ustawia
  `turnaround_time` w hubie, które ta konfiguracja już ma (50 ms), więc firmware działa tak samo.

**v2.6.1 (2026-12-13)**
- **Wysokość podnoszenia pompy jest w metrach.** Instrukcja serwisowa podaje ją w metrach słupa wody
  („h – wysokość podnoszenia [m]”); firmware podpisywał ją jako kPa, więc „7.5 kPa” oznaczało
  naprawdę 7,5 m (73,5 kPa). Tekst „Heater pump lift” pokazuje teraz obie jednostki, np.
  `7.5 m (73.5 kPa)`. Nowy czujnik „Heater pump head” podaje tę samą wartość jako ciśnienie w kPa,
  więc w ustawieniach encji w HA można wybrać jednostkę wyświetlania (bar, mbar, psi…). Select
  zachowuje swoje opcje (3.0 … 7.5), więc istniejące automatyzacje działają dalej. Dzięki dla forum
  za wskazanie instrukcji (to instrukcja Viessmann Vitotron 100 VMN3, czyli ten sam kocioł).

**v2.6 (2026-12-12)**
- **Słowa są czytane jako `S_WORD_S` / `U_WORD_S`.** ESPHome 2026.8 dodał typy, które zamieniają
  dwa bajty rejestru, czyli dokładnie tak, jak Kospel wysyła swoje słowa. Używa ich teraz wszystkie
  86 odczytów, więc lambda zamieniająca bajty przy każdym czujniku zniknęła, a wygenerowany YAML
  jest krótszy o ok. 280 linii. Skalowanie to zwykły filtr `multiply`; sprawdzanie błędu czujników
  temperatury (surowa wartość -1000 lub mniejsza jest odrzucana) zostaje jako jednolinijkowa lambda.
  Zapisy nadal same składają słowo na drut. Propozycja z forum HA. Test na MSK 1.50 / PW 1.20:
  wszystkie 238 encji identyczne przed i po wgraniu (w tym temperatura zewnętrzna -0,2 °C), potem
  30 minut bez błędów.
- Nadal wymaga ESPHome 2026.9 lub nowszego.

**v2.5.3 (2026-12-12)**
- **Czytelniejsze opisy błędów w „Heater error”.** Bity 4, 8 i 9 słowa błędów `0x0B52` podają
  teraz przyczynę z instrukcji serwisowej Kospela: bit 4 „czujnik T na płycie MSK” (czujnik
  temperatury na płycie MSK, nie czujnik pokojowy), bit 8 „niskie ciśnienie (<0,6 bar)” (ciśnienie
  wody grzewczej poniżej 0,6 bar), bit 9 „pompa CO lub jej bezpiecznik” (pompa obiegowa albo jej
  bezpiecznik na płycie). Z forum HA.

**v2.5.2 (2026-12-08)**
- **Kocioł jest czytany w 5 zapytaniach zamiast 20.** Każdy element kotła w jednym z pięciu bloków
  rejestrów ma teraz `reuse_previous_range: true` (pierwszy element bloku ma `false`), więc ESPHome
  czyta przez luki w adresach, zamiast zaczynać nowe zapytanie przy każdej z nich. Zapytań do kotła
  na magistrali jest 30 na minutę zamiast 120. Flaga dołącza element tylko do zakresu tuż przed nim,
  więc musi być na każdym elemencie po luce. C.MG3 nadal dostaje jeden rejestr na zapytanie.
  Propozycja z forum HA; 30-minutowy test bez błędów (176 ze 176 odczytów 92 rejestrów udanych,
  ok. 0,44 s każdy).
- Wymaga ESPHome 2026.9 lub nowszego, tak jak już v2.5.1 (starsze wersje nie znają
  `reuse_previous_range`).

**v2.5.1 (2026-12-04)**
- **Przyciski restartu działają dokładnie raz.** MSK restartuje się zamiast odpowiedzieć na zapis
  restartu, więc `modbus_controller` ponawiał go do `max_cmd_retries` (4) razy, a każde ponowienie,
  które dotarło po restarcie, restartowało kocioł znowu (5 restartów przy starym domyślnym
  `send_wait_time` 250 ms w ESPHome). Teraz ponowienia są wyłączone dla tego jednego zapisu
  i przywracane po 5 s. Przycisk restartu C.MG3 dostał tę samą poprawkę. Zgłoszone
  i przeanalizowane na forum HA.
- Dokumentacja: jak dekodowane są wartości ze znakiem (zamiana bajtów, potem `int16_t`, nie
  `S_WORD`) oraz rejestry restartu.

**v2.5 (2026-11-18)**
- **Naprawiony zegar:** czas idzie tak jak z C.MI — broadcastem raz na minutę (funkcja `0x01`) — zamiast
  zapisu do `0x0AF6`, który MSK 1.50 / PW 1.20 odrzuca wyjątkiem 2.
- **ESP przejmuje pełną rolę C.MI na magistrali:** przekaźnik żądania ciepła C.MG3 (`0x0BAE`), broadcast
  stanu kotła (funkcja `0x02`) aktualizujący lustro kotła w module, transport broadcastów wprost przez
  UART, turnaround huba 50 ms (opóźnienie odczytu na żądanie ~26 s → <1 s).
- Odporny failsafe wietrzenia (trwała flaga; wyjście przy nieaktualnych danych TRV / zimnym pokoju / po
  2 h), histereza limitu mocy, świeży read-modify-write przy zmianie sezonu.
- **AI:** plan nigdy nie zależy od LLM; dom widziany przez TRV (deficyt względem nastaw, historia 24 h);
  nastawy pokojowe kotła podążają za TRV (Komfort+ = najwyższa nastawa TRV); straż zimnego pokoju
  (pokój TRV na/poniżej progu wymusza CO Komfort+); rozmowa z asystentem tekstem; opcjonalna korekta
  komfortu na krzywej pogodowej C.MG3; oszczędności/backtest przeżywają restart HA.
- **Silnik:** nie gubi ładowania CWU przy kompresji slotów; wybieg zależny od zaufania; audyt hybrydowy
  nakłada poprawki CO na plan zamiast go zastępować.
- **Home Assistant:** nowe automatyzacje (przeciwmrozowa, synchronizacja krzywej, wznowienie po
  wietrzeniu, harmonogram TRV, zawieszone alarmy TRV), skrypty krzywej, cztery nowe helpery; moc CO
  z debounce, żeby przejścia CWU nie liczyły się jako CO.
- **Z-Wave:** agent czyta właściwe bity statusu FGT-001 i bieżącą baterię; automatyzacje self-heal
  traktują odpowiedź REST jako gotowy JSON (filtr `from_json` psuł cotygodniową aktualizację).

**v2.4 (2026-09-25)** — AI steruje sterownikiem obiegu C.MG3; HTTPS + opcjonalny klucz API dla
endpointu LLM; sterowanie sezonem (v2.3).

## Roadmapa

- ~~Silnik planowania + weryfikacja hybrydowa LLM, oszczędności i diagnostyka~~ — dostarczone w v2 (docs/ENGINE.pl.md).
- **Własna integracja Home Assistant** (`custom_components/`) z config-flow — projekt jako
  prawdziwa integracja HA (host Ollama, klucz Pstryk itd.) zamiast AppDaemon + helpery.
- **Warstwa symbolicznego zapisu flag** — C.MI zapisuje flagi (np. `FLAG_DHW_ACTIVATION_NO_YES`)
  jako nazwane transakcje (mapowanie rejestrów po stronie serwera). ESP pokrywa już sezon +
  główne flagi włączające przez przełączniki RMW (patrz docs/CONFIG-FLAGS.md); dokończenie
  pozostałych „gated" grup to ostatnia luka parytetu.


## Licencja

MIT — patrz [LICENSE](LICENSE).
