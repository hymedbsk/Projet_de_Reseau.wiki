# Guide de configuration du serveur asterisk

***En faisant le make sample lors de l'installation, les fichiers se sont remplis de commentaire très utiles que nous conseillons vivement de lire mais pour faciliter la configuration il est recommandé de renomer les fichiers_originaux en fichier_backup en tapant : `mv chemin/vers/fichier_original chemin/vers/fichier_backup`***

## 1. sip.conf
***Ce fichier défini des configuration basique que nous avons quasi toute laissée par défaut***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/sip.conf`
```
[general]
context=public                  ; Contexte par défaut pour les appels entrants. 
language=fr                     ;Langue par defaut
allowoverlap=no                 ; Désactiver la prise en charge de la numérotation par chevauchement. 
udpbindaddr=0.0.0.0             ; Adresse IP à laquelle le socket d’écoute UDP doit être lié (0.0.0.0 à toutes les interfaces)
tcpenable=no                    ; Activer le serveur pour les connexions TCP entrantes (par défaut, non)
tcpbindaddr=0.0.0.0             ; Adresse IP à laquelle le serveur TCP doit se lier (0.0.0.0 à toutes les interfaces)
transport=udp                   ; Définition des transports par défaut.
srvlookup=yes                   ; Activer les recherches DNS SRV sur les appels sortants
videosupport=yes                ;supporte les vidéos
```
## 1. users.conf
***Ce fichier est utile à définir des utilisateurs***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/users.conf`
```


```
## 1. extensions.conf
***Ce fichier défini des configuration du comportement des connexions via le serveur asterisk***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/extensions.conf`

Voici les paramètres par défaut : 
```
;contexte par defaut
[general]
static=yes
writeprotect=no
clearglobalvars=no
```
Ensuite il s'agit de définir les contextes et les extensions qui vont être écris sous cette forme:
>[nom_du_contexte_spécifié_dans_users.conf]
[Les codes exposés dans ces guide proviennent de notre projet et sont adapté à notre contrainte. Veuillez suivre ce lien si vous avez du mal à adapter le code.](https://www.voip-info.org/)
>exten => extension_de_l’utilisateur_appelé, priorité, action(parametres_action)
```

```
## 1. voicemail.conf
***Ce fichier défini les configuration de la messagerie vocale***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/voicemail.conf`

```

```
## 1. iax.conf
***Ce fichier défini des configuration du canal qui permettrais une connexion à une autre entreprise***
* Pour éditer ce fichier, il suffit d'entrer la commande: `nano /etc/asterisk/iax.conf`

```

```