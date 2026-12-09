# BLOC 3 - Cybersécurité

## Situation 6 : PROXY WEB ET HTTPS

## Table des matières

- [Partie 1 : Mise en œuvre du service proxy Web HTTP](#partie-1--mise-en-œuvre-du-service-proxy-web-http)
  1. [Expliquer en quoi un serveur proxy web améliore la sécurité et la traçabilité des évènements liés au protocole HTTP](#1-expliquer-en-quoi-un-serveur-proxy-web-améliore-la-sécurité-et-la-traçabilité-des-évènements-liés-au-protocole-http)
  2. [Fournir les avantages et les inconvénients des 2 solutions](#2-fournir-les-avantages-et-les-inconvénients-des-2-solutions)
  3. [Différence entre un serveur mandataire HTTP classique et transparent](#3-expliquer-la-différence-entre-un-serveur-mandataire-http-classique-et-un-serveur-mandataire-transparent)
     - [A- Filtrage URL (publicités, culture/loisirs, contenus illicites, piratage, warez)](#a--mettre-en-place-un-nouveau-filtrage-url-permettant-dinterdire-les-publicités-la-culture-et-les-loisirs-les-contenus-illicites--ainsi-que-les-piratage-et-les-téléchargements-warez-pour-les-réseaux-production-et-client)
     - [B- Blocage de badssl.com](#b--faire-en-sorte-que-badsslcom-soit-également-bloqué-une-page-de-blocage-devra-apparaître)
     - [C- Autorisation de monip.com](#c--permettre-que-les-sites-monipcom-soit-autorisés-)
     - [D- Recette de validation](#d--réaliser-une-recette-afin-de-sassurer-que-lensemble-des-demandes-est-bien-opérationnel)
- [Partie 2 : Mise en œuvre du service proxy web HTTPS](#partie-2--mise-en-œuvre-du-service-proxy-web-https)
  4. [Pourquoi un proxy HTTP ne peut pas analyser les flux HTTPS](#4-pourquoi-un-serveur-proxy-http-nest-pas-en-mesure-danalyser-des-flux-https)
  5. [Fonctionnement d'un proxy HTTPS / Man-in-the-middle](#5-expliquer-précisément-comment-fonctionne-un-proxy-https-pourquoi-parle-t-on-dun-proxy--man-in-the-middle--dans-le-cas-présent-)
  6. [Obligations légales de l'entreprise](#6-quelles-sont-les-obligations-légales-de-lentreprise-pour-pouvoir-mettre-en-œuvre-un-tel-service)
     - [A- Activation du proxy SSL avec déchiffrement](#a--utiliser-la-base-durl--embarquée--puis-activer-le-proxy-ssl-avec-déchiffrement-pour-toutes-les-connexions-https-émanant-de-votre-vlan-client-vers-internet)
     - [B- Filtrage HTTPS (publicités)](#b--mettre-en-place-un-nouveau-filtrage-https-permettant-dinterdire-les-publicités-)
     - [C- Cas LinkedIn et catégorie bank](#c--interdire-laccès-à-linkedincom-sans-déchiffrer-les-sites-contenus-dans-la-catégorie-bank-doivent-être-autorisés-sans-être-déchiffrés)
     - [D- Recette de validation](#d--réaliser-une-recette-permettant-de-sassurer-que-le-cahier-des-charges-est-respecté)

---

## Partie 1 : Mise en œuvre du service proxy Web HTTP

### 1. Expliquer en quoi un serveur proxy web améliore la sécurité et la traçabilité des évènements liés au protocole HTTP

Un proxy web agit comme un intermédiaire entre un utilisateur externe et une ressource web. Les requêtes provenant de l'extérieur sont analysées en détail par le proxy avant d'arriver vers le serveur en question, afin de protéger celui-ci.

En plus de cela, en améliorant la traçabilité des requêtes, il peut appliquer des règles de sécurité strictes vis-à-vis de ces requêtes.

### 2. Fournir les avantages et les inconvénients des 2 solutions

Le choix entre un proxy web dédié (explicite) et un proxy transparent (comme celui intégré au pare-feu Stormshield SN210) dépend principalement de vos priorités entre la granularité du contrôle et la simplicité de déploiement.

Le proxy dédié nécessite une configuration sur chaque poste, tandis que le proxy transparent du SN210 intercepte le trafic web à la volée directement au niveau du réseau, sans que l'utilisateur ou sa machine n'en aient conscience.

#### Proxy Web Dédié (Explicite)

Dans cette configuration, les navigateurs des utilisateurs sont configurés (manuellement ou par script WPAD/GPO) pour envoyer explicitement leurs requêtes HTTP/HTTPS au serveur proxy.

**Avantages :**

- **Authentification native** : permet d'associer facilement et de manière fiable le trafic à un utilisateur précis (via connexion Active Directory / LDAP) pour des règles de filtrage nominatives.
- **Gestion fine du trafic HTTPS** : le déchiffrement SSL/TLS et l'analyse de sécurité des flux sécurisés s'effectuent de façon native et standardisée, avec moins de risques de rupture de protocoles applicatifs.
- **Journalisation précise** : les logs affichent clairement l'identité de l'utilisateur, facilitant les audits de sécurité et la conformité légale.

**Inconvénients :**

- **Lourdeur de déploiement** : nécessite de configurer chaque appareil (navigateurs, applications tierces) ou de maintenir une infrastructure de déploiement automatisée (GPO, fichiers PAC/WPAD).
- **Contournement possible** : si l'utilisateur possède les droits d'administration ou utilise des logiciels portables (comme certains navigateurs sur clé USB), il peut désactiver les paramètres de proxy et tenter de passer en direct (si le pare-feu global le permet).

#### Proxy Transparent (Type Pare-feu Stormshield SN210)

Ici, le pare-feu SN210 est configuré sur la passerelle réseau. Il intercepte automatiquement tout le trafic web sortant (ports 80 et 443) et le redirige vers sa fonction proxy interne, sans modification sur les postes clients.

**Avantages :**

- **Zéro configuration client** : totalement invisible pour les utilisateurs. Aucun paramétrage n'est requis sur les ordinateurs, smartphones ou objets connectés du réseau.
- **Incontournable** : les utilisateurs ne peuvent pas désactiver le proxy pour échapper au filtrage de contenu, car l'interception se fait au niveau de la barrière réseau physique.
- **Idéal pour le BYOD et invités** : parfait pour sécuriser des terminaux non maîtrisés (ordinateurs portables extérieurs, smartphones de passage) qui se connectent au Wi-Fi de l'entreprise.

**Inconvénients :**

- **Complexité du déchiffrement HTTPS** : pour analyser le trafic chiffré, le SN210 doit effectuer une inspection SSL (Man-in-the-Middle). Cela nécessite de déployer manuellement le certificat CA du Stormshield sur tous les postes clients pour éviter les alertes de sécurité massives dans les navigateurs.
- **Authentification plus complexe** : comme le client croit parler directement au site web final, l'authentification de l'utilisateur nécessite des mécanismes indirects (portail captif, agent SSO Stormshield lié à l'Active Directory, ou reconnaissance par IP).
- **Charge sur le boîtier** : l'analyse de contenu et le déchiffrement transparent demandent beaucoup de ressources CPU/RAM. Sur un modèle d'entrée de gamme comme le SN210, un trafic web très dense avec inspection SSL activée peut impacter les performances globales du réseau.

### 3. Expliquer la différence entre un serveur mandataire http classique et un serveur mandataire transparent

La différence se fait au niveau du client : le proxy HTTP classique doit être paramétré directement sur l'appareil ou l'application et masque notre IP, à l'instar du proxy transparent qui intercepte seulement le trafic à la volée, sans configuration sur les postes clients, ne masquant ainsi pas notre IP.

Le système Stormshield nous force à utiliser les objets :

Dans **Objets → URL**, ajouter les objets URLs et groupes d'URLs nécessaires aux règles de filtrage URL.

### A- Mettre en place un nouveau filtrage URL permettant d'interdire les publicités, la culture et les loisirs, les contenus illicites … ainsi que les piratage et les téléchargements (warez) pour les réseaux Production et client

### B – Faire en sorte que badssl.com soit également bloqué. Une page de blocage devra apparaître.

### C- Permettre que les sites monip.com soit autorisés …

> `*.` et `/*` signifient que tous les début et fin d'URL seront aussi bloqués (ex : `www.` ou `.org`, `.fr`, `.en`)

| Catégorie d'URL | Commentaire |
|---|---|
| `*.monip.org/*` | |
| `*.monip.org` | |
| `www.ordre.pharmacien.fr` | |
| `www.ordre.pharmacien.fr/*` | |

### D- Réaliser une recette afin de s'assurer que l'ensemble des demandes est bien opérationnel

Test d'accès à `http://www.badssl.com` depuis le navigateur : une page de blocage apparaît.

```
L'accès à ce site web a été bloqué conformément à la politique d'accès à Internet de votre société.

Utilisateur : none
Site Web : www.badssl.com/
Catégorie : cyber2

Si vous pensez que c'est une erreur, merci d'en informer votre administrateur réseau 
en cliquant sur ce lien : Demander l'accès à ce site web
```

---

## Partie 2 : Mise en œuvre du service proxy web HTTPS

### 4. Pourquoi un serveur proxy http n'est pas en mesure d'analyser des flux HTTPS

Un serveur proxy HTTP classique ne peut pas analyser le contenu d'un flux HTTPS parce que le chiffrement TLS protège la communication de bout en bout entre votre appareil et le site distant.

### 5. Expliquer précisément comment fonctionne un proxy HTTPS. Pourquoi parle-t-on d'un proxy « Man-in-the-middle » dans le cas présent ?

On parle d'un proxy MITM car la machine proxy intervient entre un utilisateur et le site, afin de déchiffrer les communications et d'en vérifier les requêtes.

### 6. Quelles sont les obligations légales de l'entreprise pour pouvoir mettre en œuvre un tel service

L'interception des flux HTTPS en entreprise touche directement à la vie privée des salariés et au secret des correspondances. Selon les lignes directrices de la CNIL (Commission Nationale de l'Informatique et des Libertés), l'employeur doit respecter un cadre juridique strict :

- **Principe de transparence (information préalable)** : l'entreprise doit obligatoirement informer individuellement les salariés (via le contrat de travail, un avenant ou le règlement intérieur) et les instances représentatives du personnel (CSE) de la mise en place de ce dispositif de surveillance.
- **Non-interception de la vie privée (le « secret bancaire/médical »)** : l'employeur ne peut pas tout intercepter. Le proxy doit être configuré pour exclure du déchiffrement les catégories de sites liées à la vie privée des salariés. Cela concerne impérativement :
  - les sites bancaires et de gestion de comptes personnels ;
  - les sites de santé et médicaux ;
  - les messageries privées personnelles (ex. Gmail, Outlook perso), si le salarié y accède.
- **Proportionnalité et sécurité** : la collecte doit être justifiée par un intérêt légitime (sécurité du réseau informatique) et proportionnée. Les administrateurs réseau qui ont accès aux logs en clair sont tenus à une stricte confidentialité.
- **Inscription au registre des activités de traitement** : ce dispositif manipulant des données personnelles (les habitudes de navigation des employés), il doit être consigné dans le registre RGPD de l'entreprise.

### A- Utiliser la base d'URL « embarquée » puis activer le proxy SSL avec déchiffrement pour toutes les connexions HTTPS émanant de votre VLAN Client vers internet. Pour quelles raisons un avertissement apparaît dans votre navigateur lorsque vous tentez d'accéder à un site en https.

Au niveau de la règle d'accès internet, il faut ajouter le déchiffrement SSL ainsi que modifier le port en `ssl-srv`.

| État | Action | Depuis | Vers | Via | Commentaire |
|---|---|---|---|---|---|
| on | déchiffrer | VLAN_Client | Internet | ssl_srv | Filtrage SSL : Filtre situation6 — créé le 2026-12-09 par admin (192.168.2.199) |
| on | passer | VLAN_Client / VLAN_prod | Internet | Any | Filtrage URL : Cyber situation 6 — créé le 2026-12-02 par admin (192.168.2.199) |

On ajoute la règle de déchiffrement au niveau de la règle d'accès à internet.

**Par la suite**, il faudra copier le certificat SSL du Stormshield sur les clients et l'insérer dans le navigateur (type Firefox) :

→ **Paramètres** → **Vie privée et sécurité** → **Sécurité** → **Afficher les certificats** → **Importer** (le certificat Stormshield : *SSL proxy default authority*)

> C'est cette absence (ou présence non approuvée) du certificat CA du Stormshield dans le magasin de certificats du navigateur qui déclenche l'avertissement de sécurité : le navigateur détecte que le certificat présenté par le site n'est pas signé par une autorité de confiance reconnue, mais par le proxy qui s'intercale (déchiffrement MITM).

### B- Mettre en place un nouveau filtrage HTTPS permettant d'interdire les publicités ….

### C- Interdire l'accès à linkedin.com sans déchiffrer. Les sites contenus dans la catégorie bank doivent être autorisés sans être déchiffrés.

| État | Action | URL - CN | Commentaire |
|---|---|---|---|
| on | Bloquer sans déchiffrer | compromise... | Block the URLs of Compromised URLs group |
| on | Bloquer sans déchiffrer | Cybersituati... | linkedin |
| on | Passer sans déchiffrer | proxyssl_by... | don't decrypt some specific ssl servers |
| on | Passer sans déchiffrer | bank | |
| on | Déchiffrer | any | default rule (decrypt all) |
| on | BlockPage_00 | ads | |
| on | BlockPage_00 | arts | |
| on | BlockPage_00 | entertainment | |
| on | BlockPage_00 | illegal | |
| on | BlockPage_00 | online | |
| on | BlockPage_00 | pornography | |
| on | BlockPage_00 | proxy | |
| on | BlockPage_00 | warez | |

### D- Réaliser une recette permettant de s'assurer que le cahier des charges est respecté.
