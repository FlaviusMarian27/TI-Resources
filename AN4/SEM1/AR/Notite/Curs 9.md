# Generalități

- serviciul de mail prezintă 2 componente de bază:
	- serverul de transport (SMTP)
	- serverul de acces (IMAP/POP3)
- mesajele se trimit de la client la server sau de la server la server prin SMTP și de la server la client prin IMAP sau POP3.
- SMTP asigură doar transport fără a stocat. El primește mesajul, îl pune într-o coadă temporară, apoi îl trimite la un server de storage.
- Transferul din coadă către storage se face prin **LMTP** (Local Mail Transfer Protocol).
- Aplicații:
	- **SMTP:** Postfix, Exim.
	- **IMAP, POP3, LMTP:** Dovecot, Courier.

![Email schema](Images/email1.png)

- **Public SMTP Server**, pe `25 tcp`.
- **IMAP, LMTP Server**, accesat prin IMAP.
- **Client Outgoing SMTP Server**, pe `465, 587 tcp`.
- Între Public SMTP și IMAP/LMTP legătura e **LMTP**. Clienții de email folosesc Outgoing SMTP (465/587) și IMAP.

---

# Protocolul SMTP

- componenta software pentru transportul datelor.
- SMTP comunică pe portul 25 TCP:
	- clinet - server nu folosește portul 25, fiind extrem de nesigur.
	- server-server folosește portul 25, fiind stict doar pentru transfer.
	- pe portul 25 nu se face autentificare.
- un server SMTP destinatar se așteapta ca mesajul să fie pentru unul dintre destinatarii lui locali, nu pentru alt server. Altfel îl respinge.
- SMTP este un protocol ASCII text, ca și http, fiind connection-oriented, text-based, client-server, format dintr-o serie de comenzi text.
- clienții se conectează la un server public, ei se conectează la un server privat de SMTP, folosind portul 465 sau 587, unde trebuie să se autentifice. Aceste servere nu răspund pentru transmiterea între servere pe portul 25.

# EHLO

- **`HELO` / `EHLO host`** = greeting din partea clientului. **Prima comandă** trimisă.
- Serverul răspunde pe mai multe linii: cod plus câte o **capabilitate** (`250-SIZE`, `250-PIPELINING`, `250-STARTTLS`, `250-ENHANCEDSTATUSCODES`, `250 8BITMIME`).
- Dacă apare **`250-STARTTLS`**, se poate începe negocierea **TLS/SSL**, cu schimb de chei și certificate, un algoritm similar cu cel de la https.


| Comandă                 | Rol                                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------ |
| **MAIL FROM:`<email>`** | expeditorul. Adresa se trece între `<...>`                                           |
| **RCPT TO:`<email>`**   | destinatarul. Între `<...>`. Se trimite **doar după MAIL FROM**                      |
| **DATA**                | corpul mesajului. Se termină cu o **linie care conține doar `.` (punct) și newline** |
| **QUIT**                | încheie comunicația, serverul **închide socket-ul**                                  |

- Răspunsul la fiecare comandă = o linie text cu **cod de răspuns** și informații despre rezultat (ex. `250 2.1.0 Ok`, `250 2.0.0 Ok: queued as 12345ABCDEF`).
- Mesajul poate avea un **header** cu: From, To, Subject, CC, BCC, Date etc.
    - Câmpurile din header sunt **interpretate de clientul de mail** (Thunderbird, Outlook), ca să afișeze mailul prietenos.
    - Header-ul se termină cu **o linie goală**.
    - Header-ul **poate lipsi**.
    - Mesajul efectiv se scrie după linia goală.
- Alte comenzi la care mai răspund serverele: **AUTH, BDAT, STARTTLS, DSN**.

# Coduri

- **1XX – Positive Preliminary Reply:** acțiunea a început, dar nu s-a terminat. Se folosește extrem de rar.
- **2XX – Success:**
    - **250** OK general;
    - **235** autentificare cu succes;
    - **221** Service closing (răspuns la QUIT).
- **3XX – Intermediate:** se cer mai multe informații. **334** folosit la autentificare.
- **4XX – Temporary failure:** o reîncercare ulterioară poate reuși.
    - **421** Service not available: serverul nu poate răspunde acum și închide conexiunea.
    - **452** Insufficient storage: nu mai e spațiu.
