More direct transfers over IPv6 and home routers, sleep prevention while a transfer runs, Fedora 44 packages, and faster cancellation and recovery. **Beta:** the code has not been reviewed independently yet.

The protocol is unchanged (v0), so this release works with every earlier release. The `totaldrop` command is now 0.2.0-beta.6.

## Install

| Distribution | File | Command |
| --- | --- | --- |
| Arch, Omarchy, Manjaro, EndeavourOS | `totaldrop-0.3.0_beta.7-1-x86_64.pkg.tar.zst` | `sudo pacman -U ./totaldrop-0.3.0_beta.7-1-x86_64.pkg.tar.zst` |
| Debian 13+, Ubuntu 25.04+ (x86-64) | `totaldrop_0.3.0.beta.7-1_amd64.deb` | `sudo apt install ./totaldrop_0.3.0.beta.7-1_amd64.deb` |
| Debian 13+, Ubuntu 25.04+ (ARM64) | `totaldrop_0.3.0.beta.7-1_arm64.deb` | `sudo apt install ./totaldrop_0.3.0.beta.7-1_arm64.deb` |
| Fedora 44+ (x86-64) | `totaldrop-0.3.0.beta.7-1.fc44.x86_64.rpm` | `sudo dnf install ./totaldrop-0.3.0.beta.7-1.fc44.x86_64.rpm` |
| Fedora 44+ (ARM64) | `totaldrop-0.3.0.beta.7-1.fc44.aarch64.rpm` | `sudo dnf install ./totaldrop-0.3.0.beta.7-1.fc44.aarch64.rpm` |
| Any distribution with Flatpak (x86-64) | `totaldrop-0.3.0-beta.7-x86_64.flatpak` | `flatpak install --user ./totaldrop-0.3.0-beta.7-x86_64.flatpak` |
| Any distribution with Flatpak (ARM64) | `totaldrop-0.3.0-beta.7-aarch64.flatpak` | `flatpak install --user ./totaldrop-0.3.0-beta.7-aarch64.flatpak` |

Check the download first: `sha256sum -c SHA256SUMS --ignore-missing`. Each package was built in CI from this tag and carries signed build provenance. Check it with `gh attestation verify <file> --repo totaldrop-app/totaldrop`, or without GitHub's API with `--bundle totaldrop-linux-0.3.0-beta.7.sigstore.json`. The Arch, Debian and Fedora packages install the desktop app (`totaldrop-desktop`) and the `totaldrop` command, which is now 0.2.0-beta.6. The Flatpak takes the KDE runtime from Flathub.

## Changes

- **Direct connections.** Where both devices have IPv6, transfers also try a direct IPv6 path without exposing addresses built from your network card's hardware address. During a transfer, TotalDrop asks routers that offer PCP, NAT-PMP or UPnP for a two-minute port, renews it while running and closes it on finish or exit (never in privacy mode).
- **Stay awake during transfers.** While a send or receive is under way, TotalDrop asks the system not to suspend on idle, while still letting the screen dim and lock. It uses systemd-logind in system packages and the desktop portal in Flatpak.
- **Faster stop and recovery.** Stopping a transfer or closing the window notifies the other device and releases mapped router ports within moments; when a direct connection returns after falling back to the relay, the transfer picks up right away instead of stalling.
- **Linux, Flatpak and Fedora 44.** Fedora packages now target Fedora 44. Flatpak CLI saves received files into ~/Downloads/TotalDrop instead of a temporary sandbox folder. Screen readers such as Orca announce every transfer step, Enter opens focused cards on KDE Plasma, Open folder handles #, ? and % in paths, and receiving checks free disk space first.
- **Security.** Devices no longer dial broadcast or multicast peer addresses, the relay and rendezvous servers refuse browser WebSockets and rate-limit abusive connections, and the transitive url crate is updated to 2.5.9 (RUSTSEC-2026-0592).

