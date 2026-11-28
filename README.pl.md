# Payment Foundry

[English](README.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Italiano](README.it.md) | [Español](README.es.md) | [Português](README.pt.md) | [Polski](README.pl.md) | [العربية](README.ar.md)

Współpraca międzyfunkcyjna, nie tylko kod.

---

## Czym jest ten projekt

Większość asystentów programistycznych AI generuje integrację PSP bezpośrednio z promptu: formularz płatności, handler webhooków, gotowe. Kod może działać, ale decyzje stojące za nim (zakres PCI, reguły oszustw, waluta rozliczeniowa, strategia ponawiania) nigdy nie zostały faktycznie podjęte przez odpowiedzialne osoby.

Payment Foundry prowadzi zamiast tego ustrukturyzowane zaangażowanie. Agent AI na poziomie seniorskim (Engagement Manager) prowadzi Twój zespół techniczny od określania zakresu po implementację, a po drodze zbiera wymagania od ról, które będą musiały żyć z rezultatem: Zgodność, Oszustwa, Bezpieczeństwo, Finanse, Backend, Frontend, Architektura i Kierownik ds. Płatności.

Jedna sesja. Osiem perspektyw. Jeden Implementation Brief, który Twoi inżynierowie mogą zrealizować.

---

## Co otrzymujesz

| Możliwość | Co robi |
|---|---|
| Ustrukturyzowany przebieg zaangażowania | Prowadzi Twój zespół przez określanie zakresu, wymagania, implementację i przegląd w ustalonej, logicznej kolejności |
| Zbieranie wymagań interesariuszy | Zapisuje decyzje i ograniczenia każdej roli w dedykowanym pliku w trakcie sesji |
| Przykłady kodu oparte na PSP | Każdy przykład kodu jest prawdziwy i uruchamialny, zaadaptowany ze zweryfikowanej zawartości referencyjnej PSP, nigdy pseudokod |
| Przeglądy specjalistów | Ośmiu pod-agentów odpowiada zatwierdź, oznacz lub zablokuj, z uzasadnieniem, w kluczowych punktach decyzyjnych |
| Implementation Brief | Jeden pisemny dokument obejmujący decyzje, kod, otwarte kwestie i wszystko co niezweryfikowane |
| Rozszerzalny o nowe PSP | Dodaj nowy PSP postępując zgodnie z istniejącą strukturą `psps/<nazwa>/`, bez zmian w głównych instrukcjach |

---

## Przebieg sesji

```
/start-session
      |
      v
  Zakres i ograniczenia  ->  Wymagania interesariuszy (jedna rola na raz)
      |
      v
  /validate-context  ->  Weryfikacja zawartości referencyjnej PSP wobec oficjalnych źródeł
      |
      v
  /mockup (opcjonalnie)  ->  Makieta koncepcyjna w barwach marki, przegląd specjalistów, korekta zakresu
      |
      v
  Główne płatności -> Webhooki -> Produkty i Ceny -> Podatki -> Platforma -> Capital
                                          -> Terminal -> Wydawanie kart -> Treasury -> Stablecoiny -> Crypto Onramp (zgodnie z zakresem)
      |
      v
  Przeglądy specjalistów (zatwierdź / oznacz / zablokuj)
      |
      v
/wrap-up  ->  Brief + Szczegółowy przewodnik + Checklista go-live (outputs/<engagement>/)
```

---

## Wspierane PSP

| PSP | Status | Linie produktowe |
|---|---|---|
| Stripe | Dostępny | Płatności (w tym Payment Links), Produkty i Ceny, Billing, Podatki, Platforma (Connect), Capital, Terminal, Wydawanie kart (Issuing), Treasury, Stablecoiny, Crypto Onramp, Oszustwa i Spory (Radar), Raportowanie |

Planowane są kolejne PSP. Aby poprosić o nowy lub wnieść wkład, otwórz issue lub pull request.

---

## Wymagania wstępne

- Jeden ze wspieranych agentów AI do programowania: Claude Code, Google Antigravity, AWS Kiro lub Mistral Vibe. Zobacz `setup/other-agents.md` po uwagi dotyczące konfiguracji poszczególnych narzędzi
- Wspierany PSP (v1: tylko Stripe)
- Testowe klucze API Stripe (publishable + secret)

---

## Szybki start (cztery kroki)

### 1. Sklonuj i wejdź do katalogu

```bash
git clone https://github.com/cmendezs/payment-foundry.git
cd payment-foundry
```