- **5XX – Permanent failure:** nu se poate relua în aceeași formă.
    - **500** syntax error (comandă formatată greșit);
    - **501** syntax error in command parameters (comanda e corectă, parametrii nu);
    - **503** secvență incorectă de comenzi.


# Protocolul LMTP

- Protocol **derivat din SMTP**: comunicarea dintre serverul SMTP și **componenta de stocare** din serverele IMAP/POP3.
- Similar cu SMTP, cu **unele comenzi modificate**. Cea diferită: **`LHLO`** în loc de HELO/EHLO. Motiv: identificarea și diferențierea serverelor SMTP de cele LMTP.
- Serverul SMTP se conectează prin LMTP la storage, ca să trimită mesajele din coada de așteptare.
- Serverul LMTP e **subordonat IMAP/POP3** și gestionează **utilizatorii și căsuțele poștale**.
	- Verifică dacă destinatarul e un utilizator local cunoscut, altfel **respinge**.
	- Dacă e valid, mesajul se stochează într-un **arbore de directoare** în căsuța privată. **Fiecare mesaj = un fișier distinct**, de obicei **necriptat**, exact cum l-a primit SMTP-ul.
- **Nu** se configurează pe porturile SMTP/SMTPS (**25, 465, 587**). Se configurează fie prin **UNIX socket** (dacă e pe aceeași mașină cu SMTP-ul public), fie pe **alt port**, ca să nu creeze confuzie.
- Trebuie **bine protejat și accesibil strict doar de serverul SMTP**.

![LMTP](Images/LMTP.png)


# IMAP Server

- **IMAP** (Internet Message Access Protocol): protocol aplicație (OSI 7), standardizat **RFC 9051**, acces **de la distanță** la căsuța poștală.
- Transport **TCP, portul 143**, protocol **ASCII text** ca SMTP/LMTP. Structură similară cu SMTP, dar **altă sintaxă**.
- Clientul de mail (Thunderbird, Outlook, Apple Mail, Canary Mail, eM Client) se conectează la căsuță. Căsuța de pe server e **sincronizată complet** cu clientul.
    - Se pot configura **mai mulți clienți în paralel**, pe dispozitive diferite, mereu sincronizați cu serverul.
    - **POP3** doar **descarcă** mesajele și le **șterge** de pe server. E un protocol **învechit**.
- Poate fi transportat prin **SSL/TLS** (negociere de chei și verificare de identitate ca la https). Varianta securizată = **IMAPS, portul 993 TCP**.
  
  ---
  # Arhitectura exemplu (slide 116–118)

**Schema slide 116:**

- **Outgoing SMTPS** (Internet 465/587) → **LDAP Server + Database Server** (user management and authentication).
- **Incoming SMTP** (Internet 25) → **LMTP** → **LMTP Server**.
- **IMAPS Server** (Internet 993).
- **Web server / Webmail** (Internet https 443), conectat la IMAPS pe 993.
- **Storage Server** legat de LMTP Server și de IMAPS Server.

**Incoming SMTP server (publicul)** – slide 117:

- Ascultă **doar pe 25**, doar pentru a **recepționa** mesaje din Internet.
- Trimite mesajul mai departe la **LMTP**.
- Verifică dacă destinatarul e într-un **domeniu DNS pentru care asigură poșta**, altfel respinge.
- **Nu permite redirecționarea** către alte servere SMTP, **nu funcționează ca relay**.
- **Nu necesită autentificare**, dar servește **doar domeniile configurate**.
- În Internet comunică **doar pe 25**.

**Outgoing SMTP server:**

- Folosit **doar pentru a trimite** mesaje către alte servere. Mesajul îl primește **de la un client de email**.
- Necesită **autentificare**: permite trimiterea doar utilizatorilor înregistrați și autentificați.
- **Nu face el autentificarea și verificarea utilizatorilor**: folosește servicii externe (**baze de date, LDAP, Radius**).
- Comunică de obicei **securizat SSL/TLS**, cu **certificate** pentru identitatea serverului (ca la https).
- Trimite doar pentru domeniile configurate, **nu face relay**.
- În Internet comunică **doar pe 465/587**.
- Asigură comunicarea cu clienții de mail pentru **trimitere**.

**Server IMAP (public)** – slide 118:

