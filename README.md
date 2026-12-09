# Agent Hermes

Polski · [English](README.en.md)

Hermes jest agentem w [studio.imbir.media](https://studio.imbir.media/) i w Telegramie. Tam też przeniesiono odpowiedzi pod postami.

Zwykła przeglądarka nie wpuszcza do miniaplikacji. Tak wygląda ta odmowa:

![Odmowa w przeglądarce](images/hermes.png)

Wejście jest przyciskiem menu bota w Telegramie. W rozmowie wybiera się model.

![Wybór modelu](images/modele.png)

Nie ma osobnego zrzutu wnętrza miniaplikacji po tym wejściu. Jest odmowa przeglądarki i wybór modelu w Telegramie.


## Opis i zakres

Agent AI dostępny w Studio i Telegramie; rozmowy, wybór modelu oraz wejście do miniaplikacji przez menu bota.

### Główne funkcje

- Rozmowa z agentem.
- wybór modelu.
- otwieranie miniaplikacji przez menu Telegrama..

### Jak działa

```mermaid
flowchart LR
    N0["Telegram"] --> N1
    N1["menu bota"] --> N2
    N2["miniaplikacja"] --> N3
    N3["agent"]
```

[Schemat w docs/img](docs/img/przeplyw.md). To schemat, nie zrzut działającej aplikacji.

### Technologie

Telegram Mini App i agent AI. Pełnego kodu miniaplikacji nie odnaleziono w źródłowej dokumentacji.

### Status i ograniczenia

Istniejące zrzuty pokazują odmowę zwykłej przeglądarki i wybór modelu; nie potwierdzają działania wszystkich funkcji.

Opis uzupełniono 9 grudnia 2026 na podstawie istniejącego README i dokumentacji projektowej z 2–3 grudnia. Nie jest to nowy test produkcyjny.
