# Estymator czasu półmaratonu

Aplikacja w Streamlit, która z opisu napisanego własnymi słowami odczytuje płeć, wiek i czas na 5 km, a następnie model uczenia maszynowego wytrenowany na ponad 18 tysiącach wyników Półmaratonu Wrocławskiego 2023 szacuje czas ukończenia półmaratonu.

[Kod na GitHubie](https://github.com/Nicram66/halfmarathon){ .md-button .md-button--primary }

!!! note "Wersja demonstracyjna"
    Aplikacja działała na Digital Ocean App Platform, ale nie jest już dostępna online. Poniżej opisuję, jak działała i jakie wyniki osiągał model.

## Zrzut ekranu

![Ekran startowy aplikacji](img/aplikacja.png)

## Jak działa

1. Użytkownik przedstawia się w jednym lub kilku zdaniach, na przykład: *„Cześć, jestem Ania, mam 32 lata i swoje 5 km biegam w 27 minut i 30 sekund.”*
2. Model językowy OpenAI wyodrębnia z tekstu płeć, wiek i czas na 5 km do formatu JSON, a aplikacja sprawdza, czy niczego nie brakuje i czy wartości są realistyczne.
3. Model Gradient Boosting przewiduje czas półmaratonu i pokazuje go razem ze średnim tempem na kilometr oraz typowym błędem prognozy.
4. Każde wywołanie modelu językowego jest monitorowane w Langfuse (koszt, czas odpowiedzi, poprawność danych), a użytkownik może ocenić wynik przyciskami 👍 / 👎.

**Przykład:** dla opisu Ani model szacuje czas **2:00:20**, czyli średnie tempo około **5:42 min/km**.

## Model i wyniki

Dane pochodzą z wyników Półmaratonu Wrocławskiego 2023. Po wyczyszczeniu (usunięciu osób, które nie ukończyły biegu, błędnych roczników i nierealistycznych czasów) do treningu trafiło **18 373 biegaczy**. W notatniku porównałem różne zestawy cech i modele, a najlepszy okazał się Gradient Boosting na trzech cechach: czasie na 5 km, płci i wieku.

| Metryka (zbiór testowy) | Wynik |
|---|---|
| Średni błąd bezwzględny (MAE) | **± 5,0 min** |
| Mediana błędu (MedAE) | ± 3,8 min |
| Średni błąd procentowy (MAPE) | 3,9% |
| Współczynnik determinacji (R²) | 0,89 |

Oznacza to, że model myli się średnio o około 5 minut na dystansie, który większość biegaczy pokonuje w 1,5–2,5 godziny.

## Architektura

- **Trening (`train_model.ipynb`):** pobranie danych z Digital Ocean Spaces, czyszczenie, wybór cech, porównanie modeli i zapis wersjonowanego modelu z powrotem do Spaces.
- **Aplikacja (`app.py`):** interfejs w Streamlit, który przy starcie wczytuje najnowszy model ze Spaces (z kopią lokalną jako zapasem).
- **Ekstrakcja danych (`extraction.py`):** OpenAI zamienia tekst na JSON, a Langfuse zapisuje każde wywołanie i ocenia jego jakość.
- **Wdrożenie:** Digital Ocean App Platform z automatycznym wdrażaniem po każdym pushu na GitHub.

## Technologie

Python, Streamlit, scikit-learn, pandas, OpenAI API, Langfuse, Digital Ocean Spaces i App Platform.
