## TODO configuratie Centos7 WESP client    

### Verwijderen sotware
  - Verwijderen sotware: vinagre / empathy / cheese / totem / gnome-boxes / gnome-software / gnome-disk-utility

### Installeren software
  - installeer alacarte, htop, nmon, mc 

### Enable VI syntax Highlighting
  - add "alias vi=vim" >> /etc/profile

### Disable vnc password
  - Uitschakelen wachtwoord VNC (/etc/gdm/Init/Default onderaan) service gdm restart na aanpassing.

### Toevoegen san koppeling in/etc/fstab  
   //10.64.72.15/SAN01 /mnt/san cifs user=*********,pass=*********,noserverino,nounix,ro 0 0

### Add program directory  
  - directory /usr/local/wesp aanmaken en bestanden copieren daarna chown wesp:wesp -R *
  - iconen naar desktop kopiëren en wijzigen uitschakelen met chmod xxx -w

###  crontabs user wesp voor bestand opschoning.
  0 09 * * * find /usr/local/wesp/wesp3/wesp_client/log -name '*log*' -mtime +7 -exec gzip "{}" \; > /dev/null 2>&1  
 30 09 * * * find /usr/local/wesp/wesp3/wesp_client/log -name '*log*' -mtime +60 -exec rm "{}" \; > /dev/null 2>&1  

**Extra crontab voor de DOR**  
 0 10 * * * find /usr/local/wesp/wesp3/wesp_client_acc/log -name '*log*' -mtime +7 -exec gzip "{}" \; > /dev/null 2>&1  
30 10 * * * find /usr/local/wesp/wesp3/wesp_client_acc/log -name '*log*' -mtime +60 -exec rm "{}" \; > /dev/null 2>&1  
 0 11 * * * find /usr/local/wesp/wesp3/wesp_client_sim/log -name '*log*' -mtime +7 -exec gzip "{}" \; > /dev/null 2>&1  
30 10 * * * find /usr/local/wesp/wesp3/wesp_client_sim/log -name '*log*' -mtime +60 -exec rm "{}" \; > /dev/null 2>&1  

### Optimize User space
 - Autologin bij user wesp instellen
 - Screen always on bij energiebeheer
 - Menu application bijwerken met alacarte (verwijder ongewenste entries)
 - Voeg Terminal Icon toe met root functionaliteit
 - Belgisch toetsenbord toevoegen
 - Lock screen uitschakelen vi All Settings / Power &  in APPLICATIONS -> SYSTEM TOOLS -> SETTINGS -> PRIVACY -> SCREEN LOCK?

### Add Printers  
  - Konika Minolta 10.64.60.90 poort 9100  
  - Generic PostScript level 2 Printer
  - media size A4 instellen