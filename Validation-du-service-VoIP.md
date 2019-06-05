Comment s’assurer qu’il fonctionne (procédure de validation)

# Guide de validation

>**ATTENTION ! SI VOUS UTILISEZ UNE MACHINE VIRTUELLE, PENSEZ A LA CONNECTER EN BRIDGE SUR LE PERIPHERIQUE WIRELESS**

## *Configuration des softphones*

### Installation
>Trouver un softphone supporté par votre OS. La procédure d'installation est la même que pour n'importe quel autre programme.

Nous avons choisis **mizudroid** pour les appareils **android** car il permet de changer d'utilisateur bien plus facilement et rapidement que **zoiper**. 

Sous **windows**, nous utilisons **x-lite** qui a une bonne réputaion et qui fonctionne sans problème notable. Nous n'avons pas eu besoin de plus mais il en existe d'autre.

### Configuration
>Pour configurer un utilisateur il nous faut 3 infos:
1. identifiant de l'utilisateur
  * se situe entre [] dans le fichier users.conf
2. l'adresse ip du serveur
  * taper : `ifconfig` dans un terminal *linux* ou `ipconfig` dans un terminal *windows*
  * Determiner
3. le mot de passe