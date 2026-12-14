# Contexte CUB - BLOC3 Cybersécurité

## Situation 2 : paramétrage d'un pare-feu sur un site de l'entreprise

> 💡 Cliquez sur les flèches ▶ pour afficher les explications.

Se connecter depuis une interface IN et, sur un navigateur, entrer `10.0.0.254` (IP par défaut).

## 1) Installer les 3 VM (sans les services) et paramétrer leurs cartes réseaux

Dans Proxmox, pour les serveurs DNS et WEB/FTP, choisir la carte réseau correspondant au VLAN DMZ (82 dans notre cas, donc PROJET=R).

Copier les templates ou créer une VM → se rendre dans `/etc/network` → `sudoedit interfaces` (faire correspondre les paramètres réseaux à la maquette).

- WEB = `192.36.2.10`
- DNS = `192.36.2.20`

<details>
<summary><b>C'est quoi une DMZ ?</b></summary>

Une zone réseau à part pour les serveurs accessibles depuis Internet. Si l'un d'eux est piraté, le réseau interne reste protégé.
</details>


## 2) Renommer le pare-feu

Configuration → Nom du firewall → changer le nom.

![Nom du firewall](images/renommer.png)


## 5) Assurer le bon horodatage des évènements

![Date et heure](images/horodatage.png)


Entrer le bon fuseau horaire et cocher **Maintenir le firewall à l'heure** pour qu'il se synchronise aux serveurs NTP Stormshield.

<details>
<summary><b>C'est quoi le NTP ?</b></summary>

*Network Time Protocol* : le protocole qui met les équipements à la même heure (port UDP 123).
</details>


## 6) Pourquoi synchroniser tous les pare-feu de CUB sur les serveurs NTP Stormshield ?

Tous les pare-feu doivent être synchronisés sur la même heure. C'est primordial pour les logs : tous les évènements doivent être bien horodatés pour qu'il n'y ait aucun problème de surveillance.

## 7) Configurer les interfaces réseaux de l'appliance selon le schéma réseau logique

Configuration → Réseau → Interfaces : sortir les interfaces du bridge et entrer leurs IP (exemple avec la DMZ).

> ⚠️ Risque de déconnexion après la suppression du bridge (se mettre dans le bon réseau).

![Interfaces](images/interfaces.png)


<details>
<summary><b>C'est quoi un bridge ?</b></summary>

Des interfaces regroupées qui se comportent comme un seul réseau. On les sépare pour donner à chacune sa propre adresse et filtrer entre elles.
</details>


### Routage

Dans Réseau → Routage, entrer le prochain saut (créer un objet `RT_CUB` de type **machine**, et non routeur).

![Objet RT_CUB](images/routage-objet.png)


<details>
<summary><b>Prochain saut (next hop)</b></summary>

L'équipement suivant à qui le pare-feu envoie un paquet pour qu'il atteigne sa destination.
</details>


Ajouter une route pour le retour (passerelle = nouvel objet `L3_BARCELONE`, donc le switch de niveau 3).

![Routes statiques](images/routes.png)


<details>
<summary><b>Pourquoi une route de retour ?</b></summary>

Le pare-feu ne connaît pas le réseau local situé derrière le switch de niveau 3. La route lui indique par où envoyer les réponses.
</details>


## 8) Filtrage et NAT : appliquer la politique (10) Pass All

Cela évite des blocages ou des erreurs liés au filtrage.

![Politique Pass All](images/pass-all.png)


> ⚠️ Pass All laisse tout passer : à utiliser seulement pendant la configuration.

### NAT

Créer une nouvelle règle (masquerading), puis créer ou réutiliser un objet représentant votre réseau pour la source.

![Objet réseau](images/nat-objet.png)


<details>
<summary><b>C'est quoi le masquerading ?</b></summary>

Une forme de NAT : les adresses privées du réseau sont remplacées par l'adresse de sortie du pare-feu.
</details>


En sortie : source = `firewall_out`, destination = `any`.

![Règle NAT](images/nat-regle.png)


Mettre la règle sur **ON**, puis décocher ou mettre sur off toutes les options non utilisées.