Full history: [CHANGELOG.md](https://github.com/totaldrop-app/totaldrop/blob/main/CHANGELOG.md).

---

**Türkçe:** IPv6 ve ev yönlendiricileri üzerinden daha çok doğrudan aktarım, aktarım sırasında uykuya geçmeyi engelleme, Fedora 44 paketleri ve daha hızlı iptal ile toparlanma.

- **Doğrudan bağlantılar.** İki cihazda da IPv6 varsa aktarım doğrudan IPv6 yolunu da dener ve ağ kartının donanım adresinden türetilen adresleri karşıya göstermez. Aktarım sırasında PCP, NAT-PMP ya da UPnP destekleyen ev yönlendiricilerinden iki dakikalık geçici bir kapı ister, aktarım sürerken yeniler ve bitince ya da çıkarken kapatır (gizlilik kipinde istemez).
- **Aktarım sırasında uyanık kalma.** Gönderme ya da alma sürerken TotalDrop sistemden boşta uykuya geçmemesini ister; ekran yine de kararabilir ve kilitlenebilir. Sistem paketlerinde systemd-logind, Flatpak'te masaüstü portalı kullanılır.
- **Daha hızlı durdurma ve toparlanma.** Bir aktarımı durdurmak ya da pencereyi kapatmak karşı cihaza hemen haber verir ve açılan yönlendirici kapılarını saniyeler içinde kapatır; aktarma sunucusuna düşen doğrudan bağlantı geri döndüğünde aktarım beklemeden kaldığı yerden hızlanır.
- **Linux, Flatpak ve Fedora 44.** Fedora paketleri artık Fedora 44 için derleniyor. Flatpak komut satırı gelen dosyaları geçici korumalı klasör yerine ~/Downloads/TotalDrop klasörüne kaydediyor. Orca gibi ekran okuyucular her aktarım adımını okuyor, KDE Plasma'da Enter tuşu odaklanan kartları açıyor, Klasörü aç adında #, ? ve % bulunan yollarda düzgün çalışıyor ve alım öncesi boş disk alanı denetleniyor.
- **Güvenlik.** Cihazlar artık karşı taraftan gelen yayın ya da çoklu yayın adreslerine bağlanmıyor, aktarma ve buluşma sunucuları tarayıcı WebSocket bağlantılarını reddedip kötüye kullanıma hız sınırı uyguluyor ve dolaylı url bağımlılığı 2.5.9 sürümüne güncellendi (RUSTSEC-2026-0592).

Protokol değişmedi (v0); bu sürüm önceki tüm sürümlerle birlikte çalışır. `totaldrop` komutu 0.2.0-beta.6 oldu.

**Other languages.** These translations are drafts that native speakers have not checked yet; English and Turkish are the reference.

<details lang="de">
<summary>Deutsch</summary>

Mehr direkte Übertragungen über IPv6 und Heimrouter, Ruhezustandsperre während laufender Übertragungen, Fedora-44-Pakete sowie schnelleres Abbrechen und Wiederaufnehmen.

- **Direkte Verbindungen:** Wenn beide Geräte IPv6 haben, versuchen Übertragungen auch einen direkten IPv6-Weg, ohne Adressen aus der Hardware-Adresse Ihrer Netzwerkkarte preiszugeben. Während einer Übertragung bittet TotalDrop Router mit PCP, NAT-PMP oder UPnP um einen zweiminütigen Port, verlängert ihn laufend und schließt ihn am Ende oder beim Beenden (nie im Datenschutzmodus).
- **Wach bleiben während Übertragungen:** Während ein Senden oder Empfangen läuft, bittet TotalDrop das System, nicht bei Inaktivität in den Ruhezustand zu gehen; der Bildschirm kann sich weiterhin abdunkeln und sperren. Systempakete nutzen systemd-logind, Flatpak das Desktop-Portal.
- **Schnelleres Stoppen und Erholen:** Beim Stoppen einer Übertragung oder Schließen des Fensters wird das andere Gerät sofort informiert und geöffnete Router-Ports werden rasch geschlossen; kehrt eine direkte Verbindung nach einem Relay-Fallback zurück, nimmt die Übertragung sofort wieder Fahrt auf.
- **Linux, Flatpak und Fedora 44:** Fedora-Pakete zielen nun auf Fedora 44. Die Flatpak-Kommandozeile speichert empfangene Dateien in ~/Downloads/TotalDrop statt in einem temporären Sandbox-Ordner. Bildschirmleser wie Orca lesen jeden Schritt vor, Enter öffnet fokussierte Karten unter KDE Plasma, Ordner öffnen kommt mit #, ? und % zurecht, und vor dem Empfang wird der freie Speicherplatz geprüft.
- **Sicherheit:** Geräte wählen keine Broadcast- oder Multicast-Adressen der Gegenseite mehr an, Relay- und Rendezvous-Server weisen Browser-WebSockets ab und begrenzen Missbrauch, und die transitive url-Abhängigkeit wurde auf 2.5.9 aktualisiert (RUSTSEC-2026-0592).

Das Protokoll ist unverändert (v0); diese Version arbeitet mit allen früheren Versionen zusammen. Der Befehl `totaldrop` ist jetzt 0.2.0-beta.6.

</details>

<details lang="fr">
<summary>Français</summary>

Plus de transferts directs via IPv6 et les routeurs domestiques, maintien de l'éveil pendant les transferts, paquets Fedora 44 et annulation comme reprise plus rapides.

- **Connexions directes:** Lorsque les deux appareils disposent d'IPv6, les transferts essaient aussi un chemin IPv6 direct sans exposer les adresses dérivées de l'adresse matérielle de la carte réseau. Pendant un transfert, TotalDrop demande aux routeurs compatibles PCP, NAT-PMP ou UPnP un port temporaire de deux minutes, le renouvelle en cours de route et le ferme à la fin ou à la fermeture (jamais en mode confidentialité).
- **Rester éveillé pendant les transferts:** Pendant un envoi ou une réception, TotalDrop demande au système de ne pas se mettre en veille, tout en laissant l'écran s'assombrir et se verrouiller. Il utilise systemd-logind dans les paquets système et le portail de bureau dans Flatpak.
- **Arrêt et reprise plus rapides:** Arrêter un transfert ou fermer la fenêtre avertit aussitôt l'autre appareil et libère rapidement les ports ouverts sur le routeur ; lorsqu'une connexion directe revient après un passage par le relais, le transfert repart immédiatement.
- **Linux, Flatpak et Fedora 44:** Les paquets Fedora ciblent désormais Fedora 44. La ligne de commande Flatpak enregistre les fichiers reçus dans ~/Downloads/TotalDrop au lieu d'un dossier temporaire du bac à sable. Les lecteurs d'écran comme Orca annoncent chaque étape, Entrée ouvre les cartes focalisées sous KDE Plasma, Ouvrir le dossier gère #, ? et % dans les chemins et l'espace disque libre est vérifié avant réception.
- **Sécurité:** Les appareils n'appellent plus les adresses de diffusion ou de multidiffusion annoncées par l'autre pair, les serveurs relais et rendez-vous refusent les WebSockets de navigateur et limitent les connexions abusives, et la dépendance transitive url passe à 2.5.9 (RUSTSEC-2026-0592).

Le protocole reste inchangé (v0) ; cette version fonctionne avec toutes les précédentes. La commande `totaldrop` passe en 0.2.0-beta.6.

</details>

<details lang="es">
<summary>Español</summary>

Más transferencias directas mediante IPv6 y routers domésticos, prevención de suspensión durante transferencias, paquetes para Fedora 44 y cancelación y recuperación más rápidas.

- **Conexiones directas:** Cuando ambos dispositivos tienen IPv6, las transferencias también intentan una ruta directa IPv6 sin exponer direcciones basadas en la dirección física de la tarjeta de red. Durante una transferencia, TotalDrop pide a los routers con PCP, NAT-PMP o UPnP un puerto temporal de dos minutos, lo renueva mientras dura y lo cierra al terminar o salir (nunca en modo privacidad).
- **Permanecer despierto durante transferencias:** Mientras se envía o recibe, TotalDrop pide al sistema no suspenderse por inactividad, permitiendo que la pantalla siga atenuándose y bloqueándose. Usa systemd-logind en paquetes del sistema y el portal de escritorio en Flatpak.
- **Detención y recuperación más rápidas:** Detener una transferencia o cerrar la ventana avisa al otro dispositivo y libera los puertos del router en instantes; cuando vuelve una conexión directa tras pasar por el relé, la transferencia se reanuda de inmediato.
- **Linux, Flatpak y Fedora 44:** Los paquetes de Fedora ahora apuntan a Fedora 44. La línea de comandos de Flatpak guarda los archivos recibidos en ~/Downloads/TotalDrop en lugar de una carpeta temporal del entorno aislado. Los lectores de pantalla como Orca anuncian cada paso, Intro abre las tarjetas enfocadas en KDE Plasma, Abrir carpeta admite #, ? y % en las rutas y se comprueba el espacio libre en disco antes de recibir.
- **Seguridad:** Los dispositivos ya no marcan direcciones de difusión o multidifusión del otro par, los servidores de encuentro y relé rechazan WebSockets de navegador y limitan conexiones abusivas, y la dependencia transitiva url se actualiza a 2.5.9 (RUSTSEC-2026-0592).

El protocolo no ha cambiado (v0), por lo que esta versión funciona con todas las anteriores. El comando `totaldrop` pasa a ser 0.2.0-beta.6.

</details>

<details lang="it">
<summary>Italiano</summary>

Più trasferimenti diretti tramite IPv6 e router domestici, blocco della sospensione durante i trasferimenti, pacchetti per Fedora 44 e annullamento e ripresa più rapidi.

- **Connessioni dirette:** Quando entrambi i dispositivi hanno IPv6, i trasferimenti provano anche un percorso diretto IPv6 senza esporre indirizzi derivati dall'indirizzo hardware della scheda di rete. Durante un trasferimento, TotalDrop chiede ai router con PCP, NAT-PMP o UPnP una porta temporanea di due minuti, la rinnova durante l'invio e la chiude al termine o all'uscita (mai in modalità privacy).
- **Restare attivo durante i trasferimenti:** Mentre è in corso un invio o una ricezione, TotalDrop chiede al sistema di non entrare in sospensione per inattività, lasciando comunque attenuare e bloccare lo schermo. Usa systemd-logind nei pacchetti di sistema e il portale desktop in Flatpak.
- **Arresto e ripresa più rapidi:** Arrestare un trasferimento o chiudere la finestra avvisa subito l'altro dispositivo e rilascia rapidamente le porte aperte sul router; quando torna una connessione diretta dopo il passaggio al relay, il trasferimento riprende immediatamente.
- **Linux, Flatpak e Fedora 44:** I pacchetti Fedora ora sono compilati per Fedora 44. La riga di comando Flatpak salva i file ricevuti in ~/Downloads/TotalDrop invece che in una cartella temporanea della sandbox. Gli screen reader come Orca annunciano ogni fase, Invio apre le schede focalizzate su KDE Plasma, Apri cartella gestisce #, ? e % nei percorsi e prima di ricevere viene controllato lo spazio libero su disco.
- **Sicurezza:** I dispositivi non contattano più indirizzi broadcast o multicast dell'altro peer, i server relay e rendezvous rifiutano WebSocket provenienti da browser e limitano le connessioni abusive, e la dipendenza transitiva url è aggiornata a 2.5.9 (RUSTSEC-2026-0592).

Il protocollo è invariato (v0), quindi questa versione funziona con tutte le precedenti. Il comando `totaldrop` è ora 0.2.0-beta.6.

</details>

<details lang="pt-BR">
<summary>Português (Brasil)</summary>

Mais transferências diretas via IPv6 e roteadores domésticos, bloqueio de suspensão durante transferências, pacotes para Fedora 44 e cancelamento e retomada mais rápidos.

- **Conexões diretas:** Quando ambos os dispositivos têm IPv6, as transferências também tentam uma rota direta IPv6 sem expor endereços derivados do endereço físico da placa de rede. Durante uma transferência, o TotalDrop pede a roteadores com PCP, NAT-PMP ou UPnP uma porta temporária de dois minutos, renova enquanto roda e fecha ao terminar ou sair (nunca no modo privacidade).
- **Manter ativo durante transferências:** Enquanto um envio ou recebimento está em andamento, o TotalDrop pede ao sistema para não suspender por inatividade, deixando a tela escurecer e bloquear normalmente. Usa systemd-logind nos pacotes do sistema e o portal da área de trabalho no Flatpak.
- **Parada e retomada mais rápidas:** Parar uma transferência ou fechar a janela avisa o outro dispositivo e libera as portas do roteador em instantes; quando uma conexão direta retorna após cair para o servidor de retransmissão, a transferência acelera imediatamente.
- **Linux, Flatpak e Fedora 44:** Os pacotes do Fedora agora visam o Fedora 44. A linha de comando no Flatpak salva arquivos recebidos em ~/Downloads/TotalDrop em vez de uma pasta temporária do sandbox. Leitores de tela como o Orca anunciam cada etapa, Enter abre cartões focados no KDE Plasma, Abrir pasta lida com #, ? e % nos caminhos e o espaço livre em disco é verificado antes de receber.
- **Segurança:** Os dispositivos não discam mais endereços broadcast ou multicast do outro par, os servidores de retransmissão e encontro recusam WebSockets de navegadores e limitam conexões abusivas, e a dependência transitiva url foi atualizada para 2.5.9 (RUSTSEC-2026-0592).

O protocolo não mudou (v0), então esta versão funciona com todas as anteriores. O comando `totaldrop` agora é 0.2.0-beta.6.

</details>

<details lang="pt-PT">
<summary>Português (Portugal)</summary>

Mais transferências diretas por IPv6 e routers domésticos, prevenção de suspensão durante transferências, pacotes para Fedora 44 e cancelamento e retoma mais rápidos.

- **Ligações diretas:** Quando ambos os dispositivos têm IPv6, as transferências tentam também um caminho direto IPv6 sem expor endereços derivados do endereço físico da placa de rede. Durante uma transferência, o TotalDrop pede a routers com PCP, NAT-PMP ou UPnP uma porta temporária de dois minutos, renova-a em curso e fecha-a ao terminar ou sair (nunca em modo de privacidade).
- **Manter acordado durante transferências:** Enquanto decorre um envio ou receção, o TotalDrop pede ao sistema para não suspender por inatividade, deixando o ecrã escurecer e bloquear normalmente. Usa systemd-logind nos pacotes do sistema e o portal do ambiente de trabalho no Flatpak.
- **Paragem e recuperação mais rápidas:** Parar uma transferência ou fechar a janela avisa o outro dispositivo e liberta rapidamente as portas abertas no router; quando uma ligação direta regressa após passar pelo servidor de retransmissão, a transferência retoma de imediato.
- **Linux, Flatpak e Fedora 44:** Os pacotes Fedora destinam-se agora ao Fedora 44. A linha de comandos em Flatpak guarda os ficheiros recebidos em ~/Downloads/TotalDrop em vez de numa pasta temporária da sandbox. Leitores de ecrã como o Orca anunciam cada etapa, Enter abre cartões focados no KDE Plasma, Abrir pasta lida com #, ? e % nos caminhos e o espaço livre em disco é verificado antes de receber.
- **Segurança:** Os dispositivos deixaram de ligar para endereços broadcast ou multicast do outro par, os servidores de encontro e retransmissão recusam WebSockets de navegadores e limitam ligações abusivas, e a dependência transitiva url foi atualizada para 2.5.9 (RUSTSEC-2026-0592).

O protocolo não mudou (v0), pelo que esta versão funciona com todas as anteriores. O comando `totaldrop` passa para 0.2.0-beta.6.

</details>

<details lang="nl">
<summary>Nederlands</summary>

Meer directe overdrachten via IPv6 en thuisrouters, slaapstandblokkering tijdens overdrachten, Fedora 44-pakketten en sneller stoppen en hervatten.

- **Directe verbindingen:** Wanneer beide apparaten IPv6 hebben, proberen overdrachten ook een direct IPv6-pad zonder adressen te tonen die uit het hardwareadres van uw netwerkkaart zijn opgebouwd. Tijdens een overdracht vraagt TotalDrop routers met PCP, NAT-PMP of UPnP om een tijdelijke poort van twee minuten, verlengt die zolang het loopt en sluit hem bij voltooien of afsluiten (nooit in privacymodus).
- **Wakker blijven tijdens overdrachten:** Tijdens het verzenden of ontvangen vraagt TotalDrop het systeem niet in slaapstand te gaan bij inactiviteit; het scherm mag nog wel dimmen en vergrendelen. Systeempakketten gebruiken systemd-logind, Flatpak het desktop-portaal.
- **Sneller stoppen en herstellen:** Een overdracht stoppen of het venster sluiten waarschuwt het andere apparaat direct en geeft geopende routerpoorten binnen enkele ogenblikken vrij; zodra een directe verbinding na een relay-terugval terugkeert, pakt de overdracht meteen de draad weer op.
- **Linux, Flatpak en Fedora 44:** Fedora-pakketten richten zich nu op Fedora 44. De Flatpak-opdrachtregel slaat ontvangen bestanden op in ~/Downloads/TotalDrop in plaats van een tijdelijke sandboxmap. Schermlezers zoals Orca lezen elke stap voor, Enter opent gefocuste kaarten in KDE Plasma, Map openen werkt met #, ? en % in paden en vrije schijfruimte wordt eerst gecontroleerd.
- **Beveiliging:** Apparaten verbinden niet langer met broadcast- of multicastadressen van de andere kant, de relay- en rendezvousservers weigeren browser-WebSockets en beperken misbruik, en de transitieve url-crate is bijgewerkt naar 2.5.9 (RUSTSEC-2026-0592).

Het protocol is ongewijzigd (v0), dus deze versie werkt samen met alle eerdere versies. Het commando `totaldrop` is nu 0.2.0-beta.6.

</details>

<details lang="pl">
<summary>Polski</summary>

Więcej bezpośrednich transferów przez IPv6 i domowe routery, blokada uśpienia w trakcie przesyłania, pakiety dla Fedory 44 oraz szybsze przerywanie i wznawianie.

- **Bezpośrednie połączenia:** Gdy oba urządzenia mają IPv6, transfer próbuje także bezpośredniej ścieżki IPv6 bez ujawniania adresów utworzonych z adresu sprzętowego karty sieciowej. Podczas przesyłania TotalDrop prosi routery z PCP, NAT-PMP lub UPnP o tymczasowy port na dwie minuty, odnawia go w trakcie i zamyka po zakończeniu lub wyjściu (nigdy w trybie prywatności).
- **Brak uśpienia podczas transferu:** Podczas wysyłania lub odbierania TotalDrop prosi system, aby nie usypiał komputera przy bezczynności; ekran nadal może się przyciemniać i blokować. Pakiety systemowe używają systemd-logind, a Flatpak portalu pulpitu.
- **Szybsze zatrzymywanie i powrót:** Zatrzymanie transferu lub zamknięcie okna błyskawicznie powiadamia drugie urządzenie i zwalnia otwarte porty routera; gdy bezpośrednie połączenie wróci po przełączeniu na przekaźnik, transfer natychmiast przyspiesza.
- **Linux, Flatpak i Fedora 44:** Pakiety Fedory są teraz budowane dla Fedory 44. Narzędzie CLI w Flatpaku zapisuje odebrane pliki w ~/Downloads/TotalDrop zamiast w tymczasowym folderze piaskownicy. Czytniki ekranu jak Orca odczytują każdy etap, Enter otwiera zaznaczone karty w KDE Plasma, Otwórz folder obsługuje #, ? i % w ścieżkach, a przed odbiorem sprawdzane jest wolne miejsce na dysku.
- **Bezpieczeństwo:** Urządzenia nie łączą się już z adresami broadcast ani multicast podanymi przez drugą stronę, serwery przekaźnikowe i pośredniczące odrzucają połączenia WebSocket z przeglądarek oraz ograniczają nadużycia, a przechodnia biblioteka url została zaktualizowana do 2.5.9 (RUSTSEC-2026-0592).

Protokół pozostał bez zmian (v0), więc ta wersja współpracuje ze wszystkimi poprzednimi. Polecenie `totaldrop` ma teraz wersję 0.2.0-beta.6.

</details>

<details lang="cs">
<summary>Čeština</summary>

Více přímých přenosů přes IPv6 a domácí routery, zabránění uspání během přenosu, balíčky pro Fedoru 44 a rychlejší zrušení i obnovení.

- **Přímá spojení:** Pokud mají obě zařízení IPv6, přenos zkouší i přímou cestu přes IPv6 bez odhalení adres odvozených z hardwarové adresy síťové karty. Během přenosu TotalDrop požádá routery s PCP, NAT-PMP nebo UPnP o dočasný port na dvě minuty, průběžně ho obnovuje a při skončení či ukončení ho zavře (v režimu soukromí nikdy).
- **Neuspávat během přenosu:** Během odesílání nebo příjmu TotalDrop žádá systém, aby se při nečinnosti neuspával; obrazovka se dál může ztlumit a zamknout. Systémové balíčky používají systemd-logind, Flatpak desktopový portál.
- **Rychlejší zastavení a obnova:** Zastavení přenosu nebo zavření okna okamžitě upozorní druhé zařízení a uvolní otevřené porty na routeru; když se po pádu na relay vrátí přímé spojení, přenos hned pokračuje bez prodlevy.
- **Linux, Flatpak a Fedora 44:** Balíčky pro Fedoru nyní cílí na Fedoru 44. Příkazový řádek ve Flatpaku ukládá přijaté soubory do ~/Downloads/TotalDrop místo dočasné složky sandboxu. Čtečky obrazovky jako Orca oznamují každý krok, Enter otevírá zaměřené karty v KDE Plasma, Otevřít složku zvládá #, ? a % v cestách a před příjmem se kontroluje volné místo na disku.
- **Zabezpečení:** Zařízení už nevytáčejí broadcastové ani multicastové adresy protistrany, relay a rendezvous servery odmítají WebSockety z prohlížečů a omezují nadměrné pokusy o spojení a tranzitivní knihovna url je aktualizována na 2.5.9 (RUSTSEC-2026-0592).

Protokol se nezměnil (v0), takže toto vydání funguje se všemi předchozími. Příkaz `totaldrop` je nyní 0.2.0-beta.6.

</details>

<details lang="da">
<summary>Dansk</summary>

Flere direkte overførsler via IPv6 og hjemmeroutere, ingen dvale under overførsler, Fedora 44-pakker samt hurtigere afbrydelse og genoptagelse.

- **Direkte forbindelser:** Når begge enheder har IPv6, forsøger overførsler også en direkte IPv6-vej uden at afsløre adresser dannet fra netværkskortets hardwareadresse. Under en overførsel beder TotalDrop routere med PCP, NAT-PMP eller UPnP om en to-minutters port, fornyer den undervejs og lukker den ved afslutning eller lukning (aldrig i privatlivstilstand).
- **Hold vågen under overførsler:** Mens en afsendelse eller modtagelse er i gang, beder TotalDrop systemet om ikke at gå i dvale ved inaktivitet; skærmen kan stadig dæmpes og låses. Systempakker bruger systemd-logind og Flatpak skrivebordsportalen.
- **Hurtigere stop og gendannelse:** At stoppe en overførsel eller lukke vinduet giver straks den anden enhed besked og frigiver åbnede routerporte; når en direkte forbindelse vender tilbage efter relæ-fallback, tager overførslen straks fat igen.
- **Linux, Flatpak og Fedora 44:** Fedora-pakker er nu bygget til Fedora 44. Flatpak-kommandolinjen gemmer modtagne filer i ~/Downloads/TotalDrop i stedet for en midlertidig sandkassemappe. Skærmlæsere som Orca oplæser hvert trin, Enter åbner fokuserede kort i KDE Plasma, Åbn mappe håndterer #, ? og % i stier, og fri diskplads kontrolleres før modtagelse.
- **Sikkerhed:** Enheder forbinder ikke længere til broadcast- eller multicast-adresser fra modparten, relæ- og rendezvous-serverne afviser browser-WebSockets og begrænser misbrug, og den transitive url-pakke er opdateret til 2.5.9 (RUSTSEC-2026-0592).

Protokollen er uændret (v0), så denne udgivelse virker med alle tidligere versioner. Kommandoen `totaldrop` er nu 0.2.0-beta.6.

</details>

<details lang="sv">
<summary>Svenska</summary>

Fler direkta överföringar via IPv6 och hemroutrar, vilolägesskydd under överföringar, Fedora 44-paket samt snabbare avbrott och återhämtning.

- **Direkta anslutningar:** När båda enheterna har IPv6 provar överföringar även en direkt IPv6-väg utan att avslöja adresser byggda från nätverkskortets hårdvaruadress. Under en överföring ber TotalDrop routrar med PCP, NAT-PMP eller UPnP om en tvåminutersport, förnyar den under tiden och stänger den när överföringen är klar eller avslutas (aldrig i sekretessläge).
- **Håll vaken under överföringar:** Medan sändning eller mottagning pågår ber TotalDrop systemet att inte gå i strömsparläge vid inaktivitet; skärmen kan fortfarande dämpas och låsas. Systempaket använder systemd-logind och Flatpak skrivbordsportalen.
- **Snabbare stopp och återhämtning:** Att stoppa en överföring eller stänga fönstret meddelar genast den andra enheten och frigör öppnade routerportar; när en direkt anslutning kommer tillbaka efter relä-reserv fortsätter överföringen direkt utan fördröjning.
- **Linux, Flatpak och Fedora 44:** Fedora-paket riktar sig nu mot Fedora 44. Flatpaks kommandorad sparar mottagna filer i ~/Downloads/TotalDrop i stället för en tillfällig sandlådemapp. Skärmläsare som Orca läser upp varje steg, Enter öppnar fokuserade kort i KDE Plasma, Öppna mapp hanterar #, ? och % i sökvägar och ledigt diskutrymme kontrolleras före mottagning.
- **Säkerhet:** Enheter ringer inte längre upp broadcast- eller multicast-adresser från motparten, relä- och rendezvous-servrarna nekar WebSockets från webbläsare och begränsar missbruk, och det transitiva beroendet url är uppdaterat till 2.5.9 (RUSTSEC-2026-0592).

Protokollet är oförändrat (v0), så den här versionen fungerar med alla tidigare versioner. Kommandot `totaldrop` är nu 0.2.0-beta.6.

</details>

<details lang="nb">
<summary>Norsk bokmål</summary>

Flere direkte overføringer over IPv6 og hjemmerutere, hindring av hvilemodus under overføringer, Fedora 44-pakker og raskere avbrudd og gjenopptakelse.

- **Direkte tilkoblinger:** Der begge enhetene har IPv6, prøver overføringer også en direkte IPv6-vei uten å avsløre adresser laget fra nettverkskortets maskinvareadresse. Under en overføring ber TotalDrop rutere med PCP, NAT-PMP eller UPnP om en to-minutters port, fornyer den underveis og lukker den ved slutt eller avslutning (aldri i personvernmodus).
- **Hold våken under overføringer:** Mens sending eller mottak pågår, ber TotalDrop systemet om ikke å gå i hvilemodus ved inaktivitet; skjermen kan fortsatt dempes og låses. Systempakker bruker systemd-logind og Flatpak skrivebordsportalen.
- **Raskere stopp og gjenoppretting:** Å stoppe en overføring eller lukke vinduet varsler den andre enheten og frigjør åpnede ruterporter i løpet av øyeblikk; når en direkte tilkobling kommer tilbake etter relé-reserve, fortsetter overføringen straks.
- **Linux, Flatpak og Fedora 44:** Fedora-pakker retter seg nå mot Fedora 44. Kommandolinjen i Flatpak lagrer mottatte filer i ~/Downloads/TotalDrop i stedet for en midlertidig sandkassemappe. Skjermlesere som Orca leser opp hvert steg, Enter åpner fokuserte kort på KDE Plasma, Åpne mappe håndterer #, ? og % i stier, og ledig diskplass sjekkes før mottak.
- **Sikkerhet:** Enheter kobler ikke lenger til broadcast- eller multicast-adresser fra motparten, relé- og rendezvous-serverne avviser WebSockets fra nettlesere og begrenser misbruk, og den transitive url-pakken er oppdatert til 2.5.9 (RUSTSEC-2026-0592).

Protokollen er uendret (v0), så denne utgivelsen fungerer med alle tidligere utgivelser. Kommandoen `totaldrop` er nå 0.2.0-beta.6.

</details>

<details lang="fi">
<summary>Suomi</summary>

Enemmän suoria siirtoja IPv6:n ja kotireitittimien kautta, lepotilan esto siirron aikana, Fedora 44 -paketit sekä nopeampi keskeytys ja palautuminen.

- **Suorat yhteydet:** Kun molemmilla laitteilla on IPv6, siirrot kokeilevat myös suoraa IPv6-reittiä paljastamatta verkkokortin laiteosoitteesta muodostettuja osoitteita. Siirron aikana TotalDrop pyytää PCP-, NAT-PMP- tai UPnP-reitittimiltä kahden minuutin porttia, uusii sen siirron ajaksi ja sulkee sen lopussa tai suljettaessa (ei koskaan yksityisyystilassa).
- **Hereillä pysyminen siirtojen aikana:** Lähetyksen tai vastaanoton aikana TotalDrop pyytää järjestelmää olemaan siirtymättä lepotilaan joutilaana; näyttö voi silti himmentyä ja lukittua. Järjestelmäpaketeissa käytetään systemd-logindia ja Flatpakissa työpöytäportaalia.
- **Nopeampi pysäytys ja palautuminen:** Siirron pysäyttäminen tai ikkunan sulkeminen ilmoittaa heti toiselle laitteelle ja vapauttaa avatut reititinportit hetkessä; kun suora yhteys palaa välityspalvelimelle siirtymisen jälkeen, siirto jatkuu heti viiveettä.
- **Linux, Flatpak ja Fedora 44:** Fedora-paketit on nyt tehty Fedora 44:lle. Flatpakin komentorivi tallentaa vastaanotetut tiedostot kansioon ~/Downloads/TotalDrop väliaikaisen hiekkalaatikkokansion sijaan. Ruudunlukijat kuten Orca lukevat jokaisen vaiheen, Enter avaa kohdistetut kortit KDE Plasmassa, Avaa kansio käsittelee merkit #, ? ja % poluissa ja vapaa levytila tarkistetaan ennen vastaanottoa.
- **Turvallisuus:** Laitteet eivät enää yhdistä vastapuolen yleislähetys- tai ryhmälähetysosoitteisiin, välitys- ja kohtaamispalvelimet hylkäävät selaimen WebSocket-yhteydet ja rajoittavat väärinkäyttöä, ja välillinen url-riippuvuus on päivitetty versioon 2.5.9 (RUSTSEC-2026-0592).

Protokolla on ennallaan (v0), joten tämä julkaisu toimii kaikkien aiempien versioiden kanssa. `totaldrop`-komento on nyt 0.2.0-beta.6.

</details>

<details lang="hu">
<summary>Magyar</summary>

Több közvetlen átvitel IPv6-on és otthoni routereken keresztül, alvásgátlás átvitel közben, Fedora 44 csomagok, valamint gyorsabb leállítás és helyreállás.

- **Közvetlen kapcsolatok:** Ha mindkét eszközön van IPv6, az átvitel közvetlen IPv6-útvonalat is próbál anélkül, hogy felfedné a hálózati kártya hardvercíméből képzett címeket. Átvitel közben a TotalDrop kétperces ideiglenes portot kér a PCP-, NAT-PMP- vagy UPnP-képes routerektől, futás közben megújítja, majd befejezéskor vagy kilépéskor bezárja (adatvédelmi módban soha).
- **Ébren maradás átvitel közben:** Küldés vagy fogadás közben a TotalDrop megkéri a rendszert, hogy tétlenségkor ne aludjon el; a képernyő továbbra is elsötétülhet és zárolódhat. Rendszercsomagokban systemd-logindet, Flatpakban asztali portált használ.
- **Gyorsabb leállítás és helyreállás:** Az átvitel leállítása vagy az ablak bezárása pillanatok alatt értesíti a másik eszközt és felszabadítja a routerportokat; ha közvetítőszerveres visszaesés után visszatér a közvetlen kapcsolat, az átvitel azonnal folytatódik.
- **Linux, Flatpak és Fedora 44:** A Fedora-csomagok már Fedora 44-re készülnek. A Flatpak parancssor a ~/Downloads/TotalDrop mappába menti a fogadott fájlokat az ideiglenes sandbox mappa helyett. Az Orca és más képernyőolvasók minden lépést bemondanak, KDE Plasmában az Enter megnyitja a fókuszált kártyákat, a Mappa megnyitása kezeli a #, ? és % karaktereket, és fogadás előtt a program ellenőrzi a szabad lemezterületet.
- **Biztonság:** Az eszközök többé nem tárcsázzák a másik fél broadcast vagy multicast címeit, a közvetítő és találkozási szerverek elutasítják a böngészős WebSocketeket és korlátozzák a visszaéléseket, a tranzitív url függőség pedig 2.5.9-re frissült (RUSTSEC-2026-0592).

A protokoll változatlan (v0), így ez a kiadás minden korábbi verzióval együttműködik. A `totaldrop` parancs mostantól 0.2.0-beta.6.

</details>

<details lang="ro">
<summary>Română</summary>

Mai multe transferuri directe prin IPv6 și routere de acasă, prevenirea intrării în repaus în timpul transferurilor, pachete pentru Fedora 44 și oprire și revenire mai rapide.

- **Conexiuni directe:** Când ambele dispozitive au IPv6, transferurile încearcă și o cale directă IPv6 fără a expune adrese derivate din adresa fizică a plăcii de rețea. În timpul unui transfer, TotalDrop cere routerelor cu PCP, NAT-PMP sau UPnP un port temporar de două minute, îl reînnoiește pe parcurs și îl închide la final sau la ieșire (niciodată în modul de confidențialitate).
- **Rămâne treaz în timpul transferurilor:** În timp ce are loc o trimitere sau o primire, TotalDrop cere sistemului să nu intre în repaus la inactivitate, lăsând ecranul să se estompeze și să se blocheze. Folosește systemd-logind în pachetele de sistem și portalul desktop în Flatpak.
- **Oprire și revenire mai rapide:** Oprirea unui transfer sau închiderea ferestrei anunță imediat celălalt dispozitiv și eliberează rapid porturile deschise pe router; când o conexiune directă revine după trecerea pe releu, transferul își reia imediat ritmul.
- **Linux, Flatpak și Fedora 44:** Pachetele Fedora vizează acum Fedora 44. Linia de comandă din Flatpak salvează fișierele primite în ~/Downloads/TotalDrop în loc de un dosar temporar al sandbox-ului. Cititoarele de ecran precum Orca anunță fiecare pas, Enter deschide cardurile focalizate pe KDE Plasma, Deschide dosarul gestionează #, ? și % în căi, iar spațiul liber pe disc este verificat înainte de primire.
- **Securitate:** Dispozitivele nu mai apelează adrese broadcast sau multicast anunțate de celălalt partener, serverele de întâlnire și releu refuză conexiunile WebSocket din browsere și limitează abuzurile, iar dependența tranzitivă url a fost actualizată la 2.5.9 (RUSTSEC-2026-0592).

Protocolul este neschimbat (v0), așa că această versiune funcționează cu toate versiunile anterioare. Comanda `totaldrop` este acum 0.2.0-beta.6.

</details>

<details lang="el">
<summary>Ελληνικά</summary>

Περισσότερες απευθείας μεταφορές μέσω IPv6 και οικιακών δρομολογητών, αποτροπή αναστολής κατά τη μεταφορά, πακέτα για Fedora 44 και ταχύτερη διακοπή και ανάκτηση.

- **Απευθείας συνδέσεις:** Όταν και οι δύο συσκευές διαθέτουν IPv6, οι μεταφορές δοκιμάζουν και απευθείας διαδρομή IPv6 χωρίς να εκθέτουν διευθύνσεις που προκύπτουν από τη διεύθυνση υλικού της κάρτας δικτύου. Κατά τη μεταφορά, το TotalDrop ζητά από δρομολογητές με PCP, NAT-PMP ή UPnP μια προσωρινή θύρα δύο λεπτών, την ανανεώνει όσο διαρκεί και την κλείνει στο τέλος ή στην έξοδο (ποτέ σε λειτουργία απορρήτου).
- **Παραμονή σε εγρήγορση κατά τις μεταφορές:** Όσο βρίσκεται σε εξέλιξη αποστολή ή λήψη, το TotalDrop ζητά από το σύστημα να μην μπει σε αναστολή λόγω αδράνειας, αφήνοντας την οθόνη να χαμηλώνει και να κλειδώνει. Χρησιμοποιεί systemd-logind στα πακέτα συστήματος και την πύλη επιφάνειας εργασίας στο Flatpak.
- **Ταχύτερη διακοπή και επαναφορά:** Η διακοπή μιας μεταφοράς ή το κλείσιμο του παραθύρου ειδοποιεί αμέσως την άλλη συσκευή και απελευθερώνει γρήγορα τις θύρες του δρομολογητή· όταν επιστρέψει μια απευθείας σύνδεση μετά από χρήση αναμεταδότη, η μεταφορά συνεχίζει αμέσως.
- **Linux, Flatpak και Fedora 44:** Τα πακέτα Fedora στοχεύουν πλέον το Fedora 44. Η γραμμή εντολών του Flatpak αποθηκεύει τα ληφθέντα αρχεία στο ~/Downloads/TotalDrop αντί σε προσωρινό φάκελο του sandbox. Αναγνώστες οθόνης όπως το Orca εκφωνούν κάθε βήμα, το Enter ανοίγει εστιασμένες κάρτες στο KDE Plasma, το Άνοιγμα φακέλου χειρίζεται τα #, ? και % στις διαδρομές και ο ελεύθερος χώρος δίσκου ελέγχεται πριν τη λήψη.
- **Ασφάλεια:** Οι συσκευές δεν καλούν πλέον διευθύνσεις broadcast ή multicast της άλλης πλευράς, οι διακομιστές αναμετάδοσης και συνάντησης απορρίπτουν WebSocket από προγράμματα περιήγησης και περιορίζουν καταχρηστικές συνδέσεις, και η μεταβατική εξάρτηση url ενημερώθηκε στην 2.5.9 (RUSTSEC-2026-0592).

Το πρωτόκολλο παραμένει αμετάβλητο (v0), οπότε αυτή η έκδοση λειτουργεί με όλες τις προηγούμενες. Η εντολή `totaldrop` είναι πλέον 0.2.0-beta.6.

</details>

<details lang="ru">
<summary>Русский</summary>

Больше прямых передач через IPv6 и домашние роутеры, запрет сна во время передачи, пакеты для Fedora 44, а также более быстрая отмена и восстановление.

- **Прямые соединения:** Если у обоих устройств есть IPv6, передача также пробует прямой путь по IPv6, не раскрывая адреса, построенные из аппаратного адреса сетевой карты. Во время передачи TotalDrop запрашивает у роутеров с PCP, NAT-PMP или UPnP временный порт на две минуты, продлевает его в процессе и закрывает по завершении или выходе (никогда в режиме конфиденциальности).
- **Не засыпать во время передачи:** Пока идёт отправка или приём, TotalDrop просит систему не переходить в спящий режим при простое; экран по-прежнему может гаснуть и блокироваться. В системных пакетах используется systemd-logind, во Flatpak — портал рабочего стола.
- **Более быстрая остановка и возврат:** Остановка передачи или закрытие окна за мгновения уведомляет второе устройство и освобождает открытые порты роутера; когда после перехода на ретранслятор возвращается прямое соединение, передача сразу возобновляется без паузы.
- **Linux, Flatpak и Fedora 44:** Пакеты Fedora теперь собираются для Fedora 44. Консольная команда во Flatpak сохраняет принятые файлы в ~/Downloads/TotalDrop вместо временной папки песочницы. Программы чтения экрана вроде Orca озвучивают каждый шаг, Enter открывает выбранные карточки в KDE Plasma, Открыть папку корректно работает с #, ? и % в путях, а перед приёмом проверяется свободное место на диске.
- **Безопасность:** Устройства больше не подключаются к широковещательным и многоадресным адресам собеседника, серверы встреч и ретрансляции отклоняют WebSocket из браузеров и ограничивают злоупотребления, а транзитивная зависимость url обновлена до 2.5.9 (RUSTSEC-2026-0592).

Протокол не изменился (v0), поэтому этот выпуск совместим со всеми предыдущими. Команда `totaldrop` обновлена до 0.2.0-beta.6.

</details>

<details lang="uk">
<summary>Українська</summary>

Більше прямих передач через IPv6 і домашні роутери, заборона сну під час передачі, пакунки для Fedora 44 та швидше скасування й відновлення.

- **Прямі з'єднання:** Коли обидва пристрої мають IPv6, передача також пробує прямий шлях IPv6, не розкриваючи адреси, створені з апаратної адреси мережевої карти. Під час передачі TotalDrop просить у роутерів із PCP, NAT-PMP або UPnP тимчасовий порт на дві хвилини, подовжує його під час роботи й закриває після завершення або виходу (ніколи в режимі приватності).
- **Не засинати під час передачі:** Поки триває надсилання чи отримання, TotalDrop просить систему не переходити в режим сну під час простою; екран усе одно може гаснути й блокуватися. У системних пакунках використовується systemd-logind, у Flatpak — портал стільниці.
- **Швидша зупинка й відновлення:** Зупинка передачі або закриття вікна миттєво повідомляє інший пристрій і звільняє відкриті порти роутера; коли після переходу на ретранслятор повертається пряме з'єднання, передача одразу прискорюється без простою.
- **Linux, Flatpak і Fedora 44:** Пакунки Fedora тепер збираються для Fedora 44. Консольна команда у Flatpak зберігає отримані файли в ~/Downloads/TotalDrop замість тимчасової теки пісочниці. Екранні диктори на кшталт Orca озвучують кожен крок, Enter відкриває виділені картки в KDE Plasma, Відкрити теку коректно працює з #, ? і % у шляхах, а перед прийманням перевіряється вільне місце на диску.
- **Безпека:** Пристрої більше не підключаються до широкомовних або групових адрес іншої сторони, сервери зустрічі й ретрансляції відхиляють WebSocket із браузерів і обмежують зловживання, а транзитивну залежність url оновлено до 2.5.9 (RUSTSEC-2026-0592).

Протокол не змінився (v0), тому цей випуск працює з усіма попередніми. Команда `totaldrop` тепер має версію 0.2.0-beta.6.

</details>

<details lang="hi">
<summary>हिन्दी</summary>

IPv6 और घरेलू राउटर के ज़रिए अधिक सीधी फ़ाइल ट्रांसफ़र, ट्रांसफ़र के दौरान स्लीप रोकना, Fedora 44 पैकेज, और तेज़ रद्दीकरण व रिकवरी।

- **सीधे कनेक्शन:** जहाँ दोनों डिवाइस पर IPv6 है, वहाँ ट्रांसफ़र नेटवर्क कार्ड के हार्डवेयर पते से बने पतों को उजागर किए बिना सीधा IPv6 रास्ता भी आज़माते हैं। ट्रांसफ़र के दौरान TotalDrop PCP, NAT-PMP या UPnP वाले राउटर से दो मिनट का अस्थायी पोर्ट माँगता है, चलते समय उसे नवीनीकृत करता है और पूरा होने या बाहर निकलने पर बंद कर देता है (गोपनीयता मोड में कभी नहीं)।
- **ट्रांसफ़र के दौरान जागते रहना:** भेजते या प्राप्त करते समय TotalDrop सिस्टम से निष्क्रिय होने पर स्लीप में न जाने को कहता है, जबकि स्क्रीन फिर भी मंद और लॉक हो सकती है। यह सिस्टम पैकेज में systemd-logind और Flatpak में डेस्कटॉप पोर्टल का उपयोग करता है।
- **तेज़ रोक और रिकवरी:** ट्रांसफ़र रोकने या विंडो बंद करने पर दूसरे डिवाइस को तुरंत सूचना मिलती है और खोले गए राउटर पोर्ट शीघ्र बंद हो जाते हैं; रिले पर जाने के बाद सीधा कनेक्शन लौटने पर ट्रांसफ़र बिना रुके तुरंत आगे बढ़ता है।
- **Linux, Flatpak और Fedora 44:** Fedora पैकेज अब Fedora 44 के लिए हैं। Flatpak CLI प्राप्त फ़ाइलों को अस्थायी सैंडबॉक्स फ़ोल्डर के बजाय ~/Downloads/TotalDrop में सहेजता है। Orca जैसे स्क्रीन रीडर हर चरण पढ़ते हैं, KDE Plasma में Enter फ़ोकस किए गए कार्ड खोलता है, फ़ोल्डर खोलें पथ में #, ? और % संभालता है, और प्राप्त करने से पहले खाली डिस्क स्थान जाँचा जाता है।
- **सुरक्षा:** डिवाइस अब दूसरे पक्ष के ब्रॉडकास्ट या मल्टीकास्ट पतों पर डायल नहीं करते, रिले और रेंडेज़वस सर्वर ब्राउज़र WebSocket अस्वीकार करते हैं और दुरुपयोगी कनेक्शन सीमित करते हैं, तथा ट्रांज़िटिव url निर्भरता को 2.5.9 पर अपडेट किया गया है (RUSTSEC-2026-0592)।

प्रोटोकॉल अपरिवर्तित (v0) है, इसलिए यह रिलीज़ सभी पुराने संस्करणों के साथ काम करती है। `totaldrop` कमांड अब 0.2.0-beta.6 है।

</details>

<details lang="bn">
<summary>বাংলা</summary>

IPv6 ও হোম রাউটারের মাধ্যমে আরও সরাসরি স্থানান্তর, স্থানান্তরের সময় স্লিপ বন্ধ রাখা, Fedora 44 প্যাকেজ এবং দ্রুত বাতিল ও পুনরুদ্ধার।

- **সরাসরি সংযোগ:** দুই ডিভাইসেই IPv6 থাকলে, নেটওয়ার্ক কার্ডের হার্ডওয়্যার ঠিকানা থেকে তৈরি ঠিকানা প্রকাশ না করেই স্থানান্তর সরাসরি IPv6 পথও চেষ্টা করে। স্থানান্তরের সময় TotalDrop PCP, NAT-PMP বা UPnP সমর্থিত রাউটার থেকে দুই মিনিটের পোর্ট চায়, চলাকালে নবায়ন করে এবং শেষ বা প্রস্থানে বন্ধ করে দেয় (গোপনীয়তা মোডে কখনো নয়)।
- **স্থানান্তরের সময় জেগে থাকা:** পাঠানো বা গ্রহণ চলাকালে TotalDrop সিস্টেমকে নিষ্ক্রিয় অবস্থায় স্লিপে না যেতে বলে, তবে স্ক্রিন তবুও ম্লান ও লক হতে পারে। সিস্টেম প্যাকেজে systemd-logind এবং Flatpak-এ ডেস্কটপ পোর্টাল ব্যবহৃত হয়।
- **দ্রুত থামানো ও পুনরুদ্ধার:** স্থানান্তর থামালে বা উইন্ডো বন্ধ করলে মুহূর্তেই অপর ডিভাইসকে জানানো হয় এবং খোলা রাউটার পোর্ট ছেড়ে দেওয়া হয়; রিলেতে যাওয়ার পর সরাসরি সংযোগ ফিরে এলে স্থানান্তর কোনো বিরতি ছাড়াই আবার চালু হয়।
- **Linux, Flatpak এবং Fedora 44:** Fedora প্যাকেজগুলো এখন Fedora 44 লক্ষ্য করে তৈরি। Flatpak CLI প্রাপ্ত ফাইল অস্থায়ী স্যান্ডবক্স ফোল্ডারের বদলে ~/Downloads/TotalDrop-এ সংরক্ষণ করে। Orca-এর মতো স্ক্রিন রিডার প্রতিটি ধাপ ঘোষণা করে, KDE Plasma-তে Enter ফোকাস করা কার্ড খোলে, ফোল্ডার খুলুন পাথে #, ? ও % সামলাতে পারে এবং গ্রহণের আগে ফাঁকা ডিস্ক জায়গা যাচাই করা হয়।
- **নিরাপত্তা:** ডিভাইসগুলো আর অপর পক্ষের ব্রডকাস্ট বা মাল্টিকাস্ট ঠিকানায় সংযোগ করে না, রিলে ও রঁদেভু সার্ভার ব্রাউজার WebSocket প্রত্যাখ্যান করে ও অপব্যবহার সীমিত করে এবং ট্রানজিটিভ url ডিপেনডেন্সি 2.5.9-এ হালনাগাদ করা হয়েছে (RUSTSEC-2026-0592)।

প্রোটোকল অপরিবর্তিত (v0), তাই এই সংস্করণ আগের সব সংস্করণের সাথেই কাজ করে। `totaldrop` কমান্ড এখন 0.2.0-beta.6।

</details>

<details lang="th">
<summary>ไทย</summary>

การถ่ายโอนโดยตรงมากขึ้นผ่าน IPv6 และเราเตอร์ในบ้าน ป้องกันเครื่องพักหน้าจอเข้าโหมดหลับระหว่างถ่ายโอน แพ็กเกจสำหรับ Fedora 44 และการหยุดและกู้คืนที่เร็วขึ้น

- **การเชื่อมต่อโดยตรง:** เมื่อทั้งสองอุปกรณ์มี IPv6 การถ่ายโอนจะลองเส้นทาง IPv6 โดยตรงด้วยโดยไม่เปิดเผยที่อยู่ที่สร้างจากที่อยู่ฮาร์ดแวร์ของการ์ดเครือข่าย ระหว่างถ่ายโอน TotalDrop จะขอพอร์ตชั่วคราวสองนาทีจากเราเตอร์ที่รองรับ PCP, NAT-PMP หรือ UPnP ต่ออายุระหว่างทำงาน และปิดเมื่อเสร็จสิ้นหรือออก (ไม่ใช้ในโหมดความเป็นส่วนตัว)
- **ไม่ให้เครื่องหลับระหว่างถ่ายโอน:** ระหว่างส่งหรือรับ TotalDrop จะขอให้ระบบไม่เข้าสู่โหมดพักเครื่องเมื่อไม่ได้ใช้งาน แต่หน้าจอยังคงหรี่แสงและล็อกได้ ใช้ systemd-logind ในแพ็กเกจระบบและเดสก์ท็อปพอร์ทัลใน Flatpak
- **หยุดและกู้คืนเร็วขึ้น:** การหยุดถ่ายโอนหรือปิดหน้าต่างจะแจ้งอีกอุปกรณ์และปิดพอร์ตเราเตอร์ที่เปิดไว้ภายในชั่วครู่ เมื่อการเชื่อมต่อโดยตรงกลับมาหลังจากสลับไปใช้รีเลย์ การถ่ายโอนจะดำเนินต่อทันทีโดยไม่ค้าง
- **Linux, Flatpak และ Fedora 44:** แพ็กเกจ Fedora เปลี่ยนไปรองรับ Fedora 44 แล้ว คำสั่ง CLI ใน Flatpak บันทึกไฟล์ที่รับลงใน ~/Downloads/TotalDrop แทนโฟลเดอร์แซนด์บ็อกซ์ชั่วคราว โปรแกรมอ่านหน้าจออย่าง Orca อ่านทุกขั้นตอน ปุ่ม Enter เปิดการ์ดที่โฟกัสบน KDE Plasma การเปิดโฟลเดอร์รองรับ #, ? และ % ในพาธ และตรวจสอบพื้นที่ว่างก่อนรับไฟล์
- **ความปลอดภัย:** อุปกรณ์จะไม่เชื่อมต่อไปยังที่อยู่ broadcast หรือ multicast ของอีกฝ่าย เซิร์ฟเวอร์รีเลย์และนัดพบปฏิเสธ WebSocket จากเบราว์เซอร์และจำกัดการเชื่อมต่อที่ไม่เหมาะสม พร้อมอัปเดตไลบรารี url เป็น 2.5.9 (RUSTSEC-2026-0592)

โปรโตคอลยังคงเดิม (v0) รุ่นนี้จึงทำงานร่วมกับทุกรุ่นก่อนหน้าได้ คำสั่ง `totaldrop` เป็นรุ่น 0.2.0-beta.6 แล้ว

</details>

<details lang="vi">
<summary>Tiếng Việt</summary>

Nhiều lượt truyền trực tiếp hơn qua IPv6 và bộ định tuyến gia đình, ngăn máy ngủ khi đang truyền, gói cho Fedora 44, cùng việc dừng và khôi phục nhanh hơn.

- **Kết nối trực tiếp:** Khi cả hai thiết bị đều có IPv6, lượt truyền cũng thử đường IPv6 trực tiếp mà không để lộ địa chỉ tạo từ địa chỉ phần cứng của card mạng. Trong lúc truyền, TotalDrop xin bộ định tuyến hỗ trợ PCP, NAT-PMP hoặc UPnP một cổng tạm thời hai phút, gia hạn trong khi chạy và đóng lại khi xong hoặc thoát (không bao giờ dùng trong chế độ riêng tư).
- **Giữ máy thức khi truyền:** Trong lúc gửi hoặc nhận, TotalDrop yêu cầu hệ thống không tự ngủ khi rảnh; màn hình vẫn có thể tối đi và khóa lại. Dùng systemd-logind ở gói hệ thống và cổng desktop ở Flatpak.
- **Dừng và khôi phục nhanh hơn:** Dừng truyền hoặc đóng cửa sổ sẽ báo ngay cho thiết bị kia và giải phóng cổng bộ định tuyến trong chốc lát; khi kết nối trực tiếp quay lại sau khi chuyển sang máy chủ chuyển tiếp, lượt truyền lập tức tăng tốc trở lại.
- **Linux, Flatpak và Fedora 44:** Các gói Fedora nay nhắm tới Fedora 44. Dòng lệnh Flatpak lưu tệp nhận được vào ~/Downloads/TotalDrop thay vì thư mục hộp cát tạm thời. Trình đọc màn hình như Orca đọc mọi bước, phím Enter mở thẻ đang chọn trên KDE Plasma, Mở thư mục xử lý được #, ? và % trong đường dẫn, và ứng dụng kiểm tra dung lượng ổ đĩa trống trước khi nhận.
- **Bảo mật:** Thiết bị không còn gọi tới địa chỉ broadcast hoặc multicast của phía bên kia, máy chủ chuyển tiếp và điểm hẹn từ chối WebSocket từ trình duyệt và giới hạn kết nối lạm dụng, đồng thời gói phụ thuộc url được cập nhật lên 2.5.9 (RUSTSEC-2026-0592).

Giao thức giữ nguyên (v0), nên bản phát hành này tương thích với mọi bản trước đó. Lệnh `totaldrop` nay là 0.2.0-beta.6.

</details>

<details lang="id">
<summary>Bahasa Indonesia</summary>

Lebih banyak transfer langsung melalui IPv6 dan router rumah, pencegahan mode tidur saat transfer berlangsung, paket Fedora 44, serta pembatalan dan pemulihan yang lebih cepat.

- **Koneksi langsung:** Jika kedua perangkat memiliki IPv6, transfer juga mencoba jalur IPv6 langsung tanpa mengekspos alamat yang dibuat dari alamat perangkat keras kartu jaringan. Selama transfer, TotalDrop meminta port sementara dua menit kepada router yang mendukung PCP, NAT-PMP atau UPnP, memperpanjangnya saat berjalan dan menutupnya saat selesai atau keluar (tidak pernah dalam mode privasi).
- **Tetap terjaga selama transfer:** Saat pengiriman atau penerimaan berlangsung, TotalDrop meminta sistem agar tidak masuk mode tidur saat diam, sementara layar tetap dapat meredup dan terkunci. Menggunakan systemd-logind di paket sistem dan portal desktop di Flatpak.
- **Berhenti dan pulih lebih cepat:** Menghentikan transfer atau menutup jendela segera memberi tahu perangkat lain dan melepaskan port router dalam sekejap; ketika koneksi langsung kembali setelah beralih ke relai, transfer langsung melaju kembali tanpa tersendat.
- **Linux, Flatpak dan Fedora 44:** Paket Fedora kini menargetkan Fedora 44. CLI Flatpak menyimpan berkas yang diterima ke ~/Downloads/TotalDrop alih-alih folder sandbox sementara. Pembaca layar seperti Orca membacakan setiap langkah, Enter membuka kartu yang difokuskan di KDE Plasma, Buka folder menangani #, ? dan % pada jalur, serta ruang disk kosong diperiksa sebelum menerima.
- **Keamanan:** Perangkat tidak lagi menghubungi alamat broadcast atau multicast milik lawan, server relai dan pertemuan menolak WebSocket peramban dan membatasi koneksi berlebihan, serta dependensi transitif url diperbarui ke 2.5.9 (RUSTSEC-2026-0592).

Protokol tidak berubah (v0), sehingga rilis ini bekerja dengan semua versi sebelumnya. Perintah `totaldrop` kini 0.2.0-beta.6.

</details>

<details lang="ms">
<summary>Bahasa Melayu</summary>

Lebih banyak pemindahan terus melalui IPv6 dan penghala rumah, pencegahan tidur semasa pemindahan, pakej Fedora 44, serta pemberhentian dan pemulihan lebih pantas.

- **Sambungan terus:** Apabila kedua-dua peranti mempunyai IPv6, pemindahan turut mencuba laluan IPv6 terus tanpa mendedahkan alamat yang dibina daripada alamat perkakasan kad rangkaian. Semasa pemindahan, TotalDrop meminta port sementara dua minit daripada penghala yang menyokong PCP, NAT-PMP atau UPnP, memperbaharuinya semasa berjalan dan menutupnya apabila selesai atau keluar (tidak pernah dalam mod privasi).
- **Kekal jaga semasa pemindahan:** Semasa penghantaran atau penerimaan berjalan, TotalDrop meminta sistem agar tidak tidur ketika melahu, sambil membenarkan skrin malap dan dikunci. Menggunakan systemd-logind dalam pakej sistem dan portal desktop dalam Flatpak.
- **Henti dan pulih lebih pantas:** Menghentikan pemindahan atau menutup tetingkap memaklumkan peranti lain dan melepaskan port penghala dalam seketika; apabila sambungan terus kembali selepas beralih ke geganti, pemindahan segera disambung semula.
- **Linux, Flatpak dan Fedora 44:** Pakej Fedora kini menyasarkan Fedora 44. CLI Flatpak menyimpan fail yang diterima ke dalam ~/Downloads/TotalDrop dan bukannya folder kotak pasir sementara. Pembaca skrin seperti Orca mengumumkan setiap langkah, Enter membuka kad difokuskan pada KDE Plasma, Buka folder mengendalikan #, ? dan % dalam laluan, dan ruang cakera bebas disemak sebelum menerima.
- **Keselamatan:** Peranti tidak lagi mendail alamat broadcast atau multicast rakan, pelayan geganti dan pertemuan menolak WebSocket pelayar serta mengehadkan sambungan melampau, dan kebergantungan url dikemas kini ke 2.5.9 (RUSTSEC-2026-0592).

Protokol tidak berubah (v0), jadi keluaran ini berfungsi dengan semua versi terdahulu. Perintah `totaldrop` kini 0.2.0-beta.6.

</details>

<details lang="sw">
<summary>Kiswahili</summary>

Uhamisho zaidi wa moja kwa moja kupitia IPv6 na vipanga njia vya nyumbani, kuzuia usingizi wakati wa uhamisho, vifurushi vya Fedora 44, na kusitisha na kurejea kwa kasi zaidi.

- **Miunganisho ya moja kwa moja:** Ambapo vifaa vyote viwili vina IPv6, uhamisho pia hujaribu njia ya moja kwa moja ya IPv6 bila kufichua anwani zilizotengenezwa kutokana na anwani ya maunzi ya kadi ya mtandao. Wakati wa uhamisho, TotalDrop huomba mlango wa dakika mbili kutoka kwa vipanga njia vyenye PCP, NAT-PMP au UPnP, huurefusha ukiendelea na kuufunga ukimaliza au ukiondoka (kamwe si katika hali ya faragha).
- **Endelea kuwa macho wakati wa uhamisho:** Wakati wa kutuma au kupokea, TotalDrop huiomba mfumo usilale ukiwa haujashughulikiwa, huku skrini ikiweza kufifia na kufungwa. Hutumia systemd-logind katika vifurushi vya mfumo na lango la eneo-kazi katika Flatpak.
- **Kusitisha na kurejea kwa kasi zaidi:** Kusitisha uhamisho au kufunga dirisha huarifu kifaa kingine na kuachilia milango ya kipanga njia mara moja; muunganisho wa moja kwa moja ukirejea baada ya kutumia relay, uhamisho huendelea mara moja bila kusimama.
- **Linux, Flatpak na Fedora 44:** Vifurushi vya Fedora sasa vinalenga Fedora 44. Amri ya Flatpak huhifadhi faili zilizopokelewa katika ~/Downloads/TotalDrop badala ya folda ya muda ya sandbox. Visomaji skrini kama Orca hutangaza kila hatua, Enter hufungua kadi zilizolengwa kwenye KDE Plasma, Fungua folda hushughulikia #, ? na % kwenye njia, na nafasi huru ya diski hukaguliwa kabla ya kupokea.
- **Usalama:** Vifaa havipigi tena anwani za broadcast au multicast za upande mwingine, seva za relay na rendezvous hukataa WebSocket za kivinjari na kuweka kikomo cha miunganisho ya matumizi mabaya, na maktaba ya url imesasishwa hadi 2.5.9 (RUSTSEC-2026-0592).

Itifaki haijabadilika (v0), kwa hivyo toleo hili hufanya kazi na matoleo yote ya awali. Amri `totaldrop` sasa ni 0.2.0-beta.6.

</details>

<details lang="ja">
<summary>日本語</summary>

IPv6 と家庭用ルーター経由の直接転送を増やし、転送中のスリープ防止、Fedora 44 パッケージ、より速い中断と復帰に対応しました。

- **直接接続の強化:** 双方の端末が IPv6 を使える場合、ネットワークカードのハードウェアアドレス由来のアドレスを公開せずに直接 IPv6 経路も試します。転送中は PCP、NAT-PMP、UPnP 対応ルーターに 2 分間の一時ポートを要求し、転送中は更新して終了時やアプリ終了時に閉じます（プライバシーモードでは使いません）。
- **転送中のスリープ防止:** 送受信中は、アイドル状態でもシステムがスリープしないよう要求します（画面の消灯やロックはそのまま機能します）。システムパッケージでは systemd-logind、Flatpak ではデスクトップポータルを使用します。
- **中断と復帰の高速化:** 転送を停止したりウィンドウを閉じたりすると、相手端末への通知とルーターポートの解放が素早く完了します。リレー経由に切り替わったあと直接接続が戻ると、待たずにすぐ転送が再開します。
- **Linux・Flatpak・Fedora 44 の改善:** Fedora パッケージの対象が Fedora 44 になりました。Flatpak のコマンドラインは受信ファイルを一時サンドボックスではなく ~/Downloads/TotalDrop に保存します。Orca などのスクリーンリーダーが各手順を読み上げ、KDE Plasma では Enter キーでカードを開け、フォルダを開くでパス内の #・?・% に対応し、受信前に空き容量を確認します。
- **セキュリティ:** 相手が提示するブロードキャスト／マルチキャストアドレスには接続しなくなり、リレーおよびランデブーサーバーはブラウザからの WebSocket を拒否して過剰な接続を制限します。また、間接依存の url クレートを 2.5.9 に更新しました（RUSTSEC-2026-0592）。

プロトコルは変更されていません（v0）ので、これまでのすべてのバージョンと互換性があります。`totaldrop` コマンドは 0.2.0-beta.6 になりました。

</details>

<details lang="ko">
<summary>한국어</summary>

IPv6와 가정용 공유기를 통한 더 많은 직접 전송, 전송 중 절전 방지, Fedora 44 패키지, 더 빠른 중지 및 복구를 지원합니다.

- **직접 연결 확대:** 양쪽 기기에 IPv6가 있으면 네트워크 카드의 하드웨어 주소로 만든 주소를 노출하지 않고 직접 IPv6 경로도 시도합니다. 전송 중에는 PCP, NAT-PMP 또는 UPnP를 지원하는 공유기에 2분짜리 임시 포트를 요청해 진행 중 갱신하고 끝나거나 종료할 때 닫습니다(프라이버시 모드에서는 사용하지 않음).
- **전송 중 절전 방지:** 보내기나 받기가 진행되는 동안 유휴 상태로 절전에 들어가지 않도록 시스템에 요청합니다(화면 어두워짐과 잠금은 유지). 시스템 패키지는 systemd-logind를, Flatpak은 데스크톱 포털을 사용합니다.
- **더 빠른 중지와 복구:** 전송을 중지하거나 창을 닫으면 상대 기기에 즉시 알리고 열어 둔 공유기 포트를 빠르게 해제합니다. 릴레이로 전환된 뒤 직접 연결이 돌아오면 멈추지 않고 즉시 전송을 이어 갑니다.
- **Linux, Flatpak 및 Fedora 44:** Fedora 패키지가 이제 Fedora 44를 대상으로 합니다. Flatpak 명령줄은 받은 파일을 임시 샌드박스 폴더 대신 ~/Downloads/TotalDrop에 저장합니다. Orca 같은 화면 낭독기가 모든 전송 단계를 읽어 주고, KDE Plasma에서 Enter 키로 포커스된 카드를 열 수 있으며, 폴더 열기가 경로의 #, ?, %를 처리하고, 받기 전에 여유 디스크 공간을 먼저 확인합니다.
- **보안:** 상대가 보낸 브로드캐스트나 멀티캐스트 주소로는 더 이상 연결하지 않으며, 릴레이와 랑데부 서버는 브라우저 WebSocket을 거부하고 과도한 연결을 제한합니다. 또한 간접 의존성 url 크레이트를 2.5.9로 업데이트했습니다(RUSTSEC-2026-0592).

프로토콜은 그대로(v0)이므로 이전의 모든 버전과 함께 동작합니다. `totaldrop` 명령은 이제 0.2.0-beta.6입니다.

</details>

<details lang="zh-Hans">
<summary>简体中文</summary>

通过 IPv6 和家用路由器实现更多直连传输，传输期间阻止系统休眠，提供 Fedora 44 软件包，并加快取消与恢复速度。

- **更多直连路径:** 当双方设备都具备 IPv6 时，传输也会尝试 IPv6 直连路径，且不暴露由网卡硬件地址生成的地址。传输期间，TotalDrop 会向支持 PCP、NAT-PMP 或 UPnP 的路由器申请两分钟临时端口，传输中自动续期并在完成或退出时关闭（隐私模式下从不申请）。
- **传输期间保持唤醒:** 发送或接收进行时，TotalDrop 会请求系统不要因空闲而进入休眠（屏幕仍可调暗和锁定）。系统软件包使用 systemd-logind，Flatpak 使用桌面门户。
- **更快的停止与恢复:** 停止传输或关闭窗口会在片刻内通知对方设备并释放已映射的路由器端口；在回退到中继后直连恢复时，传输会立即提速继续而不再停滞。
- **Linux、Flatpak 与 Fedora 44:** Fedora 软件包现已面向 Fedora 44。Flatpak 命令行会将接收的文件保存到 ~/Downloads/TotalDrop，而非临时沙箱目录。Orca 等屏幕阅读器会播报每个传输步骤，KDE Plasma 中按 Enter 可打开聚焦卡片，打开文件夹支持路径中的 #、? 和 %，接收前会先检查可用磁盘空间。
- **安全性:** 设备不再连接对方提供的广播或组播地址，中继和会合服务器拒绝浏览器发起的 WebSocket 并限制滥用连接，同时将间接依赖 url 更新至 2.5.9（RUSTSEC-2026-0592）。

协议保持不变（v0），因此此版本可与所有早期版本互通。`totaldrop` 命令行现为 0.2.0-beta.6。

</details>

<details lang="zh-Hant">
<summary>繁體中文</summary>

透過 IPv6 與家用路由器實現更多直連傳輸，傳輸期間防止系統休眠，提供 Fedora 44 套件，並加快取消與恢復速度。

- **更多直連路徑:** 當雙方裝置皆具備 IPv6 時，傳輸也會嘗試 IPv6 直連路徑，且不揭露由網卡硬體位址產生的位址。傳輸期間，TotalDrop 會向支援 PCP、NAT-PMP 或 UPnP 的路由器申請兩分鐘臨時連接埠，傳輸中自動續期並在完成或離開時關閉（隱私模式下絕不申請）。
- **傳輸期間保持喚醒:** 傳送或接收進行時，TotalDrop 會請求系統不要因閒置而進入休眠（螢幕仍可變暗與鎖定）。系統套件使用 systemd-logind，Flatpak 使用桌面入口。
- **更快的停止與恢復:** 停止傳輸或關閉視窗會在片刻內通知對方裝置並釋放已對應的路由器連接埠；在退回中繼後直連恢復時，傳輸會立即繼續而不再停滯。
- **Linux、Flatpak 與 Fedora 44:** Fedora 套件現已改為針對 Fedora 44 建置。Flatpak 命令列會將收到的檔案儲存到 ~/Downloads/TotalDrop，而非暫時沙箱資料夾。Orca 等螢幕閱讀器會播報每個傳輸步驟，KDE Plasma 中按 Enter 可開啟聚焦卡片，開啟資料夾支援路徑中的 #、? 與 %，接收前也會先檢查可用磁碟空間。
- **安全性:** 裝置不再連線至對方提供的廣播或群播位址，中繼與會合伺服器拒絕瀏覽器發起的 WebSocket 並限制濫用連線，同時將間接相依套件 url 更新至 2.5.9（RUSTSEC-2026-0592）。

通訊協定維持不變（v0），因此此版本可與所有先前版本互通。`totaldrop` 命令列現為 0.2.0-beta.6。

</details>

<details lang="ar" dir="rtl">
<summary>العربية</summary>

المزيد من عمليات النقل المباشر عبر IPv6 وأجهزة التوجيه المنزلية، ومنع السكون أثناء النقل، وحزم Fedora 44، وإلغاء واستعادة أسرع.

- **اتصالات مباشرة:** عندما يمتلك الجهازان IPv6، تحاول عملية النقل أيضاً مسار IPv6 المباشر دون كشف العناوين المبنية من عنوان العتاد لبطاقة الشبكة. أثناء النقل يطلب TotalDrop من أجهزة التوجيه الداعمة لـ PCP أو NAT-PMP أو UPnP منفذاً مؤقتاً لدقيقتين ويجدده أثناء التشغيل ويغلقه عند الانتهاء أو الخروج (لا يُستخدم مطلقاً في وضع الخصوصية).
- **البقاء مستيقظاً أثناء النقل:** أثناء الإرسال أو الاستلام يطلب TotalDrop من النظام عدم الدخول في وضع السكون عند الخمول، مع السماح للشاشة بالخفوت والقفل. يستخدم systemd-logind في حزم النظام وبوابة سطح المكتب في Flatpak.
- **إيقاف واستعادة أسرع:** إيقاف النقل أو إغلاق النافذة يُعلم الجهاز الآخر فوراً ويحرر منافذ الموجه المفتوحة خلال لحظات؛ وعندما يعود الاتصال المباشر بعد التحول إلى المرحّل، يستأنف النقل سرعته فوراً دون توقف.
- **Linux وFlatpak وFedora 44:** تستهدف حزم Fedora الآن Fedora 44. تحفظ واجهة الأوامر في Flatpak الملفات المستلمة في ~/Downloads/TotalDrop بدلاً من مجلد مؤقت داخل الصندوق المعزول. تقرأ قارئات الشاشة مثل Orca كل خطوة، ويفتح Enter البطاقات المحددة في KDE Plasma، ويعالج فتح المجلد الرموز # و? و% في المسارات، ويُفحص توفر المساحة الحرة على القرص قبل الاستلام.
- **الأمان:** لم تعد الأجهزة تتصل بعناوين البث العام أو المتعدد التي يرسلها الطرف الآخر، وترفض خوادم الترحيل والالتقاء اتصالات WebSocket من المتصفحات وتحد من الاتصالات المسيئة، وجرى تحديث الاعتمادية url إلى 2.5.9 (RUSTSEC-2026-0592).

لم يتغير البروتوكول (v0)، لذا يعمل هذا الإصدار مع جميع الإصدارات السابقة. أصبح أمر `totaldrop` الآن 0.2.0-beta.6.

</details>

<details lang="fa" dir="rtl">
<summary>فارسی</summary>

انتقال‌های مستقیم بیشتر از طریق IPv6 و روترهای خانگی، جلوگیری از خواب رفتن سیستم هنگام انتقال، بسته‌های Fedora 44 و توقف و بازیابی سریع‌تر.

- **اتصال‌های مستقیم:** وقتی هر دو دستگاه IPv6 دارند، انتقال مسیر مستقیم IPv6 را نیز می‌آزماید بی‌آنکه نشانی‌های ساخته‌شده از نشانی سخت‌افزاری کارت شبکه را آشکار کند. در حین انتقال، TotalDrop از روترهای دارای PCP، NAT-PMP یا UPnP یک درگاه موقت دو دقیقه‌ای می‌خواهد، آن را در طول کار تمدید می‌کند و در پایان یا خروج می‌بندد (در حالت حریم خصوصی هرگز).
- **بیدار ماندن هنگام انتقال:** در زمان ارسال یا دریافت، TotalDrop از سیستم می‌خواهد هنگام بیکاری به حالت خواب نرود؛ صفحه نمایش همچنان می‌تواند کم‌نور و قفل شود. در بسته‌های سیستمی از systemd-logind و در Flatpak از درگاه میزکار استفاده می‌شود.
- **توقف و بازیابی سریع‌تر:** توقف انتقال یا بستن پنجره بی‌درنگ به دستگاه دیگر اطلاع می‌دهد و درگاه‌های باز روتر را در چند لحظه آزاد می‌کند؛ وقتی پس از افتادن روی رله اتصال مستقیم برمی‌گردد، انتقال بدون مکث ادامه می‌یابد.
- **Linux، Flatpak و Fedora 44:** بسته‌های Fedora اکنون برای Fedora 44 ساخته می‌شوند. خط فرمان Flatpak فایل‌های دریافتی را به‌جای پوشهٔ موقت جعبه‌شنی در ~/Downloads/TotalDrop ذخیره می‌کند. صفحه‌خوان‌هایی مانند Orca هر مرحله را می‌خوانند، کلید Enter کارت‌های متمرکز در KDE Plasma را باز می‌کند، باز کردن پوشه نشانه‌های #، ? و % در مسیرها را درست می‌فهمد و پیش از دریافت فضای خالی دیسک بررسی می‌شود.
- **امنیت:** دستگاه‌ها دیگر به نشانی‌های broadcast یا multicast طرف مقابل متصل نمی‌شوند، سرورهای رله و قرارملاقات اتصال‌های WebSocket مرورگر را رد کرده و اتصال‌های سوءاستفاده‌گر را محدود می‌کنند و وابستگی غیرمستقیم url به 2.5.9 به‌روز شد (RUSTSEC-2026-0592).

پروتکل تغییری نکرده است (v0)، بنابراین این نسخه با همهٔ نسخه‌های پیشین کار می‌کند. فرمان `totaldrop` اکنون 0.2.0-beta.6 است.

</details>

<details lang="he" dir="rtl">
<summary>עברית</summary>

יותר העברות ישירות דרך IPv6 ונתבים ביתיים, מניעת שינה במהלך העברה, חבילות ל-Fedora 44 וביטול והתאוששות מהירים יותר.

- **חיבורים ישירים:** כשלשני המכשירים יש IPv6, ההעברה מנסה גם נתיב IPv6 ישיר מבלי לחשוף כתובות שנוצרו מכתובת החומרה של כרטיס הרשת. במהלך העברה, TotalDrop מבקש מנתבים שתומכים ב-PCP, NAT-PMP או UPnP פורט זמני לשתי דקות, מחדש אותו תוך כדי עבודה וסוגר אותו בסיום או ביציאה (לעולם לא במצב פרטיות).
- **להישאר ער במהלך העברות:** בזמן שליחה או קבלה, TotalDrop מבקש מהמערכת לא להיכנס לשינה בחוסר פעילות, תוך מתן אפשרות למסך להתעמעם ולהינעל. בחבילות המערכת נעשה שימוש ב-systemd-logind וב-Flatpak בפורטל שולחן העבודה.
- **עצירה והתאוששות מהירות יותר:** עצירת העברה או סגירת החלון מודיעות מיד למכשיר השני ומשחררות את פורטי הנתב תוך רגעים; כשחיבור ישיר חוזר לאחר מעבר לממסר, ההעברה ממשיכה מיד ללא השהיה.
- **Linux, Flatpak ו-Fedora 44:** חבילות Fedora מיועדות כעת ל-Fedora 44. שורת הפקודה ב-Flatpak שומרת קבצים שהתקבלו ב-~/Downloads/TotalDrop במקום בתיקיית ארגז חול זמנית. קוראי מסך כמו Orca מקריאים כל שלב, Enter פותח כרטיסים ממוקדים ב-KDE Plasma, פתיחת תיקייה מטפלת בתווים #, ? ו-% בנתיבים, והמקום הפנוי בדיסק נבדק לפני קבלה.
- **אבטחה:** מכשירים כבר לא מחייגים לכתובות broadcast או multicast של הצד השני, שרתי הממסר והמפגש דוחים WebSocket מדפדפנים ומגבילים חיבורים פוגעניים, והתלות העקיפה url עודכנה לגרסה 2.5.9 (RUSTSEC-2026-0592).

הפרוטוקול ללא שינוי (v0), ולכן גרסה זו עובדת עם כל הגרסאות הקודמות. פקודת `totaldrop` היא כעת 0.2.0-beta.6.

</details>

<details lang="ur" dir="rtl">
<summary>اردو</summary>

IPv6 اور گھریلو راؤٹرز کے ذریعے مزید براہِ راست منتقلی، منتقلی کے دوران نیند روکنا، Fedora 44 پیکجز، اور تیز تر منسوخی و بحالی۔

- **براہِ راست رابطے:** جہاں دونوں آلات پر IPv6 ہو، منتقلی نیٹ ورک کارڈ کے ہارڈویئر پتے سے بنے پتے ظاہر کیے بغیر براہِ راست IPv6 راستہ بھی آزماتی ہے۔ منتقلی کے دوران TotalDrop ایسے راؤٹرز سے جو PCP، NAT-PMP یا UPnP فراہم کرتے ہیں دو منٹ کے لیے عارضی پورٹ مانگتا ہے، چلنے کے دوران تجدید کرتا ہے اور اختتام یا بند ہونے پر بند کر دیتا ہے (رازداری موڈ میں کبھی نہیں)۔
- **منتقلی کے دوران جاگتے رہنا:** بھیجنے یا وصول کرنے کے دوران TotalDrop سسٹم سے کہتا ہے کہ غیر فعالیت پر سلیپ میں نہ جائے، جبکہ اسکرین پھر بھی مدھم اور لاک ہو سکتی ہے۔ سسٹم پیکجز میں systemd-logind اور Flatpak میں ڈیسک ٹاپ پورٹل استعمال ہوتا ہے۔
- **تیز تر روکنا اور بحالی:** منتقلی روکنے یا ونڈو بند کرنے پر دوسرے آلے کو فوراً اطلاع ملتی ہے اور کھلے راؤٹر پورٹس لمحوں میں آزاد ہو جاتے ہیں؛ ریلے پر جانے کے بعد براہِ راست رابطہ واپس آتے ہی منتقلی بغیر رکے جاری ہو جاتی ہے۔
- **Linux، Flatpak اور Fedora 44:** Fedora پیکجز اب Fedora 44 کے لیے بنائے جاتے ہیں۔ Flatpak کمانڈ لائن موصولہ فائلیں عارضی سینڈ باکس فولڈر کے بجائے ~/Downloads/TotalDrop میں محفوظ کرتی ہے۔ Orca جیسے اسکرین ریڈر ہر مرحلہ پڑھتے ہیں، KDE Plasma پر Enter فوکس شدہ کارڈ کھولتا ہے، فولڈر کھولیں راستوں میں #، ? اور % سنبھالتا ہے، اور وصولی سے پہلے خالی ڈسک جگہ جانچی جاتی ہے۔
- **حفاظت:** آلات اب دوسرے فریق کے براڈکاسٹ یا ملٹی کاسٹ پتوں سے نہیں جڑتے، ریلے اور ملاقات سرور براؤزر WebSocket مسترد کرتے اور بے جا رابطوں پر حد لگاتے ہیں، اور بالواسطہ url انحصار 2.5.9 پر اپ ڈیٹ کر دیا گیا ہے (RUSTSEC-2026-0592)۔

پروٹوکول بدلا نہیں (v0)، اس لیے یہ ورژن پچھلے تمام ورژنز کے ساتھ کام کرتا ہے۔ `totaldrop` کمانڈ اب 0.2.0-beta.6 ہے۔

</details>