### 2. Skonfiguruj środowisko

```bash
cp .env.example .env
# Otwórz .env i wpisz swoje testowe klucze Stripe
# Zobacz setup/environment-keys.md po szczegóły
```

### 3. Przeczytaj checklistę pierwszej sesji

Otwórz `setup/first-session-checklist.md` i przejdź przez nią przed pierwszą sesją. Zajmuje to około dziesięciu minut i zapobiega najczęstszym problemom z konfiguracją.

### 4. Uruchom i rozpocznij zaangażowanie

```bash
claude
```

Następnie w sesji Claude Code:

```
/start-session
```

Używasz Google Antigravity, AWS Kiro lub Mistral Vibe? Ten sam przepływ `/start-session`, `/validate-context`, `/mockup` i `/wrap-up` jest dostępny w każdym z nich, zobacz `setup/other-agents.md` po odpowiednie kroki uruchomienia i lokalizacje skilli.

---

## Komendy Slash

Cztery komendy obejmują cały cykl życia zaangażowania. `/mockup` jest opcjonalna.

| Komenda | Kiedy uruchomić | Co robi |
|---|---|---|
| `/start-session` | Na początku każdego zaangażowania | Identyfikuje PSP, określa zakres zaangażowania, zbiera wymagania interesariuszy rola po roli i proponuje sekwencję implementacji |
| `/validate-context` | Po `/start-session`, przed rozpoczęciem implementacji | Weryfikuje fakty specyficzne dla PSP w zakresie (status, ceny, ograniczenia funkcjonalności, ciągi nagłówków, wersje API) wobec oficjalnych źródeł PSP i zapisuje co jest zweryfikowane, niezweryfikowane lub zablokowane |
| `/mockup` (opcjonalnie) | Po `/validate-context`, przed głównymi płatnościami, tylko jeśli zespół tego chce | Tworzy statyczną, klikalną makietę koncepcyjną ścieżek w zakresie, w barwach marki pobranych z wytycznych marki lub publicznej strony internetowej firmy (potwierdzonych przez firmę), poddaje ją przeglądowi specjalistów i zapisuje zmiany zakresu |
| `/wrap-up` | Na końcu zaangażowania | Zbiera otwarte kwestie, dokumentuje wyniki pod-agentów i tworzy trzy artefakty pod `outputs/<engagement>/`: wykonawczy Implementation Brief, szczegółowy Przewodnik Implementacji zorientowany na kod i Checklistę Gotowości do Go-Live |

Wszystko pomiędzy `/start-session` a `/wrap-up` jest obsługiwane konwersacyjnie przez Engagement Managera: wskazówki implementacyjne, przykłady kodu i przeglądy specjalistów w miarę pojawiania się decyzji.

---

## Jak działa sesja

Typowe zaangażowanie przechodzi przez te etapy w kolejności:

1. **Zakres** : przypadek użycia, stos technologiczny, rynki, waluty, harmonogram, wielkość zespołu
2. **Wymagania interesariuszy** : Kierownik ds. Płatności, Zgodność, Oszustwa, Backend, Frontend, Architektura, Bezpieczeństwo, Finanse, zbierane konwersacyjnie i zapisywane jako pliki referencyjne
3. **Walidacja kontekstu** : `/validate-context` weryfikuje fakty specyficzne dla PSP w zakresie wobec oficjalnych źródeł i zapisuje elementy zweryfikowane, niezweryfikowane i zablokowane
4. **Makieta koncepcyjna** (opcjonalnie) : `/mockup` tworzy statyczną makietę ścieżek w zakresie w barwach marki, specjaliści ją przeglądają, a zakres jest korygowany przed rozpoczęciem implementacji
5. **Główne płatności** : Payment Intents, Payment Element, Payment Links, obsługa potwierdzenia
6. **Webhooki** : obsługa zdarzeń, rekoncyliacja stanu zamówień, ponawianie
7. **Katalog Produktów i Cen** (jeśli Billing lub Podatki są w zakresie) : współdzielone prymitywy katalogu (`Product`, `Price`, `tax_code`, `tax_behavior`, `currency_options`), do ustalenia raz przed każdym konsumentem
8. **Podatki** (jeśli dotyczy) : rejestracje, automatyczne naliczanie podatku na Invoices i Checkout, Tax IDs, reverse charge, marketplace facilitator pod Connect
9. **Przepływy platformowe** (jeśli dotyczy) : Connect, płatności wielostronne, opłaty platformy
10. **Capital** (jeśli dotyczy) : finansowanie oferowane przez platformę, kwalifikacja, ujawnienia, kierowanie spłat
11. **Przepływy osobiste** (jeśli dotyczy) : Terminal, zarządzanie czytnikami, Payment Intents osobiste
12. **Wydawanie kart** (jeśli dotyczy) : wydane karty, kontrole wydatków, webhooki autoryzacji
13. **Treasury** (jeśli dotyczy) : konta finansowe, ruchy pieniężne, model księgi pending vs. final, parowanie z Issuing
14. **Rozszerzenia stablecoin** (jeśli dotyczy) : akceptacja przez Optimized Checkout, salda stablecoin Treasury, wydatki kart Issuing z salda stablecoin, Open Issuance przez Bridge
15. **Crypto Onramp** (jeśli dotyczy) : wbudowany zakup fiat-na-krypto, tryby integracji i KYC, Stripe jako merchant of record
16. **Przeglądy specjalistów** : każdy pod-agent ładuje swój plik wymagań, analizuje istotne decyzje i tworzy wynik zatwierdź / oznacz / zablokuj z uzasadnieniem
17. **Artefakty zaangażowania** : wykonawczy Implementation Brief, szczegółowy Przewodnik Implementacji zorientowany na kod i Checklista Gotowości do Go-Live dla danego zaangażowania

