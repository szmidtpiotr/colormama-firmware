# Colormama: firmware szyldu

Gotowe pliki dla podświetlanego szyldu Colormama (sterownik Gledopto GL-C-017WL-D).
Kodu źródłowego tu nie ma.

Szyld sam sprawdza to repozytorium i wgrywa nowe wersje. Przyjmuje tylko pliki
z prawidłowym podpisem. Ręcznie: pobierz plik `.bin` z zakładki Releases i wgraj go
w panelu szyldu, pod adresem `/update`.

- `szyld/latest.txt`: opis i podpis najnowszej wersji
- `szyld/<wersja>/firmware.bin`: program
- `szyld-proba/`: wersja do prób na stole, tylko litery O i A

Folderów i plików nie zmieniaj ręcznie, bo szyld odrzuci wydanie.
