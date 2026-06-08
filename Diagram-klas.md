# WSTĘPNY DIAGRAM

```mermaid
classDiagram
direction TB

class Home {
  <<glowne okno>>
  otwiera moduly aplikacji
  pokazuje dashboard
}

class FormularzeRezerwacji {
  <<formularze>>
  tworzenie rezerwacji
  lista zameldowan
  lista wymeldowan
  szczegoly rezerwacji
}

class FormularzePokoi {
  <<formularze>>
  lista pokoi
  stan czystosci
  panel pokoju
}

class PanelAdministratora {
  <<formularz>>
  dodawanie wiadomosci hotelowych
}

class DashboardService {
  <<serwis>>
  liczy statystyki hotelu
}

class RezerwacjaService {
  <<serwis SQLite>>
  obsluguje rezerwacje
  obsluguje pokoje
  obsluguje czystosc
  obsluguje wiadomosci
}

class PobudkaService {
  <<serwis SQLite>>
  zapisuje pobudki
  pobiera pobudki
}

class Rezerwacja {
  <<model>>
  dane goscia
  pokoj
  termin pobytu
  status meldunku
  platnosc
  czystosc pokoju
}

class Pobudka {
  <<model>>
  gosc
  pokoj
  data
  godzina
}

class DashboardStats {
  <<model>>
  zameldowania
  wymeldowania
  goscie
  wolne pokoje
}

class SQLiteHotelDB {
  <<baza danych>>
  Rezerwacje
  Pobudki
  WiadomosciHotelowe
}

Home --> FormularzeRezerwacji : otwiera
Home --> FormularzePokoi : otwiera
Home --> PanelAdministratora : otwiera
Home --> DashboardService : pobiera statystyki
Home --> PobudkaService : pokazuje pobudki
Home --> RezerwacjaService : pokazuje wiadomosci

FormularzeRezerwacji --> RezerwacjaService : tworza i aktualizuja rezerwacje
FormularzePokoi --> RezerwacjaService : sprawdzaja pokoje i czystosc
FormularzePokoi --> PobudkaService : dodaja pobudki
PanelAdministratora --> RezerwacjaService : dodaje wiadomosci

DashboardService --> RezerwacjaService : analizuje rezerwacje

RezerwacjaService --> Rezerwacja : tworzy i zwraca
PobudkaService --> Pobudka : tworzy i zwraca
DashboardService --> DashboardStats : tworzy

RezerwacjaService --> SQLiteHotelDB : zapis/odczyt
PobudkaService --> SQLiteHotelDB : zapis/odczyt
```