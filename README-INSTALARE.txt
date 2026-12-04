DUSTER OBD MONITOR — versiunea 0.1.0

CE ESTE
Aplicație web instalabilă (PWA), optimizată pentru Android, cu:
- citire BLE pentru PID-uri OBD-II standard: RPM, viteză, temperatură lichid răcire, sarcină calculată;
- citire coduri DTC Mode 03 și ștergere Mode 04 (cu confirmare);
- import și analiză CSV exportat din Car Scanner;
- date locale, fără cont și fără server de date.

LIMITĂRI IMPORTANTE
- Nu este APK Android nativ.
- Conectarea live cere Chrome Android și publicare prin HTTPS (Web Bluetooth nu funcționează dintr-un fișier local/file://).
- Compatibilitatea BLE depinde de serviciul/caracteristicile adaptorului. Unele adaptoare ELM327 BLE folosesc UUID-uri proprietare și pot necesita adaptare.
- PID-urile Renault/Dacia extinse (funingine DPF, presiune diferențială, regenerare, SCR/NOx, EGR, temperaturi turbo) NU sunt mapate încă la comenzi ECU verificate. Sunt analizabile din CSV.
- Nu am confirmat compatibilitatea fizică a adaptorului doar din fișierul .brc.
- Aplicația nu comandă regenerări și nu oferă verdicte mecanice automate.

INSTALARE PE TELEFON
1. Publică întregul conținut al folderului pe un site HTTPS (de exemplu GitHub Pages).
2. Deschide adresa HTTPS în Google Chrome pe Android.
3. Meniu ⋮ > Adaugă la ecranul de pornire / Instalează aplicația.
4. Deschide aplicația instalată.
5. Apasă „Conectare adaptor BLE”, selectează adaptorul OBD și acordă permisiunea.
6. Pentru analiza înregistrării: Car Scanner > export CSV > selectează fișierul prin „Analizează CSV”.

STRUCTURA
index.html — aplicația
manifest.webmanifest — metadate PWA
sw.js — cache offline

Pentru a transforma proiectul într-un APK nativ și pentru a adăuga PID-urile Renault extinse trebuie făcută o etapă de build/test pe Android și validată comanda de acces la ECU. Acest mediu nu are Android SDK/Gradle instalat, deci nu pot pretinde că am produs un APK compilat.
