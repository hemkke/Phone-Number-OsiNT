# Phone-Number-OsiNT
📱 PhoneInfoga – OSINT pentru numere de telefon
PhoneInfoga este unul dintre cele mai avansate instrumente open-source pentru recunoașterea informațiilor despre numere de telefon.
Este folosit în domeniul OSINT (Open Source Intelligence) pentru a colecta și analiza date publice despre un număr, fără a apela direct operatorii de telefonie.
🔹 Ce poate face PhoneInfoga:
Verifică formatul, țara și tipul de număr (fix, mobil, VoIP etc.).
Caută informații publice prin motoare de căutare și resurse OSINT.
Identifică posibile scurgeri de date asociate numărului.
Integrare cu servicii terțe pentru căutări avansate.
🔹 Caracteristici:
100% open-source, scris în Go și Python.
Compatibil cu Linux, macOS și Windows.
Ușor de instalat și utilizat din terminal sau prin Docker.
Nu necesită API-uri plătite pentru funcțiile de bază.
🔹 Utilizare responsabilă
Acest proiect este destinat doar scopurilor educaționale și de securitate.
Nu utiliza PhoneInfoga pentru hărțuire, acces neautorizat sau activități ilegale.

1. Instalăm PhoneInfoga
```bash
docker pull sundowndev/phoneinfoga:latest
```

2. Rulăm
```bash
docker run -it sundowndev/phoneinfoga scan -n
```
După -n adăugăm nr. de telefon!

3.Facem un site-web
```bash
docker run -it -p 8080:8080 sundowndev/phoneinfoga serve -p 8080
```

