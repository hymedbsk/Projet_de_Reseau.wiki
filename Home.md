# Bienvenue sur le wiki du projet d'administration réseau !

Nous sommes 3 étudiants en technologie de l'informatique: Ambroise Mostin, Hymed Boussaklatan et Souhaib Azzouz.
Notre but est de mettre à disposition des services pour une entreprise.

Ces services sont web, dns, mail et VoIP.
## Prérequis:
>ouvrir un terminal car toute instruction écrite dans des `blocs` sont à coller dans le terminal avec les permissions sudo. Veillez bien à avoir une connexion à l'Internet.

## Mode d'emploi 
Nous avons liée notre compte github à notre compte dockerhub, donc nos images se monte automatiquement.
Pour récupérer l'image il suffit de faire : 
```
Sudo docker pull hymedboussaklatan/dns2
```
Une fois l'images téléchargée il faut pouvoir démarrer le container :
```
Sudo docker run --name dnsContainer -d -it -p 53:53/tcp -p 53:53/udp hymedboussaklatan/dns2
```
Toujours vérifier si l'image est up :
```
 Sudo docker ps -a
```

## Liens 

>[Service DNS](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Service-DNS)
>>* [Installation](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Installation-du-service-DNS)  
>>* [Configuration](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Configuration-du-service-DNS)  
>>* [Maintenance](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Maintenance-du-service-DNS)  
>>* [Validation](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Validation-du-service-DNS)  
>>* [Troubleshooting](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Troubleshooting-du-service-DNS)  

>[Service Web](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Service-Web)
>>* [Installation](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Installation-du-service-Web)  
>>* [Configuration](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Configuration-du-service-Web)  
>>* [Maintenance](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Maintenance-du-service-Web)  
>>* [Validation](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Validation-du-service-Web)  
>>* [Troubleshooting](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Troubleshooting-du-service-Web)  

>[Service Mail](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Service-Mail)
>>* [Installation](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Installation-du-service-Mail)
>>* [Configuration](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Configuration-du-service-Mail)
>>* [Maintenance](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Maintenance-du-service-Mail)
>>* [Validation](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Maintenance-du-service-Mail)
>>* [Troubleshooting](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Maintenance-du-service-Mail)

>[Service VoIP](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Service-VoIP)  
>>* [Installation](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Installation-du-service-VoIP)  
>>* [Configuration](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Configuration-du-service-Web)  
>>* [Maintenance](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Maintenance-du-service-Web)  
>>* [Validation](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Validation-du-service-Mail)  
>>* [Troubleshooting](https://github.com/hymedbsk/Projet_de_Reseau/wiki/Troubleshooting-du-service-Mail)  



