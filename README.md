# Auto flask (PoE2) – wydania wtyczki

To repo zawiera tylko **wydania** (Releases) wtyczki AutoFlask do GameHelper2.
Program `AutoFlask.exe` przy każdym uruchomieniu sprawdza najnowsze wydanie i sam pobiera nowszą wtyczkę.
Nic tu nie trzeba pobierać ręcznie.

Każde wydanie ma dwa pliki:
- `AutoFlask.dll` – wtyczka,
- `autoflask.txt` – wersja, suma SHA-256 (program sprawdza ją przed podmianą) i wersja GameHelper, dla której wtyczka jest zbudowana.

**Uwaga:** program czyta pamięć gry i naciska klawisze flasek. To łamie regulamin GGG i grozi banem konta.
