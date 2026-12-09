# 🎬 KinoFinder – Agregator Seansów Kinowych

Aplikacja webowa w języku Java pozwalająca na szybkie wyszukiwanie seansów filmowych w okolicy, porównywanie cen biletów oraz sprawdzanie dostępności miejsc w kinach – zaprojektowana na wzór przejrzystego grafiku zajęć (jak w aplikacji Zdrofit).

Docelowo aplikacja ma zostać wdrożona publicznie w chmurze, aby ułatwić użytkownikom szybki wybór seansu bez przeklikiwania się przez strony poszczególnych sieci kinowych.

---

## 👥 Zespół
* `Aleksandra Rutkowska` 
* `Oliwia Pernak` 

---

## 🚀 Główne funkcjonalności (10)
1. **Harmonogram dzienny** – widok seansów w układzie godzinowym na wybrany dzień.
2. **Wyszukiwarka po tytule** – filtrowanie repertuaru po fragmencie nazwy filmu.
3. **Filtrowanie po promieniu** – wyszukiwanie kin w promieniu np. 5 km, 10 km, 20 km od użytkownika.
4. **Filtry szczegółowe** – gatunek, format (2D/3D/IMAX), wersja językowa, sieć kin.
5. **Sortowanie** – po cenie biletu, godzinie rozpoczęcia oraz odległości od użytkownika.
6. **Porównywarka cen** – zestawienie cen tego samego filmu w różnych kinach.
7. **Status dostępności miejsc** – liczba wolnych miejsc oraz status (*Dostępne* / *Ostatnie miejsca* / *Wyprzedane*).
8. **Przekierowanie do kina** – bezpośredni link do zakupu biletu na stronie wybranego kina (z blokadą przy 0 wolnych miejsc).
9. **Plan na weekend** – tymczasowa lista ulubionych seansów (bez wymogu logowania).
10. **Szczegóły filmu** – opis, czas trwania, ocena i dodatkowe informacje o seansie.

---

## 🛠️ Technologie i wymagania techniczne
* **Język i framework:** Java 21+, Spring Boot
* **Testy automatyczne:** JUnit 5 (testy jednostkowe logiki sortowania, obliczania odległości i wyjątków)
* **Obsługa błędów:** Globalna obsługa wyjątków (`@ControllerAdvice`) oraz własne wyjątki (m.in. `BrakMiejscException`, `NieprawidlowyPromienException`, `SeansNieZnalezionyException`)
* **Bezpieczeństwo:** Zgodnie z założeniami projektu aplikacja nie przechowuje danych wrażliwych użytkowników i nie wymaga logowania ani szyfrowania haseł.

---
