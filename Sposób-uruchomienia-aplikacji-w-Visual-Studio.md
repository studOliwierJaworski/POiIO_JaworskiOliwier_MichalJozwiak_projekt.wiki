
### Ręczne pobieranie SQLite jest wymuszone przez problemy z kompatybilnością pomiędzy Visual Studio CLI i biblioteką w nim zawartą SQLite.

### Po pobraniu plików projektu z gałęzi master należy:

### Krok 1:
Zastosowanie 2 plików SQL zawartych w gałęzi master (zalecane)
Można również ręczne pobranie paczki z NuGet.org nuget.org/packages/Stub.System.Data.SQLite.Core.NetFramework -> pobieramy plik nupkg z about po prawej stronie

## Krok 2:
W przypadku pobierania ze strony ➔ zmieniamy format nupkg pliku na zip oraz wypakowywujemy plik zip do folderu projektu

## Krok 3:
Wyciągnięcie odpowiednich plików

wchodzimy w wypakowanym folderze do: lib ➔ net46
szukamy pliku System.Data.SQLite.dll
Visual Studio ➔ Eksplorator rozwiązań ➔ Odwołania ➔ Dodaj odwołanie ➔ Przeglądaj i wskazujemy ten plik 2. Plik tłumaczący Interop:
wchodzimy do: build ➔ net46 ➔ x64
szukamy plik SQLite.Interop.dll.
kopiujemy ten plik i wklejamy go do folderu, w którym Visual Studio generuje plik .exe - x64\Debug\