Engagement Manager proponuje tę sekwencję na początku i dostosowuje ją do tego, co faktycznie jest w zakresie Twojego zespołu.

---

## Pod-agenci specjaliści

Ośmiu specjalistów jest dostępnych do przeglądu międzyfunkcyjnego. Engagement Manager wywołuje ich w odpowiednich punktach decyzyjnych: nie musisz ich wywoływać bezpośrednio.

| Specjalista | Zakres przeglądu |
|---|---|
| Kierownik ds. Płatności | Monitorowanie KPI, ryzyko migracji, zarządzanie operacyjne |
| Specjalista ds. Zgodności | Zakres PCI, SCA/3DS2, rezydencja danych, ślad audytowy |
| Specjalista ds. Oszustw | Reguły ryzyka, strategia 3DS, proces sporów i obciążeń zwrotnych |
| Specjalista ds. Bezpieczeństwa | Zarządzanie sekretami, walidacja podpisów webhooków, kontrole antyfraudowe |
| Architekt Rozwiązań | Wzorce integracji, tryby awarii, skalowalność |
| Programista Frontend | UX płatności, obsługa błędów, dostępność, lokalizacja |
| Programista Backend | Idempotencja, przetwarzanie webhooków, ponawianie, rekoncyliacja |
| Finanse i Skarbowość | Rozliczenia, wielowalutowość, wypłaty, raportowanie, podatki |

Każdy specjalista tworzy wynik: **zatwierdź**, **oznacz** (kontynuuj z warunkami) lub **zablokuj** (zatrzymaj do rozwiązania). Engagement Manager pomaga rozwiązać oznaczenia i blokady przed kontynuowaniem.

---

## Struktura projektu

