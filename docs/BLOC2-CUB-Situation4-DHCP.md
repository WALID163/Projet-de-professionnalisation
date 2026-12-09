# BLOC 2 – Situation 4 – Administration des systèmes – DHCP

*Crys Boisseau 901 Walid Joual*

## Table des matières

- [Paramètres réseau des serveurs DHCP](#paramètres-réseau-des-serveurs-dhcp)
- [Partie 1 – Installation du serveur Windows 2025 et du service DHCP](#partie-1--installation-du-serveur-windows-2025-et-du-service-dhcp)
  1. [Modifier la maquette](#1-modifier-votre-maquette-afin-de-prendre-en-compte-le-nouveau-serveur-et-lactivation-du-service-dhcp)
  2. [Rédiger la fiche de tests de la maquette](#2-rédiger-la-fiche-de-tests-de-votre-maquette-et-faire-valider-celle-ci-par-votre-enseignant)
  3. [Installer ou cloner le serveur Windows 2025 Core](#3-installer-ou-cloner-votre-serveur-windows-2025-core-serveurad-et-affecter-les-paramètres-suivants)
  4. [Intégrer le nouveau serveur à la console WAC](#4-intégrer-le-nouveau-serveur-windows-à-la-console-wac)
  5. [Installer et vérifier l'activation du service DHCP](#5-installer-et-vérifier-lactivation-du-service-dhcp-depuis-la-console-wac)
  6. [Paramétrer le service DHCP en PowerShell](#6-paramétrer-en-powershell-le-service-dhcp-sur-votre-serveur-serveurdhcp0-en-respectant-le-cahier-des-charges-du-document-1)
  7. [Remettre en place le prototype](#7-remettre-en-place-le-prototype-et-faire-valider-celui-ci-par-votre-enseignant-à-laide-de-la-fiche-de-test-rédigées)
- [Partie 2 – Redondance du service DHCP : Actif/Actif](#partie-2--mise-en-place-dune-redondance-du-service-dhcp--modes-actifactif-puis-actifpassif)
  8. [Procédure de failover](#8-retrouver-la-méthode-de-mise-en-place-de-ces-types-de-failover-et-rédiger-votre-propre-procédure)
  9. [Mise en place du failover Actif/Actif](#9-mettre-en-place-le-failover-actifactif-en-suivant-votre-procédure-et-en-respectant-le-cahier-des-charges-du-document-2)
  10. [Fiche de tests Actif/Actif](#10-rédiger-une-fiche-de-tests-et-faire-valider-votre-prototype-par-votre-enseignant)
- [Partie 2.2 – Redondance du service DHCP : Actif/Passif](#partie-22--mise-en-place-dune-redondance-du-service-dhcp--modes-actifpassif)
  11. [Mise en place du failover Actif/Passif](#11-revenir-sur-une-image-de-votre-vm-avant-la-question-6-et-mettre-en-place-le-failover-actifpassif-en-suivant-votre-procédure-et-en-respectant-le-cahier-des-charges-du-document-3)
  12. [Fiche de tests Actif/Passif](#12-rédiger-une-fiche-de-tests-et-faire-valider-votre-prototype-par-votre-enseignant)
  13. [Note sur les vulnérabilités du service DHCP](#13-rechercher-et-rédiger-une-note-sur-les-vulnérabilités-avérées-du-service-dhcp-starvation-et-rogue-et-les-contre-mesures-envisagées)

---

## Paramètres réseau des serveurs DHCP

Les deux serveurs DHCP sont placés dans le même réseau (`192.168.2.0/25`, passerelle `192.168.2.126`) et utilisent les mêmes serveurs DNS.

| Serveur | IP | Passerelle | DNS |
|---|---|---|---|
| **SERVEURDHCP0** | 192.168.2.3 | 192.168.2.126 | 192.168.2.2, 192.168.2.10, 192.168.2.11 |
| **SERVEURDHCP1** | 192.168.2.4 | 192.168.2.126 | 192.168.2.2, 192.168.2.10, 192.168.2.11 |

> Ces paramètres sont ceux des serveurs eux-mêmes. Les options DHCP distribuées aux clients (passerelle `192.168.2.190`, DNS) sont décrites à l'étape 6.5.

---

## Partie 1 – Installation du serveur Windows 2025 et du service DHCP :

### 1. Modifier votre maquette afin de prendre en compte le nouveau serveur et l'activation du service DHCP :

Maquette disponible dans le dépôt GitHub.

### 2. Rédiger la fiche de tests de votre maquette et faire valider celle-ci par votre enseignant.

### 3. Installer ou cloner votre serveur Windows 2025 Core (ServeurAD) et affecter les paramètres suivants :

Paramètres de la VM (serveur **ServeurDHCP1**) :

- **ID :** 20506
- **Nom :** BLOC2-AdminSys-DHCP1
- **RAM :** 4 Go
- **Disque 1 :** 32 Go
- **Disque 2 :** VirtIO
- **Carte réseau :** Projet B
- **Windows Core**
- **Mot de passe :** etudiant_007
- **IP :** 192.168.2.4 /25
- **Passerelle :** 192.168.2.126
- **DNS :** 192.168.2.2, 192.168.2.10, 192.168.2.11

Le serveur **ServeurDHCP0** reçoit les mêmes paramètres, avec l'IP `192.168.2.3 /25` (voir le tableau en début de document).

### 4. Intégrer le nouveau serveur Windows à la console WAC :

Console WAC : `https://wac1.local.barcelone.cub.sioplc.fr:10443`

| Nom | Type | Dernier connecté | Gestion en tant que | État Azure Arc |
|---|---|---|---|---|
| ServeurAD0 | Serveurs | Jamais | SERVEURWAC2\ADM-SRV-WAC | Non installé(e) |
| ServeurAD1 | Serveurs | Jamais | SERVEURWAC2\ADM-SRV-WAC | Inconnu |
| ServeurDHCP0 | Serveurs | 16/09/2026 17:28:36 | SERVEURWAC2\ADM-SRV-WAC | Non installé(e) |
| ServeurDHCP1 | Serveurs | Jamais | SERVEURWAC2\ADM-SRV-WAC | Inconnu |
| serveurwac2 [Passerelle] | Serveurs | 28/09/2026 10:55:11 | SERVEURWAC2\ADM-SRV-WAC | Non installé(e) |

### 5. Installer et vérifier l'activation du service DHCP depuis la console WAC :

```
PS C:\Users\Administrateur> Install-WindowsFeature DHCP -IncludeManagementTools

Success Restart Needed Exit Code      Feature Result
------- -------------- ---------      --------------
True    No             Success        {Serveur DHCP}

PS C:\Users\Administrateur> Add-DhcpServerSecurityGroup
PS C:\Users\Administrateur> Restart-Service DHCPServer
AVERTISSEMENT : Attente du démarrage du service « Serveur DHCP (DHCPServer) »…
AVERTISSEMENT : Attente du démarrage du service « Serveur DHCP (DHCPServer) »…
PS C:\Users\Administrateur> Get-Service DHCPServer

Status   Name               DisplayName
------   ----               -----------
Running  DHCPServer         Serveur DHCP
```

### 6. Paramétrer en PowerShell le service DHCP sur votre serveur ServeurDHCP0 en respectant le cahier des charges du document 1 :

> Le corps du PDF d'origine indique « ServeurDHCP1 » pour cette étape, alors que la table des matières et la partie failover (qui part de DHCP0 vers le partenaire `192.168.2.4`) indiquent « ServeurDHCP0 ». L'étendue est donc créée sur DHCP0 puis répliquée sur DHCP1.

#### 6.1. Créer l'étendue « Clients » :

```powershell
Add-DhcpServerv4Scope -Name "VLAN10-Clients" -StartRange 192.168.2.129 -EndRange 192.168.2.189 `
                      -SubnetMask 255.255.255.192 -LeaseDuration 04:00:00 -State InActive
```

#### 6.2. Ajouter l'exclusion des adresses IP :

```powershell
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.2.128 -StartRange 192.168.2.180 -EndRange 192.168.2.189
```

#### 6.3. Ajouter la réservation de l'adresse IP pour le poste spécifique du service :

```powershell
Add-DhcpServerv4Reservation -ScopeId 192.168.2.128 -IPAddress 192.168.2.179 `
                            -ClientId "D8-43-AE-E3-C2-F4" -Description "PosteClientS"
```

#### 6.4. Modifier le bail à 4 heures :

```powershell
-LeaseDuration 04:00:00
```

#### 6.5. Configurer les options DHCP :

```powershell
Set-DhcpServerv4OptionValue -ScopeId 192.168.2.128 -Router 192.168.2.190
Set-DhcpServerv4OptionValue -ScopeId 192.168.2.128 -DnsServer 192.168.2.10,192.168.2.11
Set-DhcpServerv4OptionValue -ScopeId 192.168.2.128 -DnsServer 192.168.2.1,192.168.2.2,192.168.2.10,192.168.2.11 -Force
```

#### 6.6. Vérifier vos configurations :

```
PS C:\Users\Administrateur> Get-DhcpServerv4Scope

ScopeId         SubnetMask      Name           State    StartRange      EndRange        LeaseDuration
-------         ----------      ----           -----    ----------      --------        -------------
192.168.2.128   255.255.255.192 VLAN10-Clients Inactive 192.168.2.129   192.168.2.189   04:00:00
```

### 7. Remettre en place le prototype et faire valider celui-ci par votre enseignant à l'aide de la fiche de test rédigées.

Confirmer.

---

## Partie 2 – Mise en place d'une redondance du service DHCP : modes Actif/Actif puis Actif/Passif :

### 8. Retrouver la méthode de mise en place de ces types de failover et rédiger votre propre procédure :

**« Fiche 5 : PowerShell - Configuration d'un Failover Actif/Actif et Actif/Passif sous Windows Server 2025 »**

#### 8.1. Actif/Actif :

```powershell
Add-DhcpServerv4Failover -Name "Failover-DHCP-LoadBalancing" `
                        -ScopeId 192.168.2.128 `
                        -PartnerServer "192.168.2.4" `
                        -LoadBalancePercent 50 `
                        -MaxClientLeadTime 01:00:00 `
                        -AutoStateTransition $true `
                        -StateSwitchInterval 01:00:00 `
                        -SharedSecret "etudiant_007"
```

#### 8.2. Actif/Passif :

```powershell
Add-DhcpServerv4Failover -Name "Failover-DHCP-HotStandBy" `
                        -ScopeId 192.168.2.128 `
                        -PartnerServer "192.168.2.4" `
                        -ServerRole Active `
                        -ReservePercent 5 `
                        -MaxClientLeadTime 01:00:00 `
                        -AutoStateTransition $true `
                        -StateSwitchInterval 01:00:00 `
                        -SharedSecret "etudiant_007"
```

### 9. Mettre en place le failover Actif/Actif en suivant votre procédure et en respectant le cahier des charges du document 2 :

**DHCP0 :**

```
PS C:\Users\Administrateur> Add-DhcpServerv4Failover -Name "Failover-DHCP-LoadBalancing" -ScopeId 192.168.2.128 -PartnerServer "192.168.2.4" -LoadBalancePercent 50 -MaxClientLeadTime 01:00:00 -AutoStateTransition $true -StateSwitchInterval 01:00:00 -SharedSecret "etudiant_007"

Confirmer
Le secret partagé n'est pas chiffré entre les frontières de processus. Vous devez utiliser ce paramètre uniquement si
l'ordinateur est approuvé. Voulez-vous effectuer cette action ?
[O] Oui  [N] Non  [S] Suspendre  [?] Aide (la valeur par défaut est « O ») : O
PS C:\Users\Administrateur>
```

**DHCP1 :** DHCP1 a bien pris l'étendue.

```
PS C:\Users\Administrateur> Get-DhcpServerv4Scope

ScopeId         SubnetMask      Name           State    StartRange      EndRange        LeaseDuration
-------         ----------      ----           -----    ----------      --------        -------------
192.168.2.128   255.255.255.192 VLAN10-Clients Active   192.168.2.129   192.168.2.189   04:00:00
```

### 10. Rédiger une fiche de tests et faire valider votre prototype par votre enseignant :

Fonctionne même quand DHCP0 est désactivé, grâce au failover avec DHCP1.

Résultat obtenu côté client (Profil 2) :

| Paramètre | Valeur |
|---|---|
| Adresse IPv4 | 192.168.2.154 |
| Adresse IPv6 | fe80::ab10:2179:601:a241 |
| Adresse matérielle | D8:43:AE:E3:C2:F4 |
| Route par défaut | 192.168.2.190 |
| DNS | 192.168.2.1, 192.168.2.2, 192.168.2.10, 192.168.2.11 |

---

## Partie 2.2 – Mise en place d'une redondance du service DHCP : modes Actif/Passif :

### 11. Revenir sur une image de votre VM avant la question 6 et mettre en place le failover Actif/Passif en suivant votre procédure et en respectant le cahier des charges du document 3 :

**DHCP0 :**

```
PS C:\Users\Administrateur> Add-DhcpServerv4Failover -Name "Failover-DHCP-HotStandBy" -ScopeId 192.168.2.128 -PartnerServer "192.168.2.4" -ServerRole Active -ReservePercent 5 -MaxClientLeadTime 01:00:00 -AutoStateTransition $true -StateSwitchInterval 01:00:00 -SharedSecret "etudiant_007"

Confirmer
Le secret partagé n'est pas chiffré entre les frontières de processus. Vous devez utiliser ce paramètre uniquement si
l'ordinateur est approuvé. Voulez-vous effectuer cette action ?
[O] Oui  [N] Non  [S] Suspendre  [?] Aide (la valeur par défaut est « O ») : O
PS C:\Users\Administrateur>
```

**DHCP1 :** DHCP1 a bien pris l'étendue.

```
PS C:\Users\Administrateur> Get-DhcpServerv4Scope

ScopeId         SubnetMask      Name           State    StartRange      EndRange        LeaseDuration
-------         ----------      ----           -----    ----------      --------        -------------
192.168.2.128   255.255.255.192 VLAN10-Clients Active   192.168.2.129   192.168.2.189   04:00:00
```

### 12. Rédiger une fiche de tests et faire valider votre prototype par votre enseignant :

Fonctionne même quand DHCP0 est désactivé, grâce au failover avec DHCP1.

Résultat obtenu côté client (Profil 2) :

| Paramètre | Valeur |
|---|---|
| Adresse IPv4 | 192.168.2.154 |
| Adresse IPv6 | fe80::ab10:2179:601:a241 |
| Adresse matérielle | D8:43:AE:E3:C2:F4 |
| Route par défaut | 192.168.2.190 |
| DNS | 192.168.2.1, 192.168.2.2, 192.168.2.10, 192.168.2.11 |

### 13. Rechercher et rédiger une note sur les vulnérabilités avérées du service DHCP (Starvation et Rogue) et les contre-mesures envisagées :

#### 1. Contexte et fonctionnement du protocole DHCP

Le protocole DHCP (Dynamic Host Configuration Protocol) permet d'attribuer automatiquement une configuration IP (adresse IP, masque, passerelle par défaut, serveurs DNS) aux équipements d'un réseau. Parce qu'il repose sur des échanges UDP non authentifiés par défaut (ports 67 et 68), il est vulnérable à plusieurs attaques locales au niveau du segment réseau (LAN).

#### 2. Vulnérabilités avérées

**DHCP Starvation (saturation de plage d'adresses) :**

- **Principe :** l'attaquant inonde le serveur DHCP légitime de requêtes DHCPDISCOVER ou DHCPREQUEST en usurpant des adresses MAC aléatoires ou multiples.
- **Impact :** le pool d'adresses IP disponibles est épuisé. Les nouveaux clients légitimes ne peuvent plus obtenir d'adresse IP (déni de service / DoS). Cette attaque est souvent couplée à une attaque Rogue DHCP pour forcer les clients à utiliser un faux serveur.

**Rogue DHCP (faux serveur DHCP) :**

- **Principe :** un équipement non autorisé sur le réseau (poste compromis, borne ou serveur malveillant) répond aux requêtes DHCP des clients plus rapidement ou avec des paramètres modifiés.
- **Impact :** l'attaquant distribue une fausse passerelle par défaut, de faux serveurs DNS ou des routes malveillantes. Cela permet des attaques Man-in-the-Middle (MITM), l'interception/modification du trafic, le détournement vers des sites malveillants (phishing / malwares) ou un déni de service.

#### 3. Contre-mesures envisagées

**DHCP Snooping (sur les commutateurs réseau) :**

- **Fonctionnement :** le commutateur distingue les ports « Trusted » (de confiance, reliés aux serveurs DHCP légitimes et uplinks) des ports « Untrusted » (non fiables, reliés aux postes clients). Les réponses DHCP (DHCPOFFER, DHCPACK, DHCPNAK) provenant d'un port Untrusted sont bloquées, neutralisant les attaques Rogue DHCP.
- **Avantage supplémentaire :** le DHCP Snooping construit une table de correspondance (DHCP Snooping Binding Table : MAC, IP, bail, VLAN, port) servant de base à d'autres protections de couche 2.

**Dynamic ARP Inspection (DAI) :**

- **Fonctionnement :** en s'appuyant sur la table du DHCP Snooping, le commutateur vérifie la cohérence des paquets ARP (couplage adresse IP / adresse MAC) et bloque les réponses ARP falsifiées (ARP spoofing / poisoning), limitant les attaques MITM souvent associées au Rogue DHCP.

**IP Source Guard (IPSG) :**

- **Fonctionnement :** à partir de la table du DHCP Snooping, le commutateur filtre le trafic IP provenant des ports Untrusted afin d'interdire l'usurpation d'adresse IP (IP spoofing).

**Limitation du taux de paquets et sécurité des ports (DHCP rate limiting / Port Security) :**

- **Fonctionnement :** limiter le nombre de trames DHCP par seconde sur les ports d'accès et encadrer le nombre d'adresses MAC autorisées par port ralentit ou bloque les attaques de type DHCP Starvation.

**Sécurisation supplémentaire du périmètre :**

- Segmentation réseau (VLAN), contrôle d'accès réseau (802.1X / NAC) pour empêcher le raccordement d'équipements non autorisés, et supervision des journaux DHCP et des commutateurs pour détecter l'épuisement des baux ou les détections de Rogue DHCP.
