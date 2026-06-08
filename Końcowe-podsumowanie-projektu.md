## Podsumowanie i realizacja założeń

Projekt systemu do zarządzania hotelem został zakończony sukcesem, a wszystkie główne założenia funkcjonalne zostały zrealizowane. Udało się zbudować intuicyjną, wydajną i autonomiczną aplikację okienkową.

### Co udało nam się zaimplementować finalnie?

1. **Bazę danych:**
   * Zrezygnowaliśmy z konieczności ręcznego konfigurowania serwerów SQL. Aplikacja wykorzystuje bazę SQLite, która dzięki metodzie `InitializeBase()` sama tworzy plik `.db` oraz odpowiednie tabele przy pierwszym uruchomieniu.

2. **Logikę działania aplikacji (Backend):**
   * Stworzono algorytm automatycznego przydzielania wolnego pokoju na podstawie wybranego standardu (DBLQ, SGL itp.) i sprawdzania dostępności w czasie.

3. **Połączenie ze sobą procesów:**
   * Tak jak w prawdziwym hotelu. Np. kliknięcie "Wymelduj" nie tylko zwalnia pokój, ale automatycznie nadaje mu status "Do sprzątania" w osobnym module aplikacji.

4. **Intuicyjny interfejs użytkownika (GUI):**
   * Zaimplementowano oznaczanie kolorami dla różnych statusów rezerwacji i czystości pokoi (zielony/czerwony/niebieski), co znacząco przyspiesza ocenę sytuacji przez personel.
   * Dodano globalne skróty klawiszowe wspierające szybką nawigację (np. `R` - Rezerwacje, `Z` - Zameldowania).

5. **Panel informacyjny (Dashboard):**
   Wyświetlanie statystyk hotelu na żywo (zameldowania, wymeldowania, wolne pokoje) dla dowolnie wybranego dnia.

### Dzięki temu udało nam się zrealizować wszystkie 3 założenia z przeglądu rynku.

### Możliwości dalszego rozwoju
Architektura programu pozwala na łatwą rozbudowę w przyszłości. Potencjalne nowe moduły to:
* Rozbudowa modułu płatności 
* Generowanie rachunków/faktur przy płatnościach
* Moduł dla restauracji hotelowej (doliczanie posiłków do rachunku gościa)
* Logowanie z podziałem na role (Administrator, Recepcja, Housekeeping)
* Generowanie raportów (np. ilość posprzątanych pokoi danego dnia, ilość gości w miesiącu, raporty finansowe)
* Rozbudowa modułu wymeldowań o rozszerzony kalendarz wyrózniający nam dni, w które wyjeżdzają goście