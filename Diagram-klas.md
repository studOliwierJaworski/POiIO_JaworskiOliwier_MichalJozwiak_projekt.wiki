# WSTĘPNY DIAGRAM

```mermaid
classDiagram
direction TB

class Home {
  <<glowne okno>>
  dashboard
  menu aplikacji
}

class TworzenieRezerwacjiForm {
  <<formularz>>
  tworzy rezerwacje
}

class ZameldowaniaListaForm {
  <<formularz>>
  pokazuje rezerwacje
  otwiera szczegoly
}

class WymeldowaniaListaForm {
  <<formularz>>
  pokazuje wymeldowania
  otwiera szczegoly
}

class SzczegolyRezerwacjiForm {
  <<formularz>>
  edytuje rezerwacje
  zmienia status meldunku
}

class StanCzystosciForm {
  <<formularz>>
  zmienia stan czystosci
}

class PanelPokojuForm {
  <<formularz>>
  dodaje pobudke
}

class ListaPokoiForm {
  <<formularz>>
  pokazuje pokoje hotelowe
}

class PanelAdministratora {
  <<formularz>>
  dodaje wiadomosci
}

class RezerwacjaService {
  <<serwis SQLite>>
  rezerwacje
  pokoje
  czystosc
  wiadomosci
}

class PobudkaService {
  <<serwis SQLite>>
  pobudki
}

class DashboardService {
  <<serwis>>
  statystyki
}

class Rezerwacja {
  <<model>>
  gosc
  pokoj
  termin
  status
  platnosc
  czystosc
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
  wolnePokoje
}

class SQLiteHotelDB {
  <<baza danych>>
  Rezerwacje
  Pobudki
  WiadomosciHotelowe
}

Home --> TworzenieRezerwacjiForm : otwiera
Home --> ZameldowaniaListaForm : otwiera
Home --> WymeldowaniaListaForm : otwiera
Home --> StanCzystosciForm : otwiera
Home --> PanelPokojuForm : otwiera
Home --> ListaPokoiForm : otwiera
Home --> PanelAdministratora : otwiera

Home --> DashboardService : pobiera statystyki
Home --> PobudkaService : pobiera pobudki
Home --> RezerwacjaService : pobiera wiadomosci

TworzenieRezerwacjiForm --> Rezerwacja : tworzy
TworzenieRezerwacjiForm --> RezerwacjaService : zapisuje

ZameldowaniaListaForm --> RezerwacjaService : pobiera/usuwa
ZameldowaniaListaForm --> SzczegolyRezerwacjiForm : otwiera

WymeldowaniaListaForm --> RezerwacjaService : pobiera
WymeldowaniaListaForm --> SzczegolyRezerwacjiForm : otwiera

SzczegolyRezerwacjiForm --> Rezerwacja : edytuje
SzczegolyRezerwacjiForm --> RezerwacjaService : aktualizuje

StanCzystosciForm --> RezerwacjaService : aktualizuje czystosc

PanelPokojuForm --> RezerwacjaService : sprawdza goscia
PanelPokojuForm --> Pobudka : tworzy
PanelPokojuForm --> PobudkaService : zapisuje

PanelAdministratora --> RezerwacjaService : zapisuje wiadomosc

DashboardService --> RezerwacjaService : pobiera rezerwacje
DashboardService --> DashboardStats : tworzy

RezerwacjaService --> Rezerwacja : tworzy/zwraca
PobudkaService --> Pobudka : tworzy/zwraca

RezerwacjaService --> SQLiteHotelDB : zapis/odczyt
PobudkaService --> SQLiteHotelDB : zapis/odczyt
```