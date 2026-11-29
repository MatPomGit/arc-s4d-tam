# Runbook msc-s4d-tam

## Przygotowanie
Sprawdź `git rev-parse HEAD`, `git status --short`, [AGENTS.md](../../AGENTS.md), uprawnienia i dostępne zasoby. Używaj izolowanego środowiska; wersje zależności zgodnie z [CI](../../.github/workflows/ci.yml). Nie uruchamiaj niezaufanych PR na stałym runnerze.

## Weryfikacja i uruchomienie
```bash
python -m pip install -e '.[dev]'
python -m compileall -q src tests
python -m pytest --cov=s4dtam_benchmark --cov-report=term-missing
python -m ruff check src tests tools
python -m mypy src
```

Smoke: `s4dtam-bench run configs/experiments/smoke.yaml` w czystym katalogu roboczym. Sprawdź manifest, wersje i pliki wynikowe; nie nadpisuj wyników pełnego benchmarku. `s4dtam-release-check` to kontrola gotowości, nie zgoda na wydanie. Budowę wydania i publikację prowadź oddzielnie.

## Diagnostyka i zatrzymanie
Przy FAIL zapisz pierwszy błąd, dokładny SHA, polecenie i wersje narzędzi. Napraw przyczynę i powtórz właściwy test. Zatrzymuj tylko własne procesy, zachowaj wyniki częściowe. Brak danych lub środowiska oznacz NOT_RUN/UNAVAILABLE.

## Odtworzenie i odbiór
Zabezpiecz konfiguracje i wyniki w uprawnionym magazynie; odtwórz poprzedni zweryfikowany SHA w osobnym katalogu i ponownie uruchom kontrole. Nie wykonuj force-push ani automatycznego usuwania danych. W PR zapisz wyniki PASS/FAIL/NOT_RUN oraz blokady. Publikacja i zmiany produkcyjne wymagają odrębnej zgody.
