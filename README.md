Server mail cifrato con autenticazione SMTP , Guida passo passo per configurare un server di posta interno con Postfix, Dovecot 2.4.2, TLS/STARTTLS (certificato autofirmato con SAN), autenticazione SASL su porta 857, firewall UFW e backup automatico giornaliero con cron.

1. Configurazione hostname e risoluzione locale (/etc/hosts)
Il server deve conoscere il proprio nome completo (mail.aleazienda.local) e associarlo all'indirizzo IP statico 192.168.1.41.   # ->  PS: scegli il tuo indirizzo IP e il tuo nome.

sudo hostnamectl set-hostname mail.aleazienda.local

sudo nano /etc/hosts

Aggiungi questa riga (o verifica che sia presente senza conflitti):

192.168.1.41   mail.aleazienda.local   mail
    
- Verifica: esegui: 
    
hostname -f 

2. Installazione di Postfix, Dovecot e utilità, aggiorna i pacchetti e installa Postfix, Dovecot IMAP e mailutils:


sudo apt update && sudo apt install -y postfix dovecot-core dovecot-imapd mailutils

- Durante la configurazione guidata di Postfix:

  • Tipo di configurazione: seleziona Local only (oppure Internet Site). -> scegli quale preferisci

  • System mail name: inserisci aleazienda.local. -> il tuo nome 

3. Generazione del certificato autofirmato con SAN ,per evitare errori di certificato su Thunderbird quando ti colleghi tramite mail.aleazienda.local o 192.168.1.41, includi entrambi i valori nel campo SAN (subjectAltName):

sudo openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout /etc/ssl/private/aleazienda-local.key \                     # -> lo "/" serve per andare a capo 
  -out /etc/ssl/certs/aleazienda-local.crt \
  -subj "/C=IT/O=AleAzienda/CN=mail.aleazienda.local" \
  -addext "subjectAltName=DNS:mail.aleazienda.local,IP:192.168.1.41"

Imposta i permessi corretti sui file del certificato e della chiave privata:

sudo chown root:root /etc/ssl/certs/aleazienda-local.crt /etc/ssl/private/aleazienda-local.key

sudo chmod 0644 /etc/ssl/certs/aleazienda-local.crt

sudo chmod 0600 /etc/ssl/private/aleazienda-local.key

  - verifica

openssl x509 -in /etc/ssl/certs/aleazienda-local.crt -noout -text | grep -A1 "Subject Alternative Name"

Controlla che siano presenti sia DNS:mail.aleazienda.local sia IP Address:192.168.1.41. -> il tuo IP che hai messo all'inizio e il tuo nome 

5. Configurazione completa di Postfix (main.cf e master.cf)

A. Parametri principali e SASL (/etc/postfix/main.cf),Rimuovi eventuali parametri obsoleti duplicati prima di modificare il file:

sudo sed -i '/^smtpd_use_tls/d' /etc/postfix/main.cf

Apri il file di configurazione principale di Postfix:

sudo nano /etc/postfix/main.cf

