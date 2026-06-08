# WSTĘPNY DIAGRAM KLAS

```mermaid
classDiagram
    %% Modele
    class Rezerwacja {
        +int Id
        +String Imie
        +String Nazwisko
        +int Pokoj
        +DateTime DataOd
        +DateTime DataDo
        +String StanCzystosci
        +String StatusRezerwacji
        +String TypDokumentu
        +String NrDokumentu
        +String MetodaPlatnosci
        +double Kwota
    }

    class Pobudka {
        +String Imie
        +String Nazwisko
        +int Pokoj
        +DateTime Data
        +String Godzina
    }

    class DashboardStats {
        +int liczbaZameldowan
        +int liczbaWymeldowan
        +int liczbaGosci
        +int liczbaWolnychPokoi
    }

    %% Serwisy
    class RezerwacjaService {
        +InitializeBase()
        +Dodaj(Rezerwacja r)
        +Usun(int id)
        +Aktualizuj(Rezerwacja r)
        +PobierzWszystkie()
        +PobierzWymeldowaniaNaDzien(DateTime data)
        +ZnajdzWolnyPokojZTypu()
        +AktualizujStanCzystosci()
    }

    class PobudkaService {
        +InitializeBase()
        +Dodaj(Pobudka p)
        +PobierzWszystkie()
    }

    class DashboardService {
        +PobierzStatystyki(DateTime data)
    }

    %% Relacje
    RezerwacjaService ..> Rezerwacja : Zarządza
    PobudkaService ..> Pobudka : Zarządza
    DashboardService ..> DashboardStats : Tworzy
    DashboardService ..> RezerwacjaService : Pobiera dane z

    %% Formularze
    class Home
    class TworzenieRezerwacjiForm
    class SzczegolyRezerwacjiForm
    class ZameldowaniaListaForm
    class WymeldowaniaListaForm
    class StanCzystosciForm

    %% Relacje Formularzy
    Home --> DashboardService
    Home --> PobudkaService
    Home --> RezerwacjaService
    TworzenieRezerwacjiForm --> RezerwacjaService
    ZameldowaniaListaForm --> RezerwacjaService
    WymeldowaniaListaForm --> RezerwacjaService
    SzczegolyRezerwacjiForm --> RezerwacjaService
    StanCzystosciForm --> RezerwacjaService