```
payment-foundry/
├── README.md                        # Jesteś tutaj
├── CLAUDE.md                        # Instrukcje Engagement Managera
├── AGENTS.md                        # Wskaźnik współdzielonych instrukcji, odczytywany przez Mistral Vibe, AWS Kiro i inne narzędzia kompatybilne z AGENTS.md
├── .env.example                     # Skopiuj do .env i wpisz klucze
│
├── setup/                           # Uruchom raz przed pierwszą sesją
│   ├── installation-guide.md
│   ├── first-session-checklist.md
│   ├── environment-keys.md
│   └── other-agents.md              # Uwagi dla poszczególnych narzędzi: Claude Code, Antigravity, Kiro, Vibe
│
├── skills/
│   └── payment-foundry/             # Źródło prawdy dla czterech skilli
│       ├── start-session/SKILL.md      # Komenda /start-session
│       ├── validate-context/SKILL.md   # Komenda /validate-context
│       ├── mockup/SKILL.md             # Komenda /mockup (opcjonalna)
│       └── wrap-up/SKILL.md            # Komenda /wrap-up
│
├── scripts/
│   └── setup-agents.sh              # Dystrybuuje skills/payment-foundry/ do każdego narzędzia poniżej
│
├── .claude/skills/                  # Kopia Claude Code (generowana przez scripts/setup-agents.sh)
├── .agents/skills/payment-foundry/  # Kopia Google Antigravity / AWS Kiro (generowana przez scripts/setup-agents.sh)
├── .vibe/agents/payment-foundry.toml # Profil pod-agenta Mistral Vibe (generowany przez scripts/setup-agents.sh)
│
├── sub-agents/                      # Definicje specjalistów
│   ├── README.md                    # Procedura wywołania
│   ├── head-of-payments.md
│   ├── compliance-officer.md
│   ├── fraud-officer.md
│   ├── security-officer.md
│   ├── solution-architect.md
│   ├── frontend-developer.md
│   ├── backend-developer.md
│   └── finance-treasury.md
│
├── psps/                            # Zawartość referencyjna PSP, ładowana w czasie wykonania
│   └── stripe/
│       ├── README.md                # Indeks: który plik obejmuje co
│       ├── payments.md              # Payment Intents, Payment Element, Payment Links
│       ├── products-and-prices.md   # Współdzielone prymitywy katalogu (Product, Price, tax_code, tax_behavior)
│       ├── billing.md               # Subskrypcje, fakturowanie, portal klienta, dunning
│       ├── tax.md                   # Stripe Tax: rejestracje, automatyczny podatek, Tax IDs
│       ├── platform.md              # Connect: Standard / Express / Custom, transfery, wypłaty
│       ├── capital.md               # Stripe Capital (finansowanie Connect dla podłączonych kont)
│       ├── terminal.md              # Osobiście / point-of-sale: czytniki, connection tokeny
│       ├── issuing.md               # Wydawanie kart: posiadacze, kontrole wydatków, autoryzacje
│       ├── treasury.md              # Wbudowana bankowość (konta finansowe, ACH/wire, OutboundPayments)
│       ├── stablecoins.md           # Przekrojowe: akceptacja Optimized Checkout, salda, Open Issuance
│       ├── crypto-onramp.md         # Wbudowany zakup fiat-na-krypto (Stripe jako merchant of record)
│       ├── fraud-and-disputes.md    # Radar (w tym Fraud Teams), 3DS, obciążenia zwrotne
│       ├── reports.md               # API raportowania, Activity Report, Sigma
│       └── testing-and-ops.md       # Tryb test/live, testowanie webhooków, wersjonowanie API
│
├── context/                         # Szablony zakresu i wymagań
│   ├── business-info.md              # Przewodnik zakresu /start-session
│   ├── go-live-checklist-template.md # Szablon źródłowy checklisty go-live
│   ├── head-of-payments-requirements.md
│   ├── compliance-officer-requirements.md
│   ├── fraud-officer-requirements.md
│   ├── backend-developer-requirements.md
│   ├── frontend-developer-requirements.md
│   ├── solution-architect-requirements.md
│   ├── security-officer-requirements.md
│   └── finance-treasury-requirements.md
│
└── outputs/                                # Wyniki zaangażowania, ignorowane przez git
    └── <engagement>/                       # Jeden folder na zaangażowanie
        ├── <role>-requirements.md          # Zbierane na rolę przez /start-session
        ├── context-validation.md           # Tworzony przez /validate-context
        ├── mockup/                         # Opcjonalny, tworzony przez /mockup
        │   ├── index.html                  # Statyczna, klikalna makieta koncepcyjna
        │   ├── brand.md                    # Wartości marki i status potwierdzenia
        │   ├── walkthrough.md              # Opis ekran po ekranie dla specjalistów
        │   └── review.md                   # Wyniki przeglądów specjalistów
        ├── implementation-detailed.md      # Podręcznik programisty z kodem
        ├── implementation-brief.md         # Warstwa wykonawcza, tworzona przez /wrap-up
        └── go-live-checklist.md            # Zaadaptowany z szablonu przez /wrap-up
```

Informacje o firmie znajdują się w `context/business-info.md` i są aktualizowane w miejscu między zaangażowaniami, nigdy kopiowane na zaangażowanie.

---

## Dodawanie nowego PSP

Utwórz folder pod `psps/<nazwa>/` z plikiem indeksowym `README.md` i jednym plikiem na linię produktową. Postępuj zgodnie ze strukturą `psps/stripe/`. Żadne zmiany w `CLAUDE.md` ani `sub-agents/` nie są potrzebne.

---

## Licencja

Ten projekt jest licencjonowany na podstawie Apache License 2.0. Zobacz plik `LICENSE` po szczegóły.