- Acces la căsuță prin clienți de email.
- Folosește **același backend de autentificare ca Outgoing SMTPS**.
- Pe baza identificării utilizatorului alege căsuța de sincronizat.
- Se poate necriptat, dar **nu se recomandă**. Se recomandă **criptat SSL/TLS cu certificate, pe 993**.
- Are acces în rețeaua locală la **LMTP, storage și backend-ul de autentificare**.

**Server WEB (webmail):**

- Client de mail ca **aplicație web**: Roundcube, Squirrelmail, Horde.
- Utilizatorul accesează căsuța din web, **fără instalare sau configurare** pe dispozitiv.
- Folosește **IMAPS public** pentru vizualizare și **Outgoing SMTPS** pentru trimitere.
- Fiind sensibilă, se folosește **https cu certificate semnate**.


---

## Securizarea unui sistem de mail (slide 119–121)

**Ce se expune pe Internet (doar astea):**

- Public mail server: **25 TCP**.
- Outgoing mail server: **465/587 TCP**, SSL/TLS cu certificate valide și semnate.
- IMAP server: **993 TCP**, SSL/TLS cu certificate valide și semnate.
- Public web server: **443**, https cu certificate valide și semnate.
- **Restul componentelor nu se expun sub nicio formă.**

**Firewall-uri:**

- Backend-ul de **autentificare**: accesibil doar pentru **LMTP, IMAP, SMTPS**, pe porturile necesare.
- Backend-ul de **storage**: accesibil doar pentru **IMAP și LMTP**.
- **Niciun serviciu de management** în exterior (SSH, telnet, pagini web de administrare etc.).

**Setări elementare pentru public mail server:**

- **Fără relay**.
- Respinge toate **domeniile pe care nu le implementează**.
- Verifică **listele de spam** (rbl, spamhaus zen, spamcop).
- Folosește **antispam și antivirus** (ex. amavis).
- Face **reverse DNS** și verifică dacă IP-ul care s-a conectat aparține domeniului din adresa sursă.
- Verifică **TXT și SPF** ale serverului care trimite.
- Încearcă verificarea semnăturilor **OpenDKIM**.

**DKIM – DomainKeys Identified Mail (slide 120):**

- Adaugă o **semnătură criptografică** mesajului **înainte de trimitere**, ca să detecteze **alterări** între transmițător și receptor.
- Semnătura se calculează din **header + conținut** și e criptată cu o **cheie privată** din server.
- Se pune în header, în câmpul **`DKIM-Signature`**.
- Receptorul extrage câmpul și **decriptează semnătura cu cheia publică** a domeniului, ca să verifice că mailul nu a fost alterat.
- **Cheia publică** e într-un **record DNS TXT**: `mail._domainkey.example.com`.

**SPF – Sender Policy Framework (slide 121):**

- Sistem **antispoofing**: autorizează serverele care au dreptul să trimită pentru un domeniu.
- Sintaxă: `v=spf1 mx a <source1> <source2> ~all`
- Exemplu: `v=spf1 mx a ip4:10.10.10.1 ip4:10.10.10.2 ~all` (sursele sunt adrese IPv4/IPv6).
- Se pune în DNS ca **TXT și SPF**. Tipul **SPF e depreciat**, se cere TXT, dar **se păstrează ambele**, pentru că servere vechi pot căuta încă SPF.
- Cum funcționează: receptorul verifică recordul pentru domeniul expeditorului. Dacă IP-ul serverului care a trimis e în record, serverul e autorizat. Altfel, receptorul îl **poate respinge**.


---

## Setări DNS – recordul MX (slide 122–123)

- **MX** = un server de mail de **incoming (receptor)**, identificat printr-un **nume de host existent**, autorizat să **recepționeze** mesaje pentru domeniu.
- Se pot defini **oricâte** MX cu **priorități diferite**.
- Exemplu: `@ IN MX 10 mx1.example.com.` (`10` = prioritatea).
- Necesar ca un server **expeditor** să afle **ce server trebuie contactat** pentru domeniul destinatarului.
    - Exemplu: de la `mail@example1.com` la `mail@example2.com`. Serverul transmițător caută în DNS **toate MX pentru example2.com**, formează o listă, apoi **contactează unul** dintre servere.
- **Sistemul de mail nu poate funcționa fără acest record.**
- Tutorial pentru o arhitectură minimală: `https://workaround.org/ispmail-trixie/`.