Controlla che non ci siano parametri duplicati più in basso nel file (in particolare commenta con # eventuali doppioni di myorigin, come #myorigin = /etc/mailname) e imposta questi valori:

Ini, TOML
myhostname = mail.aleazienda.local
mydomain = aleazienda.local
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127.0.0.0/8, 192.168.1.0/24
inet_interfaces = all
inet_protocols = ipv4
home_mailbox = Maildir/

# TLS / STARTTLS
smtpd_tls_cert_file = /etc/ssl/certs/aleazienda-local.crt
smtpd_tls_key_file = /etc/ssl/private/aleazienda-local.key
smtpd_tls_security_level = may
smtpd_tls_auth_only = yes

# Autenticazione SASL tramite Dovecot
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
broken_sasl_auth_clients = yes



B. Servizio di invio autenticato su porta 857 (/etc/postfix/master.cf) ,apri /etc/postfix/master.cf:

sudo nano /etc/postfix/master.cf


Aggiungi in fondo al file il listener per la porta 857 con cifratura obbligatoria (STARTTLS) e autenticazione SASL richiesta (attenzione: le righe -o devono iniziare con almeno uno spazio):


857       inet  n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission-857
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_tls_auth_only=yes
  -o smtpd_sasl_security_options=noanonymous
  -o smtpd_sasl_type=dovecot
  -o smtpd_sasl_path=private/auth
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING


Allinea i permessi di resolv.conf nella chroot di Postfix, verifica la configurazione e riavvia il servizio:

sudo chown root:root /var/spool/postfix/etc/resolv.conf

sudo postfix check && sudo systemctl restart postfix
    • Verifiche:
        
   sudo postfix  -> check non deve restituire errori o warning.
  
   ss -tulpn | grep -E ':25|:857'  --> deve mostrare Postfix in ascolto su 0.0.0.0:25 e 0.0.0.0:857.
  
   openssl s_client -starttls smtp -connect 127.0.0.1:857 -quiet  -> deve mostrare il certificato CN = mail.aleazienda.local e, digitando EHLO test, rispondere con 250-AUTH PLAIN LOGIN.


Configurazione completa di Dovecot 2.4.2, modifica i file di configurazione di Dovecot 2.4.2 per usare Maildir, richiedere TLS/STARTTLS, accettare i nomi utente con o senza dominio, sottoscrivere automaticamente le cartelle speciali ed esporre il socket di autenticazione per Postfix.

Caselle in formato Maildir (/etc/dovecot/conf.d/10-mail.conf)

sudo nano /etc/dovecot/conf.d/10-mail.conf

Imposta maildir e commenta con # eventuali vecchie righe mbox predefinite più in basso:

Ini, TOML
mail_driver = maildir
mail_path = ~/Maildir
#mail_driver = mbox
#mail_path = %{home}/mail
#mail_inbox_path = /var/mail/%{user}

B. Crittografia TLS in Dovecot 2.4 (/etc/dovecot/conf.d/10-ssl.conf)

sudo nano /etc/dovecot/conf.d/10-ssl.conf

Imposta la sintassi di Dovecot 2.4 (ssl_server_cert_file e ssl_server_key_file):

Ini, TOML
ssl = required
ssl_server_cert_file = /etc/ssl/certs/aleazienda-local.crt
ssl_server_key_file = /etc/ssl/private/aleazienda-local.key

C. Autenticazione e formato username (/etc/dovecot/conf.d/10-auth.conf)

sudo nano /etc/dovecot/conf.d/10-auth.conf

Imposta meccanismi e formato username (con ssl = required, l'autenticazione avviene solo su connessione cifrata):

Ini, TOML
auth_mechanisms = plain login
auth_username_format = %{user | username}

D. Socket di autenticazione SASL per Postfix (/etc/dovecot/conf.d/10-master.conf)

sudo nano /etc/dovecot/conf.d/10-master.conf

Configura il blocco service auth (assicurandoti che tutte le parentesi graffe { e } siano bilanciate):

Ini, TOML
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
}


E. Creazione e sottoscrizione automatica cartelle speciali (/etc/dovecot/conf.d/15-mailboxes.conf)

sudo nano /etc/dovecot/conf.d/15-mailboxes.conf,imposta questo blocco per abilitare auto = subscribe sulle cartelle principali:

Ini, TOML
namespace inbox {
  inbox = yes
  mailbox Drafts {
    auto = subscribe
    special_use = \Drafts
  }
  mailbox Junk {
    auto = subscribe
    special_use = \Junk
  }
  mailbox Trash {
    auto = subscribe
    special_use = \Trash
  }
  mailbox Sent {
    auto = subscribe
    special_use = \Sent
  }
  mailbox "Sent Messages" {
    special_use = \Sent
  }
}


F. Controllo sintassi e riavvio Dovecot

sudo doveconf -n > /dev/null && sudo systemctl restart dovecot
    • Verifiche:
  
Esegui "sudo doveconf mail_driver mail_path ssl ssl_server_cert_file ssl_server_key_file" - > e controlla che restituisca maildir, ~/Maildir, required e i percorsi del certificato e della chiave.

Esegui "ls -la /var/spool/postfix/private/auth" - > e verifica che il socket esista con permessi srw-rw---- (postfix:postfix).

7. Creazione utenti e test da terminale,crea gli utenti di posta senza accesso shell interattivo (nologin) e imposta una password per ciascuno:
8. 
sudo adduser --shell /usr/sbin/nologin mario
sudo adduser --shell /usr/sbin/nologin luca   --> scegli i tuoi nomi da inserire come vuoi 
sudo adduser --shell /usr/sbin/nologin marco

Invia un messaggio di prova da mario a luca@aleazienda.local:

sudo -u mario bash -c 'echo "Ciao Luca, test posta interna cifrata!" | mail -s "Test" luca@aleazienda.local'
     
  Verifica: esegui "sudo ls -la /home/luca/Maildir/new/ " -> e verifica che sia presente il file del messaggio consegnato.

9. Configurazione client su Thunderbird (IMAP 143 + SMTP autenticato 857)

Sui PC client della rete 192.168.1.0/24:
    
  1. Apri Thunderbird → Impostazioni account → Operazioni account → Aggiungi account di posta.
  2. Inserisci Nome completo (es. Luca), Indirizzo email (luca@aleazienda.local) e Password, poi clicca su Configurazione manuale (ignorando il messaggio che la ricerca automatica non trova il server .local).
  3. Compila i campi come segue:

Sezione	Campo	Valore da inserire

Server in entrata	Protocollo	IMAP

Server in entrata	Server	mail.aleazienda.local (oppure 192.168.1.41)

Server in entrata	Nome utente	luca (oppure luca@aleazienda.local)

Server in entrata	Metodo di autenticazione	Password normale

Server in entrata	Sicurezza della connessione	STARTTLS

Server in entrata	Porta	143

Server in uscita	Server	mail.aleazienda.local (oppure 192.168.1.41)

Server in uscita	Stesso nome utente del server in entrata	Spuntato (luca o luca@aleazienda.local)

Server in uscita	Metodo di autenticazione	Password normale

Server in uscita	Sicurezza della connessione	STARTTLS

Server in uscita	Porta	857
    4. Clicca su Connetti e conferma l'eccezione permanente per il certificato autofirmato locale (mail.aleazienda.local).
    5. Fai clic destro sull'account nella barra laterale → Sottoscrivi... → Aggiorna → OK per sincronizzare Posta in arrivo, Posta inviata, Bozze, Cestino e Spam.
    6. Verifica finale nei log del server: dopo aver inviato una mail di prova da Thunderbird, esegui sul server:


sudo grep -E "857|sasl_username" /var/log/mail.log | tail -n 10

Controlla che compaiano postfix/submission-857/smtpd, starttls=1, sasl_method=PLAIN e sasl_username=<utente>.

10. Regole firewall (UFW) , crea lo script firewall.sh:

sudo nano firewall.sh

Incolla questo contenuto:

Bash
#!/bin/bash

# Gestione remota SSH
sudo ufw allow 22/tcp

# Porte del server mail
sudo ufw allow 143/tcp   # IMAP (STARTTLS)
sudo ufw allow 857/tcp   # SMTP autenticato (STARTTLS)
sudo ufw allow 25/tcp    # SMTP standard (se serve)

# Attiva firewall e mostra stato
sudo ufw --force enable
sudo ufw status

Rendi eseguibile lo script e lancialo:

sudo chmod +x firewall.sh

avvia: 

./firewall.sh

9. Backup automatico e ripristino,crea la cartella di destinazione e lo script di backup in /usr/local/sbin/backup-mail.sh:

sudo mkdir -p /var/backups/mail

sudo nano /usr/local/sbin/backup-mail.sh

Incolla questo contenuto:

#!/bin/bash

DATA=$(date +%F)
DEST="/var/backups/mail/mail-$DATA.tar.gz"

tar -czf "$DEST" \
  /etc/postfix \
  /etc/dovecot \
  /etc/ssl/certs/aleazienda-local.crt \
  /etc/ssl/private/aleazienda-local.key \
  /home/*/Maildir

echo "Backup completato: $DEST"

Rendi eseguibile lo script e fai un primo test manuale:

sudo chmod +x /usr/local/sbin/backup-mail.sh

sudo /usr/local/sbin/backup-mail.sh

ls -lh /var/backups/mail/
    • Verifica: controlla che l'archivio includa configurazioni, certificati e caselle con:

tar -tzf /var/backups/mail/mail-YYYY-MM-DD.tar.gz | grep -E 'Maildir/|aleazienda-local'

Pianificazione giornaliera con cron ,apri il crontab di root (sudo crontab -e) e aggiungi l'esecuzione notturna alle 02:00 con salvataggio del log:

0 2 * * * /usr/local/sbin/backup-mail.sh >> /var/log/mail-backup.log 2>&1

Verifica: "sudo crontab -l" ->  mostra la riga 0 2 * * * e, dopo un'esecuzione (anche di prova temporanea a +2 minuti), /var/log/mail-backup.log riporta Backup completato: /var/backups/mail/mail-YYYY-MM-DD.tar.gz.

Ripristino rapido : 

sudo systemctl stop postfix dovecot

sudo tar -xzf /var/backups/mail/mail-YYYY-MM-DD.tar.gz -C /

sudo systemctl start dovecot postfix






script 

cd /var/backups/mail/

crea la cartella : 
   
sudo mkdir scripts 
   
vai alla cartella : 

cd scripts/

apri con un editor di testo : 

sudo nano healthcheck.sh 

incolla : 

#!/bin/bash

echo "--- Servizi ---"
systemctl is-active postfix dovecot
sudo postfix check && sudo doveconf -n >/dev/null && echo "Config OK"

echo "--- Porte ---"
ss -tln | grep -E ':25|:143|:857'

echo "--- Certificato SAN ---"
openssl x509 -in /etc/ssl/certs/aleazienda-local.crt -noout -text | grep -A1 "Subject Alternative Name"
openssl x509 -in /etc/ssl/certs/aleazienda-local.crt -noout -enddate

echo "--- Ultimo backup ---"

chiudi ->  ctrl + o e ctrl +x 

controlla : 

ls -lh /var/backups/mail/ | tail -n 2

avviamo il tutto : 

sudo chmod +x scripts/healthcheck.sh

dai i permessi di eseguzione : 

sudo chmod +x healthcheck.sh

avvia lo script : 

./healthcheck.sh
   
cambia :    

sudo chown root:root /var/spool/postfix/etc/resolv.conf
