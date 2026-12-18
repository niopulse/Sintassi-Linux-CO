# Manuale descrittivo — Sintassi dei comandi da terminale Linux/Bash

Guida veloce di ripasso sulla sintassi dei comandi da terminale: come è fatto un comando, le opzioni che contano davvero, esempi pratici e gli errori da non fare. Pensata per ripassare prima di un colloquio IT junior o quando un comando non ti viene in mente: cerchi la categoria, leggi sintassi ed esempio, e riparti.

> Regola d'oro: prima di eseguire un comando che modifica o cancella qualcosa, leggilo ad alta voce e chiediti "su cosa sto agendo?". Se non sai rispondere, fermati e controlla con `ls`, `pwd` o `--help`.

## Indice

1. [Struttura generale di un comando](#1-struttura-generale-di-un-comando)
2. [Navigazione e file](#2-navigazione-e-file)
3. [Permessi e proprietari](#3-permessi-e-proprietari)
4. [Ricerca e testo](#4-ricerca-e-testo)
5. [Processi e servizi](#5-processi-e-servizi)
6. [Rete](#6-rete)
7. [Dischi e sistema](#7-dischi-e-sistema)
8. [Utenti e sudo](#8-utenti-e-sudo)
9. [Pacchetti con apt](#9-pacchetti-con-apt)
10. [Archivi: tar e zip](#10-archivi-tar-e-zip)
11. [Redirezioni e pipe](#11-redirezioni-e-pipe)
12. [Variabili d'ambiente](#12-variabili-dambiente)
13. [Bash scripting base](#13-bash-scripting-base)
14. [Cron: attività programmate](#14-cron-attività-programmate)
15. [Comandi rapidi SSH, OpenSSL e PQC](#15-comandi-rapidi-ssh-openssl-e-pqc)
16. [Comandi da ricordare per colloquio IT junior](#16-comandi-da-ricordare-per-colloquio-it-junior)
17. [Checklist errori comuni](#17-checklist-errori-comuni)

---

## 1. Struttura generale di un comando

Quasi tutti i comandi seguono lo stesso schema:

```bash
comando [opzioni] [argomenti]
```

- **Comando**: il programma da eseguire (`ls`, `cp`, `systemctl`...).
- **Opzioni** (o flag): modificano il comportamento. Quelle corte hanno un trattino e una lettera (`-l`, `-a`), quelle lunghe due trattini e una parola (`--help`, `--all`). Le opzioni corte si possono unire: `ls -la` equivale a `ls -l -a`.
- **Argomenti**: gli oggetti su cui il comando agisce (file, cartelle, utenti, servizi...). Se non li specifichi, molti comandi agiscono sulla cartella corrente o leggono dallo standard input.

Esempio:

```bash
ls -la /home/antonio
#  │  │   └─ argomento: la cartella da elencare
#  │  └───── opzioni: -l (formato lungo) -a (anche i file nascosti)
#  └──────── comando
```

### Aiuto integrato: man e --help

| Comando | Cosa fa |
|---|---|
| `man ls` | Apre la pagina di manuale completa di `ls` (esci con `q`, cerca con `/parola`) |
| `ls --help` | Aiuto rapido: sintassi e opzioni in poche righe |
| `which ls` | Mostra il percorso del programma (`/usr/bin/ls`) |
| `type cd` | Dice se è un comando esterno, una funzione o un builtin della shell |
| `history` | Elenca i comandi già eseguiti (riusa con `!numero` o le frecce) |

```bash
man grep          # manuale completo
grep --help       # aiuto rapido
```

**Trucchi da ricordare**

- `Tab` completa nomi di file e comandi; premilo due volte per vedere le alternative.
- `Ctrl+C` interrompe il comando in corso, `Ctrl+Z` lo sospende, `Ctrl+L` pulisce lo schermo (come `clear`).
- I percorsi possono essere **assoluti** (`/home/antonio/documenti`, partono da `/`) o **relativi** (`documenti`, partono da dove sei). `.` è la cartella corrente, `..` quella sopra, `~` la tua home.
- Linux distingue maiuscole e minuscole: `File.txt` e `file.txt` sono due file diversi.
- Se un nome contiene spazi, mettilo tra virgolette: `cd "Mia Cartella"` oppure `cd Mia\ Cartella`.

---

## 2. Navigazione e file

### pwd, cd, ls — dove sono e cosa c'è

```bash
pwd                 # stampa la cartella corrente
cd /etc             # vai in /etc
cd ..               # sali di una cartella
cd ~                # vai nella home (anche solo: cd)
cd -                # torna alla cartella precedente
ls                  # elenca i file della cartella corrente
ls -la              # formato lungo + file nascosti
ls -lh /var/log     # dimensioni leggibili (K, M, G)
ls -lt              # ordina per data, dal più recente
```

Opzioni principali di `ls`: `-l` formato lungo (permessi, proprietario, dimensione, data), `-a` anche i nascosti (iniziano con `.`), `-h` dimensioni leggibili, `-t` ordina per tempo, `-r` ordine inverso, `-R` ricorsivo nelle sottocartelle.

Leggere una riga di `ls -l`:

```text
-rw-r--r-- 1 antonio antonio 2048 dic 18 10:00 appunti.txt
│└┬┘└┬┘└┬┘   └──────┘ └──────┘ └─┘
│ │  │  │    proprietario gruppo dimensione
│ │  │  └─ permessi degli altri (r--)
│ │  └──── permessi del gruppo (r--)
│ └─────── permessi del proprietario (rw-)
└───────── tipo: - file, d cartella, l link simbolico
```

### mkdir, touch — creare

```bash
mkdir progetti                  # crea una cartella
mkdir -p a/b/c                  # crea anche le cartelle intermedie
touch file.txt                  # crea un file vuoto (o aggiorna la data)
touch file1.txt file2.txt       # più file in una volta
```

### cp, mv — copiare e spostare

```bash
cp file.txt copia.txt           # copia un file
cp file.txt /tmp/               # copia nella cartella /tmp
cp -r cartella/ /backup/        # copia una cartella con tutto il contenuto
cp -i file.txt copia.txt        # chiede conferma se la destinazione esiste
mv vecchio.txt nuovo.txt        # rinomina
mv file.txt /tmp/               # sposta
```

Opzioni utili: `-r` ricorsivo (obbligatorio per le cartelle con `cp`), `-i` chiede conferma prima di sovrascrivere, `-v` mostra cosa sta facendo, `-u` copia solo se la sorgente è più recente.

### rm — cancellare (attenzione)

```bash
rm file.txt                     # cancella un file
rm -i file.txt                  # chiede conferma
rm -r cartella/                 # cancella cartella e contenuto
rm -rf cartella/                # cancella senza chiedere nulla
```

> ⚠️ **Pericolo**: `rm -rf` non chiede conferma e non esiste un cestino da terminale: quello che cancelli è perso. Prima di usarlo, controlla con `ls` cosa c'è dentro e verifica di essere nella cartella giusta con `pwd`. Mai eseguire `rm -rf /` o `rm -rf ~` — e diffida di chi te lo suggerisce "per velocizzare il PC".

### cat, less, head, tail — leggere i file

```bash
cat file.txt                    # stampa tutto il file
cat -n file.txt                 # con i numeri di riga
less file.txt                   # leggi scorrendo (q per uscire, / per cercare)
head file.txt                   # prime 10 righe
head -n 20 file.txt             # prime 20 righe
tail file.txt                   # ultime 10 righe
tail -n 50 /var/log/syslog      # ultime 50 righe di un log
tail -f /var/log/syslog         # segue il log in tempo reale (Ctrl+C per uscire)
```

Regola pratica: file corto → `cat`; file lungo → `less`; log da sorvegliare → `tail -f`.

### Altri comandi file utili

```bash
file documento.pdf              # che tipo di file è davvero
stat file.txt                   # dettagli: dimensione, date, permessi
ln -s /percorso/vero collegamento   # crea un link simbolico (scorciatoia)
echo "ciao"                     # stampa testo a schermo
```

---

## 3. Permessi e proprietari

Ogni file ha tre categorie di utenti — **proprietario (u)**, **gruppo (g)**, **altri (o)** — e tre permessi: **lettura (r=4)**, **scrittura (w=2)**, **esecuzione (x=1)**. Per le cartelle: `r` = elencare, `w` = creare/cancellare file dentro, `x` = entrarci.

### chmod — cambiare i permessi

Sintassi: `chmod [opzioni] permessi file`

```bash
chmod 755 script.sh     # proprietario rwx, gruppo r-x, altri r-x
chmod 644 documento.txt # proprietario rw-, gruppo r--, altri r--
chmod 600 chiave.pem    # solo il proprietario legge/scrive (chiavi SSH!)
chmod +x script.sh      # aggiunge l'esecuzione a tutti
chmod u+x script.sh     # aggiunge l'esecuzione solo al proprietario
chmod go-w file.txt     # toglie la scrittura a gruppo e altri
chmod -R 755 cartella/  # ricorsivo su cartella e contenuto
```

I numeri si sommano: `r=4`, `w=2`, `x=1`. Quindi `7=4+2+1=rwx`, `6=4+2=rw-`, `5=4+1=r-x`, `4=r--`, `0=---`. Le tre cifre sono sempre nell'ordine proprietario-gruppo-altri.

> ⚠️ **Pericolo**: `chmod 777` dà a chiunque lettura, scrittura ed esecuzione. Sembra risolvere i problemi di permessi, ma in realtà li nasconde e apre buchi di sicurezza. Se un file "non si apre", prima capisci chi deve leggerlo e dai solo quel permesso (di solito 644 per i file, 755 per cartelle e script, 600 per le chiavi private).

### chown — cambiare proprietario

```bash
sudo chown antonio file.txt            # cambia proprietario
sudo chown antonio:antonio file.txt    # proprietario e gruppo
sudo chown -R antonio:antonio cartella/  # ricorsivo
```

Di solito richiede `sudo`, perché solo root può cedere la proprietà di un file.

### umask — permessi di default

`umask` decide quali permessi vengono **tolti** ai nuovi file e cartelle. Con la umask comune `022`, i nuovi file nascono `644` e le cartelle `755`.

```bash
umask           # mostra la umask corrente (es. 0022)
umask 027       # più restrittiva: file 640, cartelle 750
```

---

## 4. Ricerca e testo

### find — trovare file

Sintassi: `find [dove] [criteri] [azione]`

```bash
find /home -name "*.txt"            # file .txt sotto /home
find . -type f -size +10M           # file più grandi di 10 MB da qui in giù
find /var/log -mtime -7             # modificati negli ultimi 7 giorni
find . -type d -name "backup"       # cartelle chiamate backup
find . -name "*.tmp" -delete        # trova e cancella (controlla prima senza -delete!)
find . -name "*.log" -exec ls -lh {} \;   # esegue un comando su ogni risultato
```

Criteri principali: `-name` nome (con `*` come jolly), `-iname` senza distinzione maiuscole, `-type f/d` file/cartelle, `-size` dimensione, `-mtime` giorni dalla modifica, `-user` proprietario, `-perm` permessi.

### grep — cercare dentro i file

Sintassi: `grep [opzioni] "testo" file`

```bash
grep "errore" app.log               # righe che contengono "errore"
grep -i "errore" app.log            # ignora maiuscole/minuscole
grep -r "TODO" progetti/            # cerca ricorsivamente in una cartella
grep -n "main" script.sh            # mostra i numeri di riga
grep -v "DEBUG" app.log             # righe che NON contengono DEBUG
grep -c "errore" app.log            # conta le righe corrispondenti
grep -E "errore|warning" app.log    # una parola o l'altra (regex estesa)
ps aux | grep ssh                   # filtra l'output di un altro comando
```

### sed — modificare testo al volo

Sintassi base: `sed 's/vecchio/nuovo/' file` (sostituisce la prima occorrenza per riga).

```bash
sed 's/http/https/' config.txt          # sostituisce e stampa, file intatto
sed 's/http/https/g' config.txt         # g = tutte le occorrenze
sed -i 's/http/https/g' config.txt      # -i modifica il file davvero
sed -n '5p' file.txt                    # stampa solo la riga 5
sed '1,10d' file.txt                    # stampa tutto tranne le righe 1-10
```

> ⚠️ Con `sed -i` il file viene riscritto: se hai dubbi, prima prova senza `-i` e guarda l'output, oppure fai una copia di backup (`cp config.txt config.txt.bak`).

### awk — colonne e campi

`awk` lavora per colonne: `$1` è la prima, `$2` la seconda, `$0` la riga intera, `NF` il numero di colonne.

```bash
awk '{print $1}' file.txt               # stampa la prima colonna
awk -F: '{print $1}' /etc/passwd        # separatore ":" → lista utenti
df -h | awk '{print $1, $5}'            # filesystem e percentuale usata
awk '$3 > 100 {print $0}' dati.txt      # righe dove la 3ª colonna > 100
```

### sort, uniq, wc, cut, tr, xargs

```bash
sort nomi.txt                   # ordina le righe
sort -n numeri.txt              # ordina come numeri (non come testo)
sort -r nomi.txt                # ordine inverso
uniq lista.txt                  # rimuove duplicati consecutivi (prima sort!)
sort lista.txt | uniq -c        # conta le occorrenze di ogni riga
wc -l file.txt                  # conta le righe (-w parole, -c byte)
cut -d: -f1 /etc/passwd         # prima colonna con separatore :
echo "ciao" | tr 'a-z' 'A-Z'    # trasforma minuscole in maiuscole
find . -name "*.txt" | xargs grep -l "parola"   # passa i file trovati a grep
```

`xargs` prende l'output di un comando e lo usa come argomenti di un altro: è il ponte quando una pipe da sola non basta, perché il comando successivo vuole argomenti e non input da tastiera.

---

## 5. Processi e servizi

### ps, top — cosa sta girando

```bash
ps aux                  # tutti i processi, con utente, CPU, memoria, comando
ps aux | grep nginx     # cerca un processo specifico
pgrep -a ssh            # PID e comando dei processi che contengono "ssh"
top                     # vista in tempo reale (q per uscire)
htop                    # come top ma più leggibile (se installato)
```

In `ps aux` le colonne che contano: **USER** chi lo esegue, **PID** l'identificativo del processo, **%CPU / %MEM** quanto consuma, **COMMAND** cosa sta girando.

### kill — fermare un processo

```bash
kill 1234               # chiede gentilmente di chiudersi (SIGTERM)
kill -9 1234            # chiusura forzata (SIGKILL), ultimo tentativo
killall firefox         # chiude tutti i processi con quel nome
```

Regola: prima `kill` normale, dai al programma il tempo di chiudersi bene; `kill -9` solo se non risponde, perché può lasciare file a metà scrittura.

### systemctl — gestire i servizi (systemd)

Sintassi: `systemctl [azione] [servizio]`

```bash
systemctl status ssh            # stato: attivo? da quando? ultimi log
systemctl start ssh             # avvia ora
systemctl stop ssh              # ferma ora
systemctl restart ssh           # riavvia
systemctl reload ssh            # ricarica la configurazione senza fermarlo
systemctl enable ssh            # avvio automatico al boot
systemctl disable ssh           # niente avvio automatico
systemctl enable --now ssh      # abilita E avvia subito
systemctl is-active ssh         # risponde solo active/inactive
systemctl list-units --type=service --state=running   # servizi in esecuzione
systemctl --failed              # servizi in errore
```

Concetto chiave: **start/stop** agiscono adesso, **enable/disable** decidono cosa succede al prossimo avvio. Un servizio può essere attivo ma non abilitato (parte solo a mano) o abilitato ma fermo (partirà al boot).

### journalctl — i log di sistema

```bash
journalctl -u ssh               # log del servizio ssh
journalctl -u ssh -n 50         # ultime 50 righe
journalctl -u ssh -f            # segue in tempo reale
journalctl -b                   # log dall'ultimo avvio
journalctl -b -1                # log dell'avvio precedente
journalctl -p err -b            # solo errori di questo avvio
journalctl --since "1 hour ago" # ultima ora (anche "today", "2026-12-18 10:00")
```

La coppia da ricordare per il troubleshooting: `systemctl status servizio` per lo stato, `journalctl -u servizio` per capire **perché** è in quello stato.

---

## 6. Rete

### ip — indirizzi e interfacce

```bash
ip a                    # indirizzi IP di tutte le interfacce
ip addr show eth0       # solo una interfaccia
ip route                # tabella di routing (il default gateway è "default via ...")
ip link                 # stato delle interfacce (up/down)
```

### ping — il primo test di connettività

```bash
ping 8.8.8.8            # raggiungo internet? (Ctrl+C per fermare)
ping -c 4 google.com    # solo 4 pacchetti, poi si ferma
ping 192.168.1.1        # raggiungo il router?
```

**Diagnosi classica**: `ping 8.8.8.8` funziona ma i siti non si aprono → il problema è quasi certamente il **DNS** (la rete c'è, manca la traduzione nome→IP). Verifica con `dig` o `nslookup`.

### ss — porte e connessioni

```bash
ss -tuln                # porte TCP/UDP in ascolto, numeri invece di nomi
ss -tulpn               # aggiunge il processo (serve sudo per vederli tutti)
ss -tn                  # connessioni TCP attive
ss -tuln | grep :22     # la porta 22 (SSH) è in ascolto?
```

Opzioni: `-t` TCP, `-u` UDP, `-l` solo in ascolto (listening), `-n` numeri, `-p` processo.

Porte da sapere a memoria: **22 SSH, 80 HTTP, 443 HTTPS, 3389 RDP** (desktop remoto Windows), 53 DNS, 25/587 SMTP (posta in uscita).

### curl e wget — scaricare e testare HTTP

```bash
curl https://example.com            # stampa la pagina a schermo
curl -I https://example.com         # solo gli header (status, server...)
curl -o file.zip https://sito/file.zip   # scarica salvando con quel nome
curl -L https://sito                # segue i redirect
wget https://sito/file.zip          # scarica nella cartella corrente
wget -c https://sito/grande.iso     # riprende un download interrotto
```

`curl -I` è il test rapido per "il sito risponde?": uno status `200` è OK, `301/302` è un redirect, `404` pagina non trovata, `500` errore del server.

### ssh, scp, rsync — macchine remote

```bash
ssh antonio@192.168.1.10            # login remoto
ssh -p 2222 antonio@server          # porta diversa dalla 22
ssh-keygen -t ed25519               # genera una coppia di chiavi
ssh-copy-id antonio@server          # installa la chiave pubblica sul server
scp file.txt antonio@server:/tmp/   # copia un file sul server
scp antonio@server:/var/log/app.log .   # scarica un file dal server
scp -r cartella/ antonio@server:/backup/  # copia ricorsiva
rsync -av cartella/ antonio@server:/backup/   # sincronizza (copia solo le differenze)
rsync -av --dry-run cartella/ /backup/        # anteprima: mostra cosa farebbe
```

`rsync` è lo strumento giusto per backup e sincronizzazioni ripetute: trasferisce solo ciò che è cambiato. Con `--dry-run` vedi l'elenco senza toccare nulla — usalo sempre prima di un `rsync` con `--delete`, che cancella dalla destinazione i file non più presenti nella sorgente.

### dig e nslookup — interrogare il DNS

```bash
dig google.com              # record A (IPv4) e dettagli della risposta
dig google.com MX           # record MX (server di posta)
dig +short google.com       # solo l'IP, risposta pulita
nslookup google.com         # alternativa più semplice
dig @8.8.8.8 google.com     # interroga un DNS specifico
```

---

## 7. Dischi e sistema

### df, du — spazio libero e occupato

```bash
df -h                   # spazio libero/occupato per filesystem
du -sh cartella/        # quanto pesa una cartella in totale
du -h --max-depth=1 /var    # peso delle sottocartelle di /var
du -sh * | sort -h      # cosa occupa spazio qui, dal più piccolo
```

`df` risponde a "il disco è pieno?", `du` a "chi sta occupando lo spazio?". Nel troubleshooting disco pieno: `df -h` per trovare il filesystem al 100%, poi `du` per scendere fino alla cartella colpevole (spesso `/var/log`).

### lsblk, mount — dischi e partizioni

```bash
lsblk                   # dischi e partizioni in albero, con punti di mount
lsblk -f                # aggiunge filesystem e UUID
mount                   # tutto ciò che è montato ora
sudo mount /dev/sdb1 /mnt/usb     # monta una partizione su una cartella
sudo umount /mnt/usb              # smonta (prima chiudi i file aperti lì)
blkid                   # UUID e tipo filesystem delle partizioni
```

> ⚠️ **Pericolo**: comandi come `dd`, `mkfs` e il partizionamento (`fdisk`, `parted`) distruggono i dati se puntati sul disco sbagliato. Prima di usarli, identifica il disco con `lsblk` (nome, dimensione, modello) e rileggi il comando. `dd if=... of=/dev/sdX` scrive byte grezzi: se `of=` è il disco di sistema, il sistema non parte più.

### free, uname, uptime, dmesg — stato della macchina

```bash
free -h                 # RAM usata/libera e swap
uname -a                # kernel, architettura, hostname
uname -r                # solo la versione del kernel
uptime                  # da quanto è accesa + carico medio (1/5/15 min)
hostname                # nome della macchina
who                     # chi è loggato ora
dmesg | tail -n 50      # messaggi del kernel (hardware, driver, errori)
dmesg -w                # segue i messaggi del kernel in tempo reale
lscpu                   # informazioni sulla CPU
lsusb                   # dispositivi USB collegati
```

Il carico medio in `uptime` va confrontato con il numero di core: load 4 su 4 core = macchina piena ma non in coda; load 8 su 4 core = processi in attesa.

---

## 8. Utenti e sudo

```bash
whoami                  # con che utente sto lavorando
id                      # UID, GID e gruppi dell'utente corrente
id antonio              # informazioni su un altro utente
groups                  # i miei gruppi
cat /etc/passwd         # elenco utenti (nome:password:UID:GID:home:shell)
cat /etc/group          # elenco gruppi e membri
sudo comando            # esegue un singolo comando come root
sudo -i                 # shell completa da root (usala con giudizio)
sudo useradd -m marco               # crea utente con la sua home
sudo useradd -m -s /bin/bash marco  # con shell Bash
sudo usermod -aG sudo marco         # aggiunge marco al gruppo sudo
sudo passwd marco                   # imposta/cambia la password di marco
passwd                              # cambia la mia password
sudo userdel -r marco               # cancella utente e la sua home
```

Note importanti:

- `usermod -aG` — la `-a` (append) è fondamentale: senza, **sostituisci** tutti i gruppi dell'utente con quello nuovo, e rischi di togliergli l'accesso a tutto il resto.
- Le modifiche ai gruppi valgono dal prossimo login.
- `sudo` chiede la **tua** password, non quella di root, e ricorda l'autenticazione per qualche minuto.
- Lavorare sempre da root è una cattiva abitudine: un `rm` sbagliato da utente normale fa danni limitati, da root fa danni totali.

---

## 9. Pacchetti con apt

Su Debian/Ubuntu il gestore pacchetti è `apt` (sotto c'è `dpkg` per i singoli file `.deb`).

```bash
sudo apt update                 # aggiorna l'elenco dei pacchetti disponibili
sudo apt upgrade                # aggiorna i pacchetti installati
sudo apt install htop           # installa un pacchetto
sudo apt remove htop            # rimuove (lascia i file di configurazione)
sudo apt purge htop             # rimuove tutto, configurazione compresa
sudo apt autoremove             # rimuove dipendenze non più necessarie
apt search editor               # cerca pacchetti per parola chiave
apt show htop                   # dettagli di un pacchetto
apt list --installed            # pacchetti installati
dpkg -l | grep ssh              # pacchetti installati che contengono "ssh"
dpkg -i pacchetto.deb           # installa un file .deb scaricato a mano
```

Ordine corretto: prima `apt update` (aggiorna il catalogo), poi `install`/`upgrade`. `apt clean` svuota la cache dei pacchetti scaricati: utile per recuperare spazio, non tocca i programmi installati.

---

## 10. Archivi: tar e zip

### tar — l'archivio classico Linux

Sintassi: `tar [opzioni] archivio.tar.gz [file...]`

| Opzione | Significato |
|---|---|
| `-c` | crea (create) |
| `-x` | estrae (extract) |
| `-t` | elenca il contenuto senza estrarre |
| `-v` | verboso: mostra i file mentre lavora |
| `-f` | il nome dell'archivio segue subito dopo |
| `-z` | compressione gzip (`.tar.gz`) |
| `-J` | compressione xz (`.tar.xz`, più lenta ma più piccola) |

```bash
tar -czf backup.tar.gz progetti/     # crea backup.tar.gz dalla cartella progetti
tar -xzf backup.tar.gz               # estrae nella cartella corrente
tar -tzf backup.tar.gz               # guarda cosa c'è dentro, senza estrarre
tar -xzf backup.tar.gz -C /tmp/      # estrae dentro /tmp
```

Trucco per ricordarle: **c**rea, **x**trae (extract), **t**abella dei contenuti — e `-f` va sempre attaccato al nome del file.

### zip e unzip

```bash
zip archivio.zip file1.txt file2.txt     # crea uno zip
zip -r archivio.zip cartella/            # zip ricorsivo di una cartella
unzip archivio.zip                       # estrae qui
unzip -l archivio.zip                    # elenca il contenuto
unzip archivio.zip -d /tmp/              # estrae in /tmp
gzip file.log                            # comprime in file.log.gz (originale rimosso)
gunzip file.log.gz                       # decomprime
```

---

## 11. Redirezioni e pipe

Ogni comando ha tre canali: **stdin** (input, di solito la tastiera), **stdout** (output normale), **stderr** (messaggi di errore).

```bash
comando > file.txt        # stdout su file (sovrascrive!)
comando >> file.txt       # stdout in coda al file (append)
comando 2> errori.txt     # solo gli errori su file
comando > tutto.txt 2>&1  # stdout e stderr insieme sullo stesso file
comando < input.txt       # legge l'input da file invece che da tastiera
comando > /dev/null       # butta via l'output
comando 2>/dev/null       # nasconde solo gli errori
```

> ⚠️ `>` sovrascrive senza chiedere: `echo ciao > file-importante.txt` cancella il contenuto precedente. Se vuoi aggiungere, usa `>>`.

### Pipe: l'output di uno diventa l'input dell'altro

```bash
ps aux | grep ssh                 # processi → filtra le righe con ssh
ls -la | wc -l                    # quanti file ci sono qui
cat /var/log/syslog | grep -i error | tail -n 20   # ultimi 20 errori
du -sh * | sort -h | tail -n 5    # le 5 cose più pesanti qui
history | grep ssh                # comandi passati che contengono ssh
```

La pipe `|` è il cuore del metodo Unix: tanti strumenti piccoli che fanno una cosa bene, collegati in catena. Nota: la pipe passa solo **stdout**; gli errori continuano ad andare a schermo (a meno di `2>&1`).

### tee — vedere e salvare insieme

```bash
comando | tee output.txt        # mostra a schermo E salva su file
comando | tee -a output.txt     # in append
```

---

## 12. Variabili d'ambiente

Le variabili d'ambiente sono coppie nome=valore che la shell passa ai programmi: dove cercare i comandi (`PATH`), la home (`HOME`), l'utente (`USER`), l'editor preferito (`EDITOR`).

```bash
echo $HOME              # valore di una variabile
echo $PATH              # cartelle dove la shell cerca i comandi
env                     # tutte le variabili d'ambiente
export EDITOR=nano      # crea/modifica e rende visibile ai programmi
NOME="Antonio"          # variabile solo per questa shell (niente spazi attorno a =)
echo "Ciao $NOME"       # uso: il $ richiama il valore
echo 'Ciao $NOME'       # virgolette singole: nessun $ espanso, testo letterale
unset NOME              # cancella la variabile
```

Dove renderle permanenti:

| File | Quando viene letto |
|---|---|
| `~/.bashrc` | a ogni nuova shell interattiva (terminale) |
| `~/.profile` | al login |
| `/etc/environment` | per tutti gli utenti (serve sudo) |

```bash
echo 'export EDITOR=nano' >> ~/.bashrc   # aggiungi in fondo al .bashrc
source ~/.bashrc                          # ricarica senza riaprire il terminale
```

Anche gli **alias** vivono nel `.bashrc`: `alias ll='ls -la'` crea la scorciatoia `ll`.

---

## 13. Bash scripting base

Uno script è un file di testo con comandi, reso eseguibile. La prima riga (`#!/bin/bash`, lo "shebang") dice al sistema con quale interprete eseguirlo.

```bash
#!/bin/bash
# Questo è un commento
echo "Ciao, mondo!"
```

```bash
chmod +x script.sh      # rendilo eseguibile
./script.sh             # eseguilo dalla cartella corrente
bash script.sh          # alternativa: non serve il permesso +x
```

### Variabili e argomenti

```bash
nome="Antonio"          # assegnazione: NIENTE spazi attorno a =
echo "Ciao $nome"       # uso con $
echo "Ciao ${nome}!"    # graffe quando il nome confina con altro testo
risultato=$(date)       # cattura l'output di un comando
echo "Oggi è: $risultato"
```

Variabili speciali:

| Variabile | Significato |
|---|---|
| `$0` | nome dello script |
| `$1`, `$2`, ... | primo, secondo argomento |
| `$@` | tutti gli argomenti |
| `$#` | numero di argomenti |
| `$?` | codice di uscita dell'ultimo comando (0 = ok) |
| `$$` | PID dello script |

```bash
#!/bin/bash
echo "Script: $0, argomenti: $#"
echo "Primo argomento: $1"
ls /cartella/inesistente
echo "Codice di uscita di ls: $?"    # diverso da 0: è andato male
```

### if — condizioni

```bash
if [ -f file.txt ]; then
    echo "Il file esiste"
else
    echo "Il file non esiste"
fi

if [ "$1" = "ciao" ]; then
    echo "Hai scritto ciao"
elif [ -z "$1" ]; then
    echo "Non hai scritto niente"
fi
```

Test più usati dentro `[ ]`: `-f` file esiste, `-d` cartella esiste, `-e` esiste (qualsiasi tipo), `-z` stringa vuota, `-n` stringa non vuota, `=` uguale (testo), `-eq` uguale (numeri), `-gt` maggiore, `-lt` minore. Attenzione agli spazi: `[ -f file ]` sì, `[-f file]` no.

### for e while — cicli

```bash
for file in *.txt; do
    echo "Elaboro $file"
done

for i in 1 2 3 4 5; do
    echo "Numero $i"
done

for arg in "$@"; do
    echo "Argomento: $arg"
done

contatore=0
while [ $contatore -lt 5 ]; do
    echo "Giro $contatore"
    contatore=$((contatore + 1))    # aritmetica con $(( ))
done
```

### Funzioni

```bash
saluta() {
    echo "Ciao, $1!"
}

saluta "Antonio"        # chiama la funzione con un argomento
saluta "Serena"
```

Dentro una funzione `$1`, `$2`, `$@` sono gli argomenti **della funzione**, non dello script.

### read — input dall'utente

```bash
read -p "Come ti chiami? " nome
echo "Piacere, $nome"
```

### Buone abitudini negli script

- Inizia con `set -e` per fermare lo script al primo errore (invece di continuare a fare danni).
- Metti le variabili tra virgolette doppie: `"$file"` gestisce i nomi con spazi, `$file` no.
- Controlla `$?` dopo i comandi critici, o usa `comando || echo "fallito"`.
- Prova lo script con `bash -x script.sh` per vedere ogni comando mentre viene eseguito (debug).

---

## 14. Cron: attività programmate

`cron` esegue comandi a orari stabiliti. Ogni utente ha la sua tabella (`crontab`).

```bash
crontab -e      # modifica le mie attività programmate
crontab -l      # elenca le mie attività
crontab -r      # cancella tutte le mie attività (attenzione!)
```

Ogni riga ha 5 campi di tempo + il comando:

```text
# ┌───────────── minuto (0-59)
# │ ┌─────────── ora (0-23)
# │ │ ┌───────── giorno del mese (1-31)
# │ │ │ ┌─────── mese (1-12)
# │ │ │ │ ┌───── giorno della settimana (0-7, 0 e 7 = domenica)
# │ │ │ │ │
  * * * * *  comando da eseguire
```

Esempi:

```text
0 7 * * *        /home/antonio/backup.sh        # ogni giorno alle 07:00
*/15 * * * *     /home/antonio/controllo.sh     # ogni 15 minuti
30 3 * * 1       /home/antonio/pulizia.sh       # lunedì alle 03:30
0 0 1 * *        /home/antonio/report.sh        # primo del mese a mezzanotte
```

Note pratiche: usa sempre **percorsi assoluti** nei comandi cron (l'ambiente è ridotto, `PATH` potrebbe non contenere ciò che ti aspetti); per salvare l'output aggiungi `>> /var/log/mio.log 2>&1` in fondo alla riga; scorciatoie comode: `@daily`, `@weekly`, `@reboot` (a ogni avvio).

---

## 15. Comandi rapidi SSH, OpenSSL e PQC

Per controllare quali algoritmi supporta la tua macchina — classici e post-quantum.

```bash
ssh -Q kex              # algoritmi di scambio chiavi supportati da OpenSSH
ssh -Q sig              # algoritmi di firma supportati
ssh -Q cipher           # cifrari simmetrici supportati
ssh -Q mac              # algoritmi MAC supportati
ssh -V                  # versione di OpenSSH
ssh -vvv utente@server  # connessione verbosa: debug passo passo
```

Nell'output di `ssh -Q kex` cerca nomi come `mlkem` o `sntrup`: indicano scambio chiavi **ibrido post-quantum** (classico + PQC insieme, es. `mlkem768x25519-sha256` o `sntrup761x25519-sha512`). Se non compaiono, la tua versione di OpenSSH è troppo vecchia o compilata senza supporto PQC.

```bash
openssl version                     # versione di OpenSSL
openssl list -kem-algorithms        # meccanismi di incapsulamento chiavi (OpenSSL 3.5+)
openssl list -signature-algorithms  # algoritmi di firma (OpenSSL 3.5+)
openssl s_client -connect sito:443  # testa una connessione TLS a mano
openssl x509 -in cert.pem -text -noout   # leggi un certificato
openssl genpkey -algorithm ED25519 -out chiave.pem   # genera una chiave
```

Formula da ricordare: **ML-KEM consegna la chiave, AES cifra, ML-DSA firma**. Lo scambio ibrido combina un algoritmo classico (es. X25519) con uno post-quantum (es. ML-KEM): la chiave di sessione deriva da entrambi, così se uno dei due viene rotto l'altro continua a proteggere. AES-256 non si sostituisce: Grover dimezza solo la sicurezza effettiva (256 → circa 128 bit), che resta più che sufficiente.

---

## 16. Comandi da ricordare per colloquio IT junior

Se dovessi sceglierne pochi da sapere a memoria, con sintassi ed esempio pronti da raccontare:

| Comando | A cosa serve | Esempio da citare |
|---|---|---|
| `ls -la` | Elencare file con permessi e nascosti | "Controllo permessi e proprietario di un file" |
| `cd`, `pwd` | Muoversi e sapere dove sei | Base di ogni sessione |
| `cp -r`, `mv`, `rm -i` | Copiare, spostare, cancellare con conferma | Gestione file sicura |
| `chmod 755` / `644` / `600` | Permessi script/file/chiavi | "Mai 777: do solo il permesso che serve" |
| `grep -r "testo" cartella/` | Cercare dentro i file | Trovare un errore o una configurazione |
| `find / -name "file" 2>/dev/null` | Trovare un file nel sistema | Nascondendo gli errori di permesso |
| `ps aux \| grep nome` | Trovare un processo | Primo passo se un programma è bloccato |
| `kill` / `kill -9` | Fermare un processo | Prima gentile, poi forzato |
| `systemctl status servizio` | Stato di un servizio | "È attivo? Da quando? È fallito?" |
| `journalctl -u servizio -n 50` | Log di un servizio | Capire **perché** non parte |
| `ip a`, `ip route` | IP e gateway della macchina | Diagnosi di rete base |
| `ping 8.8.8.8` vs `ping sito` | Rete o DNS? | "IP ok ma nomi ko = DNS" |
| `ss -tulpn` | Porte in ascolto e processi | "La 22/443 è aperta? Chi la usa?" |
| `dig +short sito` | Risoluzione DNS | Verificare cosa risponde il DNS |
| `curl -I https://sito` | Il sito risponde? | Status HTTP in un secondo |
| `df -h`, `du -sh cartella/` | Disco pieno: dove e chi | `df` trova il filesystem, `du` la cartella |
| `lsblk`, `mount` | Dischi, partizioni, mount | Montare un disco esterno |
| `free -h`, `uptime`, `top` | RAM, carico, processi pesanti | "La macchina è lenta: CPU, RAM o disco?" |
| `ssh utente@server`, `scp` | Accesso e copia remoti | Lavoro quotidiano sui server |
| `tar -czf` / `tar -xzf` | Creare/estrarre archivi | Backup rapidi |
| `sudo apt update && sudo apt upgrade` | Aggiornare il sistema | Manutenzione base |
| `tail -f /var/log/...` | Seguire un log dal vivo | Vedere gli errori mentre accadono |
| `ssh -Q kex` | Algoritmi di scambio chiavi SSH | Controllare il supporto ibrido PQC |

**Sequenza di troubleshooting da raccontare** (vale più del singolo comando): utente segnala "internet non va" → `ping` al gateway → `ping 8.8.8.8` → `ping` a un nome / `dig` → se l'IP risponde e il nome no, è DNS; se non risponde nemmeno il gateway, è rete locale (cavo, Wi-Fi, `ip a`). Stesso metodo per un servizio: `systemctl status` → `journalctl -u` → `ss -tulpn` per la porta → correggi e verifica.

---

## 17. Checklist errori comuni

- [ ] **Spazi attorno a `=`** nelle variabili: `nome = "Antonio"` è sbagliato, `nome="Antonio"` è giusto.
- [ ] **Dimenticare `-r`** copiando o cancellando cartelle: `cp cartella/ /tmp/` fallisce, serve `cp -r`.
- [ ] **`rm -rf` senza controllare** dove sei (`pwd`) e cosa c'è dentro (`ls`). Nessun cestino, nessuna conferma.
- [ ] **`chmod 777` per "risolvere"** un problema di permessi: nasconde la causa e crea un buco di sicurezza. 755 cartelle/script, 644 file, 600 chiavi.
- [ ] **Confondere `>` e `>>`**: il primo sovrascrive, il secondo aggiunge in coda.
- [ ] **`usermod -G` senza `-a`**: sostituisce tutti i gruppi dell'utente invece di aggiungerne uno.
- [ ] **Start vs enable** in systemctl: avviare ora non significa avvio automatico al boot (e viceversa). `enable --now` fa entrambi.
- [ ] **Cercare il DNS quando è la rete** (o viceversa): distingui con `ping` a IP vs `ping` a nome.
- [ ] **Variabili senza virgolette** negli script: `"$file"` gestisce gli spazi nei nomi, `$file` li spezza in più argomenti.
- [ ] **Percorsi relativi in cron**: usa sempre percorsi assoluti, l'ambiente di cron è ridotto.
- [ ] **`sed -i` senza prova**: prima guarda l'output senza `-i`, o fai una copia `.bak`.
- [ ] **Dimenticare `apt update`** prima di installare: il catalogo potrebbe essere vecchio o vuoto.
- [ ] **Lavorare sempre da root**: usa `sudo` per il singolo comando che lo richiede.
- [ ] **Non leggere l'errore**: il terminale di solito dice cosa non va ("permission denied", "no such file"). Leggilo prima di riprovare a caso.
- [ ] **Ignorare `man` e `--help`**: la risposta sulla sintassi esatta è quasi sempre a un `comando --help` di distanza.

---

*Manuale di ripasso personale — sintassi dei comandi da terminale Linux/Bash. Da affiancare ai manuali Linux, ServiceNow, Help Desk/SysAdmin e Crittografia PQC.*
