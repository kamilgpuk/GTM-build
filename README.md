# GTM Build — warsztat Claude Code

Witaj! W tym warsztacie zbudujesz **działający dashboard sprzedażowy** z prawdziwie wyglądających danych CRM — bez pisania ani jednej linijki kodu. Twoim narzędziem jest **Claude Desktop**, który poprowadzi Cię za rękę.

> **Nie jesteś osobą techniczną? Idealnie.** O to chodzi. Twoim zadaniem jest *mówić Claude'owi czego chcesz*, a nie kodować. Jeśli coś nie działa — napisz Claude'owi co widzisz, on naprawi.

---

## Zanim zaczniesz — co musisz mieć

1. **Konto GitHub** (masz, skoro to czytasz)
2. **Claude Desktop** zainstalowany ([pobierz tutaj](https://claude.ai/download))
3. **Git** zainstalowany — jeśli nie wiesz czy masz, nie martw się, Claude sprawdzi za Ciebie

Reszty (Node.js itp.) **nie musisz** instalować ręcznie — Claude zrobi to sam, jeśli będzie potrzebne.

---

## Krok 0: Zrób własną kopię tego repo

1. Na górze tej strony na GitHubie kliknij zielony przycisk **"Use this template"** → **"Create a new repository"**
2. Nazwij je jak chcesz (np. `moj-dashboard`), zostaw jako **Private** lub **Public** — bez różnicy
3. Kliknij **"Create repository"**

Teraz masz własną kopię. 🎉

---

## Krok 1: Pobierz repo na swój komputer

Nie wiesz jak? **Zapytaj Claude'a.** Otwórz Claude Desktop i napisz:

> Chcę sklonować moje repozytorium z GitHuba na komputer i otworzyć je w tobie. Adres repo to: [WKLEJ TUTAJ LINK DO SWOJEGO REPO]. Poprowadź mnie krok po kroku.

Claude przeprowadzi Cię przez resztę. Gdy skończysz, Claude powinien "widzieć" pliki w folderze.

**Sprawdź czy działa** — napisz do Claude'a:

> Co jest w tym repozytorium?

Powinien wymienić m.in. folder `data` z plikami CSV.

---

## Krok 2 (ETAP 1): Zbuduj dashboard

To jest serce warsztatu. Skopiuj ten prompt do Claude'a:

> Przeczytaj plik `data/crm_deals.csv` i zbuduj mi z tego dashboard webowy z wykresami. Chcę widzieć: lejek sprzedażowy (pipeline funnel), win rate, średni czas zamknięcia deala (sales cycle), oraz które branże zamykają się najszybciej. Zainstaluj wszystko czego potrzebujesz i uruchom dashboard lokalnie, żebym mógł go zobaczyć w przeglądarce.

Claude:
- zainstaluje potrzebne narzędzia (jeśli czegoś brakuje — zapyta lub zrobi sam),
- napisze kod,
- uruchomi serwer,
- da Ci link (zwykle `http://localhost:3000`).

Otwórz ten link w przeglądarce. **Masz dashboard.**

### Teraz się pobaw — iteruj

Dashboard to rozmowa, nie jednorazówka. Spróbuj:

> Dodaj tabelę ze wszystkimi dealami na dole.

> Zmień kolory na bardziej stonowane.

> Dodaj filtr, żebym mógł zobaczyć deale tylko jednego handlowca.

> Pokaż mi top 5 największych deali w pipeline.

Każda zmiana = jedna wiadomość. Eksperymentuj.

---

## Krok 3 (ETAP 2): Wystaw dashboard do internetu + zabezpiecz hasłem

Masz dashboard tylko u siebie. Wystawmy go pod prawdziwym linkiem, żeby dało się wysłać szefowi.

> Wrzuć mój dashboard na Vercel, żebym miał publiczny link, który mogę komuś wysłać.

Gdy dostaniesz link — otwórz go na telefonie. Działa z każdego urządzenia. 🌍

Teraz zabezpieczmy go, żeby nikt z zewnątrz nie wszedł na Twoje dane:

> Dodaj stronę logowania — żeby wejść na dashboard trzeba wpisać hasło. Ustaw hasło na `demo2026`.

Odśwież link — teraz prosi o hasło. 🔒

---

## Krok 4 (ETAP 3, bonus): Posprzątaj brudne dane

W folderze `data` jest drugi plik: `lead_sources_raw.csv`. To źródła leadów wpisywane **z ręki** przez handlowców — totalny bałagan ("spotkanie w kawiarni po konferencji", "napisałam na LinkedInie", "polecił go znajomy"...).

Najpierw zobacz bałagan:

> Przeczytaj `data/lead_sources_raw.csv`. Co tam jest? Ile jest różnych sposobów zapisania źródła leada?

Teraz niech Claude to uporządkuje:

> Skategoryzuj kolumnę `lead_source_raw` do 5 kategorii: LinkedIn, Cold Email, Event, Referral, Website Form. Zapisz wynik do nowego pliku `data/lead_sources_clean.csv` z dodatkową kolumną `lead_source_category`.

Przejrzyj wynik. Jeśli coś źle przypisał — powiedz mu:

> Pozycja "..." to nie Event, to Referral. Popraw.

Na koniec połącz to z dashboardem:

> Połącz `lead_source_category` z danymi o dealach (po kolumnie `deal_name`) i dodaj do dashboardu wykres "Win Rate by Lead Source". Potem zaktualizuj wersję na Vercel.

---

## Co jest w danych

### `data/crm_deals.csv` — 46 deali
| Kolumna | Co to |
|---|---|
| deal_name | nazwa projektu/deala |
| company | firma klienta |
| contact_name / contact_email | osoba kontaktowa |
| deal_stage | etap: Lead → Qualified → Proposal → Negotiation → Closed Won / Lost |
| deal_value_eur | wartość deala w EUR |
| create_date / close_date | data utworzenia / zamknięcia |
| deal_owner | handlowiec (Anna, Tomek, Marta) |
| industry | branża klienta |

### `data/lead_sources_raw.csv` — brudne źródła leadów (do Etapu 3)
| Kolumna | Co to |
|---|---|
| deal_name | nazwa deala (łączy się z plikiem wyżej) |
| deal_owner | handlowiec |
| lead_source_raw | skąd przyszedł lead — **wpisane z ręki, nieuporządkowane** |

---

## Utknąłeś?

**Napisz do Claude'a co widzisz.** Dosłownie wklej błąd albo opisz problem ("nie widzę nic w przeglądarce", "wyskoczył czerwony tekst"). Claude to narzędzie do rozwiązywania właśnie takich sytuacji — nie musisz wiedzieć co poszło nie tak.

Powodzenia! 🚀
