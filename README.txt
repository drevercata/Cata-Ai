CATA AI — prototip PWA
======================

Acesta este un prototip instalabil al interfeței Cătă AI.

IMPORTANT:
- Nu este încă legat de calculator.
- Nu execută comenzi Windows/FiveM.
- Recunoașterea vocală folosește Web Speech API dacă browserul o suportă.
  Pe iPhone/Safari suportul poate varia. Dacă nu funcționează, va trebui
  adăugat un serviciu speech-to-text compatibil.
- Răspunsurile vocale folosesc vocea română disponibilă în iOS, dacă există.
- Pentru instalare ca PWA, fișierele trebuie publicate pe un site HTTPS.

Instalare:
1. Publică toate fișierele din acest folder pe un hosting HTTPS.
2. Deschide adresa site-ului în Safari pe iPhone.
3. Apasă Share -> Add to Home Screen (Adaugă la ecranul principal).
4. Deschide pictograma Cătă AI.

Următoarea etapă tehnică:
- backend securizat cu autentificare;
- agent Windows care primește doar comenzi autorizate;
- asociere Tailscale/RustDesk;
- verificare stare PC și confirmări pentru acțiuni sensibile.
Nu expune chei API, parole sau porturi de control direct în codul public.
