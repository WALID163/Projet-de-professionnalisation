
# SITUATION 5 : FILTRAGE PROTOCOLAIRE


## 1. Règles initiales


| Règle | Interface | Sens | IP src | Port src | IP dest | Port dest | Protocole | Statut | Action | Explication |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| N1 | ANY | IN | Internals 192.168.2.0/24 | \* | SRV WEB 192.36.2.20 | 80,443,22 | http,https,ssh | nouvelle | Pass |  |
| N2 | ANY | IN | Internals-adm 192.168.2.192/28 | \* | \* | \* | \* | nouvelle | Pass |  |
| N3 | ANY | IN | Internals-prod 192.168.2.128/26 | \* | ntp | 123 | udp | nouvelle | Pass |  |
| N4 | ANY | IN | Internals 192.168.2.0/24 | \* | firewall | 443 | https | nouvelle | Pass |  |
| N5 | ANY | IN | DNSR 192.168.2.10 192.168.2.11 | \* | \* | 53 | udp | nouvelle | Pass |  |
| N6 | ANY | IN | Internals 192.168.2.0/24 | \* | Agences-SRV-WEB 192.36.0.0/12 | 443 | https | nouvelle | Pass |  |
| N7 | WAN | IN | Agences 192.36.0.0./12 | \* | SRV WEB 192.36.2.20 | 443,80,21/20 | https,http,TCP | nouvelle | Pass |  |
| N8 | WAN | IN | Agences 192.36.0.0./12 | \* | DNSA 192.36.2.10 192.36.2.11 | 53 | udp | nouvelle | Pass |  |
| N9 | ANY | IN | Internals 192.168.2.0/24 | \* | \* | \* | \* | nouvelle | Pass |  |

## 2. Amélioration du filtrage initiale.


## Autor vers Pare feu


| Règle | Interface | Sens | IP src | Port src | IP dest | Port dest | Protocole | Statut | Action | Explication |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | OUT | IN | Internet 0.0.0.0/0 | \* | DMZ 192.36.2.0 | 443.53 | https TCP | nouvelle | Pass | Internet → accès Dmz spécifiquement srv web et dns autoritaire pass |
|  | IN | IN | Internals-adm 192.168.2.192/28 | \* | Firewall 192.168.22.254 | 22.443 | https/ssh TCP | nouvelle | Pass | admin→ firewall ports d’admin pass |
|  | ANY | IN | \* | \* | Firewall 192.168.22.254 | 22.443 | https/ssh TCP | nouvelle | Block | Tout → firewall ports d’admin block |

| Règle | Interface | Sens | IP src | Port src | IP dest | Port dest | Protocole | Statut | Action | Explication |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Autor pare feu vers autre | ANY | OUT | Firewall 192.168.22.254 | \* | Internals-adm 192.168.2.192/28 | \* | \* | nouvelle | Pass | Firewall → vlan adm tout les ports pass |
|  | ANY | OUT | Firewall 192.168.22.254 | \* | \* | \* | \* | nouvelle | Block | Firewall → tout le reste block |

## Protec générale du pare feu


| Règle | Interface | Sens | IP src | Port src | IP dest | Port dest | Protocole | Statut | Action | Explication |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | ANY | IN | \* | \* | Firewall 192.168.22.254 | \* | \* | nouvelle | Block |  |

## Règles des flux métiers


| Règle | Interface | Sens | IP src | Port src | IP dest | Port dest | Protocole | Statut | Action | Explication |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| N1 | ANY | IN | Internals 192.168.2.0/24 | \* | SRV WEB 192.36.2.20 192.36.2.21 | 80,443,22 | http,https,ssh TCP | nouvelle | Pass | LAN → srv web pass |
| N2 modif\* | ANY | IN | Internals-adm 192.168.2.192/28 | \* | Internals 192.168.2.0/24 | \* | \* | nouvelle | Pass | VLAN ADM → Reseau interne |
| N3 | ANY | IN | Internals-prod 192.168.2.128/26 | \* | ntp | 123 | udp | nouvelle | Pass | VLAN PROD → srv ntp pass |
| N5 | ANY | IN | DNSR 192.168.2.10 192.168.2.11 | \* | \* | 53 | DNS UDP | nouvelle | Pass | DNSR → Tout/seulement sur port dns pass |
| N6 | ANY | IN | Internals 192.168.2.0/24 | \* | Agences-SRV-WEB 192.36.0.0/12 | 443 | https TCP | nouvelle | Pass | LAN → srv web/toute agences pass |
| N7 | WAN | IN | Agences 192.36.0.0./12 | \* | SRV WEB 192.36.2.20 192.36.2.21 | 443,80,21/20 | https,http,TCP | nouvelle | Pass | WAN Agence→ srv web pass |
| N8 | WAN | IN | Agences 192.36.0.0./12 | \* | DNSA 192.36.2.10 192.36.2.11 | 53 | udp | nouvelle | Pass | WAN Agence → srv DNS pass |
| AJOUT | ANY | IN | Internals-adm 192.168.2.192/28 | \* | \* | \* | \* | \* | Block | VLAN ADM → tout (internet) block |
| AJOUT | ANY | IN | Internals 192.168.2.0/24 | \* | BOTNET MALWARE NODES TOR … | \* | \* | \* | Block | Internet → vers hôtes douteux dans la base du firewall |
| N9 | ANY | IN | Internals 192.168.2.0/24 | \* | \* | \* | \* | nouvelle | Pass | LAN → Internet pass |

## Règles antiparasites


| Règle | Interface | Sens | IP src | Port src | IP dest | Port dest | Protocole | Statut | Action | Explication |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | ANY | IN | RFC 5735 | \* | \* | \* | \* | nouvelle | Block | Respect de la RFC |
|  | OUT | IN | ANTI BOTNET MALWARE SCAN … | \* | \* | \* | \* | nouvelle | block | BLOCK la base de signature déjà connue par le firewall |

## Règles d’interdictions finale


| Règle | Interface | Sens | IP src | Port src | IP dest | Port dest | Protocole | Statut | Action | Explication |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | ANY | IN | \* | \* | \* | \* | \* | nouvelle | Block | Block any any |
