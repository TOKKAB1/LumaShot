# Actualizări LumaShot

Versiunea sursei este **5.1.4**. Installerul și notele pentru utilizatori sunt publicate în [GitHub Releases](https://github.com/TOKKAB1/LumaShot/releases).

## Repository și verificarea actualizărilor

LumaShot.py conține APP_VERSION și adresa publică TOKKAB1/LumaShot.
Aplicația citește API-ul GitHub Releases. Nu este necesar un update.json,
latest.json sau alt manifest. Acest ghid nu este un manifest.
Verificarea se face la cerere sau la pornire dacă utilizatorul o activează;
verificarea automată este inițial oprită.

## Publicarea unei versiuni noi, când alegi să o distribui

1. Schimbă APP_VERSION o singură dată în LumaShot.py și actualizează sursele.
2. Rulează BUILD_LUMASHOT.bat pentru noul EXE, apoi construiește installerul
   cu proiectul Inno Setup separat. Versiunea installerului trebuie să fie
   identică cu cea a aplicației. Păstrează AppId pentru actualizări.
3. Creează un Release pe commitul sursei, cu tagul **vX.Y.Z**. Pentru această versiune, tagul este **v5.1.4**.
4. Atașează **LumaShot-Setup-X.Y.Z-Windows-x64.exe** sau un ZIP cu același nume de bază care conține acel installer. Atașează separat executabilul portabil, dacă îl distribui.
5. Scrie notele pentru utilizatori în descrierea Release-ului. Ele sunt afișate și în dialogul de actualizare. Asigură-te că GitHub a terminat încărcarea installerului, apoi publică Release-ul stabil ca Latest.

O versiune instalată detectează doar o versiune strict mai mare.

## Cum descarcă aplicația

- Se ia cel mai recent Release stabil din TOKKAB1/LumaShot.
- Pentru taguri complete vX.Y.Z, versiunea din numele installerului trebuie
  să corespundă. Tagurile vechi scurte v4/v5 sunt interpretate folosind
  versiunea reală din numele installerului.
- GitHub furnizează suma SHA-256; aplicația verifică descărcarea înainte
  de folosirea installerului. Nu ai nevoie de un fișier SHA separat.
- Descărcarea și pornirea installerului interactiv se fac numai la alegerea
  utilizatorului, după încheierea capturilor și filmărilor/ciornelor.
- Capturile, textul OCR și setările personale nu sunt trimise la GitHub.
- Se actualizează aplicația Windows instalată. Fișierul Python nu este
  rescris automat; sursa Python se descarcă separat.

Versiunile vechi fără updater necesită prima instalare manuală a v5.
