# WSTĘPNY DIAGRAM

```mermaid
classDiagram
direction LR

class Form {
  <<System.Windows.Forms.Form>>
}

class Home {
  <<WinForms>>
  +OdswiezDashboard()
  +OdswiezListePobudek()
  +OdswiezWiadomosci()
}

class TworzenieRezerwacjiForm {
  <<WinForms>>
  +btnZapisz_Click()
  +WyczyscFormularz()
}

class ZameldowaniaListaForm {
  <<WinForms>>
  +KonfigurujTabele()
  +OdswiezDane()
  +dgvLista_CellDoubleClick()
  +btnUsunRezerwacje_Click()
}

class WymeldowaniaListaForm {
  <<WinForms>>
  +KonfigurujTabele()
  +OdswiezDane()
  +dtpData_ValueChanged()
  +dgvLista_CellDoubleClick()
}

class SzczegolyRezerwacjiForm {
  <<WinForms>>
  -int idRezerwacji
  -Rezerwacja rezerwacja
  +WczytajDaneGoscia()
  +PrzepiszDaneDoObiektu()
  +btnZapisz_Click()
  +btnZamelduj_Click()
  +btnWymelduj_Click()
}

class StanCzystosciForm {
  <<WinForms>>
  +KonfigurujTabele()
  +OdswiezDane()
  +btnCzysty_Click()
  +btnDoSprzatania_Click()
}

class PanelPokojuForm {
  <<WinForms>>
  -int numerPokoju
  +btnDodajPobudke_Click()
}

class ListaPokoiForm {
  <<WinForms>>
  +WypelnijTabele()
}

class PanelAdministratora {
  <<WinForms>>
  +btnDodajWiadomosc_Click()
}

class Rezerwacja {
  <<Model>>
  +int Id
  +String Imie
  +String Nazwisko
  +int Pokoj
  +int IloscGosci
  +DateTime DataOd
  +DateTime DataDo
  +String StanCzystosci
  +String TypDokumentu
  +String NrDokumentu
  +String MetodaPlatnosci
  +double Kwota
  +String StatusRezerwacji
}

class Pobudka {
  <<Model>>
  +String Imie
  +String Nazwisko
  +int Pokoj
  +DateTime Data
  +String Godzina
}

class DashboardStats {
  <<Model>>
  +int liczbaZameldowan
  +int liczbaWymeldowan
  +int liczbaGosci
  +int liczbaWolnychPokoi
}

class RezerwacjaService {
  <<Service SQLite>>
  -String connectionString
  +InitializeBase()
  +Dodaj(Rezerwacja)
  +Usun(int)
  +Aktualizuj(Rezerwacja)
  +PobierzWszystkie()
  +PobierzPoId(int)
  +PobierzWymeldowaniaNaDzien(DateTime)
  +CzyPokojDostepny(int, DateTime, DateTime)
  +ZnajdzWolnyPokojZTypu(String, DateTime, DateTime)
  +PobierzTypDlaNumeruPokoju(int)
  +AktualizujStanCzystosci(int, String)
  +DodajWiadomosc(String, String)
  +PobierzWiadomosci()
}

class PobudkaService {
  <<Service SQLite>>
  -String connectionString
  +InitializeBase()
  +Dodaj(Pobudka)
  +PobierzWszystkie()
}

class DashboardService {
  <<Service>>
  +PobierzStatystyki(DateTime)
}

class SQLite_hotel_db {
  <<Database>>
  Rezerwacje
  Pobudki
  WiadomosciHotelowe
}

Form <|-- Home
Form <|-- TworzenieRezerwacjiForm
Form <|-- ZameldowaniaListaForm
Form <|-- WymeldowaniaListaForm
Form <|-- SzczegolyRezerwacjiForm
Form <|-- StanCzystosciForm
Form <|-- PanelPokojuForm
Form <|-- ListaPokoiForm
Form <|-- PanelAdministratora

Home ..> RezerwacjaService : inicjuje baze / wiadomosci
Home ..> PobudkaService : inicjuje baze / pobudki
Home ..> DashboardService : statystyki
Home ..> TworzenieRezerwacjiForm : otwiera
Home ..> ZameldowaniaListaForm : otwiera
Home ..> WymeldowaniaListaForm : otwiera
Home ..> StanCzystosciForm : otwiera
Home ..> PanelPokojuForm : otwiera
Home ..> ListaPokoiForm : otwiera
Home ..> PanelAdministratora : otwiera

TworzenieRezerwacjiForm ..> Rezerwacja : tworzy
TworzenieRezerwacjiForm ..> RezerwacjaService : przydziela pokoj / zapisuje

ZameldowaniaListaForm ..> RezerwacjaService : pobiera / usuwa
ZameldowaniaListaForm ..> SzczegolyRezerwacjiForm : otwiera szczegoly

WymeldowaniaListaForm ..> RezerwacjaService : pobiera wymeldowania
WymeldowaniaListaForm ..> SzczegolyRezerwacjiForm : otwiera szczegoly

SzczegolyRezerwacjiForm o-- Rezerwacja : edytuje
SzczegolyRezerwacjiForm ..> RezerwacjaService : pobiera / aktualizuje / status

StanCzystosciForm ..> RezerwacjaService : pobiera / zmienia czystosc

PanelPokojuForm ..> RezerwacjaService : sprawdza rezerwacje
PanelPokojuForm ..> Pobudka : tworzy
PanelPokojuForm ..> PobudkaService : zapisuje pobudke

PanelAdministratora ..> RezerwacjaService : dodaje wiadomosc

DashboardService ..> DashboardStats : tworzy
DashboardService ..> RezerwacjaService : liczy z rezerwacji

RezerwacjaService ..> Rezerwacja : CRUD
PobudkaService ..> Pobudka : CRUD

RezerwacjaService ..> SQLite_hotel_db : tabele Rezerwacje/Wiadomosci
PobudkaService ..> SQLite_hotel_db : tabela Pobudki
```