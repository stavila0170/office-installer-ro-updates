# Office Installer RO 1.2.8

[Descarcă Office Installer RO 1.2.8 pentru Windows 10 și 11](https://raw.githubusercontent.com/stavila0170/office-installer-ro-updates/main/packages/OfficeInstallerRO-1.2.8.exe)

Alege ediția Microsoft 365 sau Office, arhitectura, limbile și aplicațiile. Pentru activare ai nevoie de o licență compatibilă. Butonul **Activează** oferă opțiunile disponibile pentru licența ta.

În 1.2.8, deschide **La distanță** și scrie numărul, numele sau ID-ul calculatorului în câmpul din stânga listei. Sugestiile apar sub câmp. Alege cu un clic sau cu ↑, ↓ și Enter. Alegerea unei sugestii online pornește automat verificarea inventarului. Tastarea filtrează lista, chiar și atunci când rămâne un singur rezultat. Folosește **Verifică stația** pentru o nouă citire sau după alegerea directă din lista derulantă. Apasă **×** sau Esc pentru a goli căutarea. Stațiile online au fundal verde deschis, iar cele offline au fundal gri.

Dacă agentul rămâne ocupat, apasă **Repornește agentul Mesh** și confirmă stația. Sesiunile și comenzile active pot fi întrerupte. Calculatorul rămâne pornit. Ai nevoie de drepturi de consolă. După acceptare, aplicația așteaptă reconectarea și citește automat inventarul aceleiași stații, cu o limită de 90 de secunde. Repornirea nu se repetă automat.

## Administrare pe Windows x64

**Pe acest PC** apasă **ONLYOFFICE**. Aplicația verifică instalările pentru întregul calculator. Poți instala ONLYOFFICE Desktop Editors sau actualiza o instalare existentă. Pachetul stabil x64 este descărcat de pe [GitHub ONLYOFFICE](https://github.com/ONLYOFFICE/DesktopEditors/releases/latest). Aplicația verifică amprenta SHA-256 și semnătura Ascensio System SIA. Închide editorii și salvează documentele înaintea operației.

**La distanță** folosește un portal MeshCentral de încredere și o stație administrată cu agent Windows online, PowerShell 5.1 x64 și drept de **Run Commands** cu răspuns. Nu este necesar kitul de imprimante.

1. Pentru Microsoft Office alege în fereastra principală ediția, arhitectura, limbile și aplicațiile. Lasă debifate opțiunile de dezinstalare.
2. Apasă **La distanță…**. Dacă ai un portal salvat în PRINT Control în același cont Windows, aplicația încearcă o singură dată să se conecteze la ultimul portal și încarcă lista calculatoarelor. În PRINT Control trebuie să fi ales **Reține utilizatorul și parola pentru acest portal**. Dacă este necesar un cod 2FA, introdu-l și apasă **Conectează**. Pentru alt portal, alege-l din listă și apasă **Conectează**. Pentru autentificare manuală debifează **Folosește contul salvat în PRINT Control**.
3. Alege un calculator online și apasă **Verifică stația**. Compară numele Windows cu stația dorită.
4. Alege **Instalează Microsoft Office** sau o acțiune ONLYOFFICE. Verifică din nou calculatorul în confirmare. Stația are nevoie de Internet pentru descărcări. Instalarea prin Mesh nu transferă pachetul din cache-ul operatorului.
5. Așteaptă confirmarea. Dacă se întrerupe conexiunea, operația poate continua. Reconectează-te și verifică inventarul înainte de a repeta.

**Dezinstalează** folosește dezinstalatorul înregistrat pentru ONLYOFFICE. Sunt acceptate instalările MSI recunoscute și instalarea standard Inno din Program Files. Edițiile portabile, instalările individuale și căile personalizate pot necesita intervenție locală.

**Ștergere completă** elimină în plus folderul `AppData\Local\ONLYOFFICE\DesktopEditors` din profilurile Windows standard detectate pe stația selectată. Include setări, cache și copii de recuperare. Salvează datele tuturor utilizatorilor înainte de confirmare. Operația se oprește dacă găsește legături în acest arbore. [Instrucțiunile producătorului](https://helpcenter.onlyoffice.com/desktop/installation/windows-version/desktop-install-windows) descriu datele care pot fi pierdute.

Pentru prima utilizare, verifică o stație de test. Conexiunea Mesh și instalările au fost simulate în teste.

## Instalare pe mai multe calculatoare

1. Pe primul PC, apasă **Descarcă local…** și alege unde să salvezi pachetul. Așteaptă mesajul „Gata”.
2. Copiază pe fiecare PC executabilul și întregul folder creat de aplicație, păstrându-i numele. Pune-le unul lângă celălalt.
3. Alege aceeași ediție, aceeași arhitectură și limbile descărcate. Apasă **Instalare rapidă**. Aplicația caută automat pachetul lângă executabil. Pentru altă locație, folosește **Sursă locală…**.

Din versiunea 1.1.6, aplicația poate recunoaște fișierele Office și prin descriptorii Microsoft dacă lipsesc metadatele aplicației. Dacă pachetul este incomplet, consultă jurnalul pentru a vedea ce lipsește. Pachetul de actualizare al aplicației nu include fișierele Office.

## Actualizări

În **Actualizări…** poți verifica imediat sau dezactiva verificarea automată. În mod implicit, verificarea se face la pornire dacă au trecut 24 de ore și apoi la fiecare 24 de ore cât timp aplicația este deschisă. Pentru versiunile 1.0.x, descarcă manual executabilul de mai sus.

Aplicația verifică SHA-256, numele și versiunea executabilului. Actualizarea cere confirmare și păstrează o copie a executabilului anterior. Executabilele nu sunt semnate cu un certificat de editor.

SHA-256 pentru 1.2.8 `791e70371c5ff767e0205071cd8edb6b80ec8b2336cbad21ac34185cf75c8ff9`

[Catalogul de actualizări](updates.json) · [Pachete publicate](packages/)
