# BLOC 2 – Situation 5 – Installation du service Active Directory

*Crys Boisseau 901*

## Table des matières

- [Récapitulatif de l'environnement](#récapitulatif-de-lenvironnement)
- [Partie 1 – Installation des services ADDS](#partie-1--installation-des-services-adds)
  1. [Installer le rôle Active Directory Domain Services](#1-installer-le-rôle-active-directory-domain-services-en-powershell-depuis-wac)
  2. [Installer le rôle DNS](#2-installer-le-rôle-dns)
  3. [Ajouter une nouvelle forêt](#3-ajouter-une-nouvelle-forêt-correspondant-à-votre-nom-de-domaine--localbarcelonecubsioplcfr-pour-lagence-de-barcelone)
- [Partie 2 – Installation de RSAT pour le paramétrage de l'AD](#partie-2--installation-de-rsat-remote-server-administration-tools-pour-le-paramétrage-de-lad)
  4. [Installer RSAT sur WAC](#4-installer-rsat-sur-wac-pour-la-gestion-des-serveurs-ad-dns-dhcp-et-gpo)
  5. [Intégrer le serveur WAC au domaine](#5-intégrer-le-serveur-wac-au-domaine-pour-pouvoir-utiliser-la-gestion-de-lad-avec-rsat)
- [Partie 3 – Intégration du DHCP failover dans Active Directory](#partie-3--intégration-du-dhcp-failover-dans-active-directory)
  6. [Intégrer les serveurs DHCP au domaine et autoriser le service DHCP](#6-intégrer-les-serveurs-serveurdhcp0-et-serveurdhcp1-au-domaine-et-autoriser-le-service-dhcp)

---

## Récapitulatif de l'environnement

> Les informations ci-dessous sont reprises des captures du document, pour les avoir sous les yeux dès le départ.

| Élément | Valeur |
|---|---|
| Domaine / forêt | `local.barcelone.cub.sioplc.fr` |
| Contrôleur de domaine | ServeurAD1 (connexion avec le compte local `adm-srv-01`) |
| Serveur d'administration | ServeurWAC2 (console WAC) |
| Serveur DHCP 0 | `dhcp0.local.barcelone.cub.sioplc.fr` — `192.168.2.3` |
| Serveur DHCP 1 | `dhcp1.local.barcelone.cub.sioplc.fr` — `192.168.2.4` |

---

## Partie 1 – Installation des services ADDS :

### 1. Installer le rôle Active Directory Domain Services (en PowerShell depuis WAC) :

Connexion PowerShell depuis WAC à `serveurad1` (utilisateur : `.\adm-srv-01`).

```powershell
[serveurad1]: PS C:\Users\Administrateur\Documents> Install-WindowsFeature -Name AD-Domain-services -IncludeManagementTools
```

Une première tentative a renvoyé une erreur indiquant que le nom de la fonctionnalité n'existait pas :

```
FullyQualifiedErrorId : NameDoesNotExist,Microsoft.Windows.ServerManager.Commands.AddWindowsFeatureCommand

Success Restart Needed Exit Code      Feature Result
------- -------------- ---------      --------------
False   No             InvalidArgs    {}
```

> Le nom exact de la fonctionnalité est `AD-Domain-Services`.

### 2. Installer le rôle DNS :

```powershell
[serveurad1]: PS C:\Users\Administrateur\Documents> Install-WindowsFeature -Name DNS -IncludeManagementTools
```

### 3. Ajouter une nouvelle forêt correspondant à votre nom de domaine – local.barcelone.cub.sioplc.fr (pour l'agence de Barcelone…) :

```
[serveurad1]: PS C:\Users\Administrateur\Documents> Install-ADDSForest

applet de commande Install-ADDSForest à la position 1 du pipeline de la commande
Fournissez des valeurs pour les paramètres suivants :
DomainName: local.barcelone.cub.sioplc.fr
AVERTISSEMENT : Un script ou une application sur l'ordinateur distant SERVEURAD1 envoie une demande d'invite. Une fois
celle-ci affichée, avez confiance dans l'ordinateur distant et l'application ou le script qui demandent les données.
SafeModeAdministratorPassword: *************
AVERTISSEMENT : Un script ou une application sur l'ordinateur distant SERVEURAD1 envoie une demande d'invite. Une fois
celle-ci affichée, avez confiance dans l'ordinateur distant et l'application ou le script qui demandent les données.
Confirmer SafeModeAdministratorPassword: *************

Le serveur cible sera configuré en tant que contrôleur de domaine et redémarré à la fin de cette opération.
Voulez-vous continuer en procédant à cette opération ?
[O] Oui  [T] Oui pour tout  [N] Non  [U] Non pour tout  [?] Aide (la valeur par défaut est « O ») : o
AVERTISSEMENT : Il est impossible de créer une délégation pour ce serveur DNS car la zone parente faisant autorité est
introuvable ou elle n'exécute pas le serveur DNS Windows. Si vous effectuez l'intégration à une infrastructure DNS
existante, vous devez manuellement créer une délégation avec ce serveur DNS dans la zone parente pour activer une
résolution de noms fiable en dehors du domaine.

Message                              Context          RebootRequired  Status
-------                              -------          --------------  ------
L'opération s'est déroulée avec succès. DCPromo.General.3        False  Success
```

> L'avertissement sur la délégation DNS est attendu : la zone parente (`barcelone.cub.sioplc.fr`) est gérée par le serveur DNS faisant autorité (ns0) et non par un serveur DNS Windows.

---

## Partie 2 – Installation de RSAT (Remote Server Administration Tools) pour le paramétrage de l'AD :

### 4. Installer RSAT sur WAC pour la gestion des serveurs AD, DNS, DHCP et GPO :

Depuis une console PowerShell administrateur sur le serveur WAC :

```
PS C:\WINDOWS\system32> Get-WindowsCapability -Online | Where-Object Name -like "RSAT*" | Add-WindowsCapability -Online
PS C:\WINDOWS\system32>
```

Vérification et installation des outils par fonctionnalité :

```powershell
Get-WindowsFeature RSAT*
Install-WindowsFeature RSAT-AD-Tools
Install-WindowsFeature RSAT-DNS-Server
Install-WindowsFeature RSAT-DHCP
Install-WindowsFeature GPMC
```

Import des modules correspondants :

```powershell
Import-Module ActiveDirectory
Import-Module DnsServer
Import-Module DhcpServer
Import-Module GroupPolicy
```

### 5. Intégrer le serveur WAC au domaine pour pouvoir utiliser la gestion de l'AD avec RSAT :

Modification du nom ou du domaine de l'ordinateur :

| Paramètre | Valeur |
|---|---|
| Nom de l'ordinateur | ServeurWAC2 |
| Nom complet de l'ordinateur | ServeurWAC2 |
| Membre d'un | Domaine : `local.barcelone.cub.sioplc.fr` |

Vérification de la configuration IP après l'intégration :

```
Configuration IP de Windows

   Nom de l'hôte . . . . . . . . . . : ServeurWAC2
   Suffixe DNS principal . . . . . . : local.barcelone.cub.sioplc.fr
   Type de noeud. . . . . . . . . . . : Hybride
   Routage IP activé . . . . . . . . : Non
   Proxy WINS activé . . . . . . . . : Non
   Liste de recherche du suffixe DNS.: local.barcelone.cub.sioplc.fr
```

---

## Partie 3 – Intégration du DHCP failover dans Active Directory :

### 6. Intégrer les serveurs ServeurDHCP0 et ServeurDHCP1 au domaine et autoriser le service DHCP :

Les serveurs Core rejoignent le domaine avec l'outil `sconfig` (option « Domaine ou groupe de travail ») :

**ServeurDHCP0 :**

```
SConfig: Windows Server 2025 Standard, SERVEURDHCP0

Changer l'appartenance au domaine ou groupe de travail

Actuel groupe de travail : WORKGROUP

Souhaitez-vous adhérer à un (D)omaine ou Groupe de (t)ravail? (Vide = annuler): D
Nom de domaine à joindre (Vide = annuler): local.barcelone.cub.sioplc.fr
Spécifier un domaine\utilisateur autorisé: (Vide = annuler): adm-srv-01
Mot de passe de adm-srv-01: ***********
Vous rejoignez local.barcelone.cub.sioplc.fr... Merci de patienter.
AVERTISSEMENT : Les modifications seront prises en compte après le redémarrage de l'ordinateur SERVEURDHCP0.
Vous avez correctement rejoint le domaine.
Voulez-vous modifier le nom de l'ordinateur avant de redémarrer ? (O)ui ou (N)on:
```

**ServeurDHCP1 :**

```
SConfig: Windows Server 2025 Standard, SERVEURDHCP1

Changer l'appartenance au domaine ou groupe de travail

Actuel groupe de travail : WORKGROUP

Souhaitez-vous adhérer à un (D)omaine ou Groupe de (t)ravail? (Vide = annuler): D
Nom de domaine à joindre (Vide = annuler): local.barcelone.cub.sioplc.fr
Spécifier un domaine\utilisateur autorisé: (Vide = annuler): adm-srv-01
Mot de passe de adm-srv-01: ***********
Vous rejoignez local.barcelone.cub.sioplc.fr... Merci de patienter.
AVERTISSEMENT : Les modifications seront prises en compte après le redémarrage de l'ordinateur SERVEURDHCP1.
Vous avez correctement rejoint le domaine.
Voulez-vous modifier le nom de l'ordinateur avant de redémarrer ? (O)ui ou (N)on:
```

Il faut **créer des utilisateurs pour dhcp0 et dhcp1** afin qu'ils puissent s'ajouter aux serveurs DHCP autorisés dans l'AD.

**Autorisation du serveur DHCP dans l'AD (compte `dhcp0`, puis `dhcp1`) :**

```
PS C:\Users\dhcp0> Add-DhcpServerInDC -DnsName "dhcp0.local.barcelone.cub.sioplc.fr" -IpAddress 192.168.2.3
AVERTISSEMENT : Le serveur DHCP dhcp0.local.barcelone.cub.sioplc.fr avec l'adresse IP 192.168.2.3 a été correctement
autorisé dans Active Directory. L'initialisation de la vérification d'autorisation a échoué sur le serveur DHCP.
Erreur : Le serveur RPC n'est pas disponible. (1722).
```

```
PS C:\Users\dhcp1> Add-DhcpServerInDC -DnsName "dhcp1.local.barcelone.cub.sioplc.fr" -IpAddress 192.168.2.4
AVERTISSEMENT : Le serveur DHCP dhcp1.local.barcelone.cub.sioplc.fr avec l'adresse IP 192.168.2.4 a été correctement
autorisé dans Active Directory. L'initialisation de la vérification d'autorisation a échoué sur le serveur DHCP.
Erreur : Le serveur RPC n'est pas disponible. (1722).
```

> Le message indique que l'autorisation dans l'AD a bien été réalisée, mais que la vérification locale sur le serveur DHCP a échoué (erreur RPC 1722). Elle peut se contrôler avec `Get-DhcpServerInDC` depuis le contrôleur de domaine.
