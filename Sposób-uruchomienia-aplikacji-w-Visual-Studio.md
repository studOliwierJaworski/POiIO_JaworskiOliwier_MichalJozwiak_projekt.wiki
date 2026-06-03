
### Ręczne pobieranie SQLite jest wymuszone przez problemy z kompatybilnością pomiędzy Visual Studio CLI i biblioteką w nim zawartą SQLite.

### Po pobraniu plików projektu z gałęzi master należy:

### Krok 1:
Zastosowanie 2 plików .dll z biblioteki SQL zawartych w gałęzi master (zalecane).

Można również ręczne pobranie paczki z NuGet.org nuget.org/packages/Stub.System.Data.SQLite.Core.NetFramework -> pobieramy plik nupkg z zakładki About po prawej stronie.

## Krok 2:
W przypadku pobierania ze strony -> zmieniamy format nupkg pliku na zip oraz wypakowywujemy plik zip do folderu projektu.

## Krok 3:
Jeżeli korzystamy z 2 plików SQL pobranych razem z projektem wystarczy:

W Visual Studio usunąć odwołanie do pliku SQL a następnie dodać ręcznie odwołanie do pliku System.Data.SQLite.dll w naszym folderze.
Plik SQLite.Interop.dll przenieść do folderu, w którym Visual Studio generuje plik .exe - w naszym przypadku x64\Debug\

W przypadku ręcznego pobierania biblioteki ze strony:

Wchodzimy w wypakowanym folderze do: lib -> net46
Szukamy pliku System.Data.SQLite.dll
Visual Studio ➔ Eksplorator rozwiązań ➔ Odwołania ➔ Dodaj odwołanie ➔ Przeglądaj i wskazujemy ten plik 

Następnie wchodzimy do: build ➔ net46 ➔ x64
szukamy pliku SQLite.Interop.dll
kopiujemy ten plik i wklejamy go do folderu, w którym Visual Studio generuje plik .exe - w naszym przypadku x64\Debug\

