Comment maintenir le service (mises à jour du serveur, ajout/retrait
d’utilisateur, modification du contenu, ...)

# Guide de maintenance
*Toujours mettre à jour le système*
```
apt update -y && apt upgrade -y 
```
## *Mise à jour des configuration*

### Ajouter un utilisateur
* Il est nécessaire de modifier le fichier `users.conf`. Pour ce faire,  il suffit d'entrer la commande: `nano /etc/asterisk/users.conf`

Ajouter un utilisateur en entrant vos infos sous le format décrit ci dessous:
>[302](template)
>fullname=CommDéplacement2
username=CommDéplacement2
secret=secret
mailbox = 132
context = commerciaux
### Modifier le comportement des connexions via le serveur
* Il est nécessaire de modifier le fichier `sip.conf`. Pour ce faire,  il suffit d'entrer la commande: `nano /etc/asterisk/sip.conf`


### Modifier les options de boite vocale
* Il est nécessaire de modifier le fichier `voicemail.conf`. Pour ce faire,  il suffit d'entrer la commande: `nano /etc/asterisk/voicemail.conf`


### Modifier le comportement des connexions externe
* Il est nécessaire de modifier le fichier `iax.conf`. Pour ce faire,  il suffit d'entrer la commande: `nano /etc/asterisk/iax.conf`


