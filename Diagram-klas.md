# WSTĘPNY DIAGRAM

```mermaid
classDiagram
direction TB

class Home {
  dashboard
  menu aplikacji
}

class TworzenieRezerwacjiForm {
  tworzy rezerwacje
}

class ZameldowaniaListaForm {
  pokazuje rezerwacje
  otwiera szczegoly
}

class WymeldowaniaListaForm {
  pokazuje wymeldowania
  otwiera szczegoly
}

class SzczegolyRezerwacjiForm {
  edytuje rezerwacje
  zmienia status meldunku
}

class StanCzystosciForm {
  zmienia stan czystosci
}

class PanelPokojuForm {
  dodaje pobudke
}

class ListaPokoiForm {
  pokazuje pokoje hotelowe
}

class PanelAdministratora {
  dodaje wiadomosci
}

class RezerwacjaService {
  rezerwacje
  pokoje
  czystosc
  wiadomosci
}

class PobudkaService {
  pobudki
}

class DashboardService {
  statystyki
}

class Rezerwacja {
  gosc
  pokoj
  termin
  status
  platnosc
  czystosc
}

class Pobudka {
  gosc
  pokoj
  data
  godzina
}

class DashboardStats {
  zameldowania
  wymeldowania
  goscie
  wolnePokoje
}

class SQLiteHotelDB {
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