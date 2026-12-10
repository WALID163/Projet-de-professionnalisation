# BLOC 2 – Situation 6 – Création des ressources dans Active Directory

*Crys Boisseau 901*

> **Légende :** *(capture)* signale une capture d'écran du PDF d'origine dont le contenu n'est pas retranscrit ici.

## Table des matières

- [Partie 1 – Organiser les ressources de l'agence](#partie-1--organiser-les-ressources-de-lagence)
- [Partie 2 – Créer les comptes et groupes](#partie-2--créer-les-comptes-et-groupes)
- [Partie 3 – Préparer la méthode AGDLP](#partie-3--préparer-la-méthode-agdlp)
- [Partie 4 – Intégrer et classer un poste client](#partie-4--intégrer-et-classer-un-poste-client)
- [Partie 5 – Application des permissions](#partie-5--application-des-permissions)

---

## Partie 1 – Organiser les ressources de l'agence :

### 1. Créer les UO Direction, Informatique et Salles à la racine du domaine. Respecter la nomenclature : première lettre en majuscule et aucun accent. Activer la protection contre la suppression accidentelle des UO. :

Création des UO à la racine du domaine `local.barcelone.cub.sioplc.fr` depuis « Utilisateurs et ordinateurs Active Directory » (les UO `Clients` et `Comptabilite` sont également présentes).

Activation de la protection contre la suppression accidentelle sur toutes les UO qui ne l'avaient pas :

```powershell
Get-ADOrganizationalUnit -Filter * -Property ProtectedFromAccidentalDeletion |
  Where-Object { $_.ProtectedFromAccidentalDeletion -eq $false } |
  Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $true
```

### 2. Créer l'UO Infrasys dans Informatique et l'UO S01 dans Salles. :

Arborescence obtenue :

```
local.barcelone.cub.sioplc.fr
├── Direction
├── Clients
├── Comptabilite
├── Informatique
│   └── Infrasys
└── Salles
    └── S01
```

### 3. Expliquer l'intérêt des UO. :

Les UO (Unités d'Organisation) servent principalement à structurer les objets, à appliquer des stratégies de groupes (GPO) et à déléguer l'administration.

---

## Partie 2 – Créer les comptes et groupes :

### 4. Créer les groupes de sécurité globaux G_Direction, G_Informatique et G_Infrasys dans les UO correspondantes. :

| Groupe | UO |
|---|---|
| G_Direction | Direction |
| G_Informatique | Informatique |
| G_Infrasys | Informatique / Infrasys |

### 5. Créer au moins deux comptes de test dans Direction et Informatique, dont un dans Infrasys. Utiliser des identités fournies dans l'organigramme de votre agence (Document 1). Appliquer la convention de connexion pnom (première lettre du prénom + nom). Utiliser un mot de passe initial temporaire conforme à la politique du domaine et imposer son changement à la première connexion. :

| Utilisateur | UO | Identifiant (convention pnom) |
|---|---|---|
| Gaelle GK. KIRK | Direction | *(selon la convention pnom)* |
| Michel MG. GIORQI | Informatique / Infrasys | `mgiorqi` |

### 6. Ajouter chaque utilisateur au groupe global de son service ; intégrer G_Infrasys au groupe G_Informatique. :

### 7. Vérifier les appartenances via les propriétés des comptes et des groupes ; fournir une capture. :

| Objet | Membre de |
|---|---|
| Michel MG. GIORQI | G_Infrasys (`Informatique/Infrasys`), Utilisateurs du domaine |
| G_Infrasys | G_Informatique (`Informatique`) |
| Gaelle GK. KIRK | G_Direction (`Direction`), Utilisateurs du domaine |

---

## Partie 3 – Préparer la méthode AGDLP :

### 8. Créer un groupe de sécurité de domaine local DL_Informatique_ro et un groupe DL_Informatique_rw. :

Les deux groupes sont créés dans l'UO Informatique.

### 9. Ajouter G_Informatique dans DL_Informatique_ro ; choisir et justifier les membres du groupe DL_Informatique_rw selon les besoins exprimés par l'enseignant. :

- `G_Informatique` est membre de `DL_Informatique_ro`.
- Michel GIORQI est ajouté au groupe `DL_Informatique_rw` *(le nom du groupe est tronqué sur la capture)*.

Michel étant un utilisateur faisant partie de l'UO Informatique et Infrasys, il a besoin d'autorisations.

### 10. Représenter le chemin A → G → DL → P pour un utilisateur du service Informatique. :

**A** (Michel GIORQI) → **G** (G_Infrasys) → **DL** (DL_Informatique_rw) → **P** (permissions dans DL_Informatique_rw)

### 11. Expliquer pourquoi on affecte les droits à un groupe DL plutôt que directement aux utilisateurs. :

On affecte les droits à un groupe DL plutôt que directement aux utilisateurs pour séparer la gestion des personnes de la gestion technique des ressources, et éviter des problèmes de performance ou de portée dans Active Directory.

---

## Partie 4 – Intégrer et classer un poste client :

### 12. Sur un poste Windows compatible, vérifier la résolution DNS du domaine puis joindre local.<agence>.cub.sioplc.fr avec un compte autorisé. :

Domaine joint : `local.barcelone.cub.sioplc.fr`.

### 13. Redémarrer et tester l'ouverture de session d'un utilisateur du domaine. Pour un premier changement de mot de passe, utiliser une connexion interactive adaptée. :

Ouverture de session via « Autre utilisateur » avec le compte `mgiorqi` (écran « Connectez-vous à LOCAL »), puis changement du mot de passe temporaire à la première connexion.

### 14. Déplacer l'objet ordinateur dans l'UO Salles / S01. Vérifier sa présence depuis RSAT. :

L'objet ordinateur (`DESKTOP-10…`) est présent dans l'UO `Salles / S01` depuis « Utilisateurs et ordinateurs Active Directory ».

---

## Partie 5 – Application des permissions :

### 15. Ajouter un disque virtuel SCSI de 5 Go à ServeurAD0 depuis Proxmox. À l'aide de Windows Admin Center, initialiser ce disque et créer un volume NTFS nommé DATA, utilisant la totalité de l'espace disponible et associé à la lettre « F: ». Fournir une capture du résultat et expliquer l'intérêt de séparer les données du système. :

*(capture)*

Équivalent en PowerShell :

```powershell
Initialize-Disk -Number 1 -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter F -UseMaximumSize |
  Format-Volume -FileSystem NTFS -NewFileSystemLabel "DATA" -Confirm:$false
```

L'intérêt de séparer les données du système s'explique par les données sensibles que le disque dur principal contient. Il est donc plus sage de séparer les données afin d'éviter tout problème sur ce rapport.

### 16. Créer et partager le dossier « PersoUtilisateurs ». Sur le serveur ServeurAD0, dans le volume DATA (F:), créer et partager un dossier destiné à accueillir les répertoires personnels des utilisateurs du domaine. Depuis ServeurWAC, administrer à distance ServeurAD0 afin de réaliser les opérations suivantes :

#### 16.A) À l'aide de Windows Admin Center, créer sur le volume DATA (F:) un dossier nommé PersoUtilisateurs. :

*(capture)*

#### 16.B) Depuis l'outil « Partage mutuel de fichiers », créer un partage SMB de ce dossier sous le nom PersoUtilisateurs$. :

*(capture)*

#### 16.C) Configurer les autorisations de partage suivantes : 1. Admins du domaine : Contrôle total. 2. Tout le monde : Lecture uniquement. :

Sur WAC : *Partage mutuel de fichiers > Partage de fichiers > Nouveau partage*.

| Groupe | Autorisation de partage |
|---|---|
| Admins du domaine | Contrôle total |
| Tout le monde | Lecture uniquement |

#### 16.D) Vérifier que le partage est accessible depuis ServeurWAC avec un compte administrateur du domaine. :

*(capture)*

#### 16.E) Relever le chemin réseau du partage et fournir une capture des autorisations configurées. :

Chemin réseau : `\\SERVEURAD0\PersoUtilisateurs$`

### 17. Depuis RSAT « Utilisateurs et ordinateurs Active Directory », configurer pour l'utilisatrice « Juliana GUY » du service « Direction » son dossier personnel sur le lecteur P: avec le chemin `\\SERVEURAD0\PersoUtilisateurs$\%USERNAME%` (adapter SERVEURAD0 au nom du serveur). Vérifier la création du dossier et tester l'accès depuis un poste client. :

> Le sommaire du PDF indique le lecteur `P:`, alors que le corps du texte indique `F:` (qui est la lettre du volume DATA sur le serveur).

*(capture)*

### 18. Vérifier la possibilité pour l'utilisatrice « Juliana GUY » du service « Direction » de créer un fichier dans son dossier personnel. :

Test depuis le compte `jguy` : *(capture)*

### 19. Analyser les permissions de partage accordées aux Utilisateurs du domaine sur le dossier de partage « PersoUtilisateurs$ » et les permissions NTFS pour l'utilisatrice « Juliana GUY » du service « Direction » sur son dossier personnel. Conclure sur la raison du résultat de la question précédente. :

Dans les dossiers partagés sur WAC, `PersoUtilisateurs` n'autorise que la lecture pour les utilisateurs du domaine, même si les permissions NTFS sur le dossier `jguy` pour Juliana GUY sont sur contrôle total. Juliana GUY ne peut donc rien faire sur celui-ci sauf la lecture, d'où le message d'erreur.

### 20. Modifier le droit de partage sur le dossier « PersoUtilisateurs$ » afin de donner la possibilité à Juliana de pouvoir déposer et supprimer des fichiers dans son dossier réseau personnel. :

- Donner la permission **Modifier** aux utilisateurs du domaine sur le partage.

### 21. Modification sur le partage, puis vérifier la possibilité de créer un fichier dans son dossier personnel. Expliquer pourquoi les deux niveaux de permissions interviennent. :

Test depuis le compte `jguy` : *(capture)*

Les permissions de partage mettent en place des limites : si uniquement la modification est permise sur un dossier, alors les droits NTFS seront bloqués à la modification, même avec le contrôle total. Les deux niveaux interviennent donc ensemble, et c'est le plus restrictif des deux qui s'applique.

### 22. Finaliser le peuplement de votre annuaire à l'aide du document 1 en créant : un utilisateur dans chaque service, les Unités d'Organisation, les groupes globaux et du domaine local. :

Un utilisateur ajouté à chaque UO, plus les groupes globaux et de domaine local pour chaque UO.

### 23. Créer l'ensemble des dossiers partagés à l'aide du document 2. :

Ensemble des dossiers partagés créés :

```
F:\
├── Direction
│   ├── Travail
│   ├── Ressources
│   └── Depot
├── Info
│   └── Infrasys
│       ├── Travail
│       └── Ressources
└── PersoUtilisateurs
```

### 24. Appliquer la méthode AGDLP pour attribuer les permissions NTFS adaptées aux dossiers partagés et présenter une matrice des permissions retenues à l'aide de l'exemple donné dans le document 3. :

#### Droits NTFS :

| Dossier | Groupe global (G) | Permission NTFS attribuée au groupe G | Groupe de domaine local (DL) | Permission NTFS attribuée au groupe DL |
|---|---|---|---|---|
| `F:\PersoUtilisateurs` | Utilisateurs du domaine | Lecture | Admins du domaine | Contrôle total |
| `F:\Direction` | G_Direction / DL_Direction_ro | Lecture | DL_Direction_rw | Contrôle total |
| `F:\Direction\Travail` | G_Direction / DL_Direction_ro | Lecture / modification (sans suppression) | CREATEUR PROPRIETAIRE | Suppression |
| `F:\Direction\Ressources` | G_Direction / DL_Direction_ro | Lecture | DL_Direction_rw | Contrôle total |
| `F:\Direction\Depot` | G_Direction / DL_Direction_ro | Lecture / modification (sans suppression) | DL_Direction_rw | Contrôle total |
| `F:\Info` | G_Informatique / DL_Informatique_ro | Lecture | DL_Informatique_rw | Contrôle total |
| `F:\Info\Infrasys` | G_Informatique / DL_Informatique_ro | Lecture | DL_Informatique_rw | Contrôle total |
| `F:\Info\Infrasys\Travail` | G_Informatique / DL_Informatique_ro | Lecture / modification | DL_Informatique_rw | Contrôle total |
| `F:\Info\Infrasys\Ressources` | G_Informatique / DL_Informatique_ro | Lecture | DL_Informatique_rw | Contrôle total |

#### Permissions de partage :

**PersoUtilisateurs :**

| | Lecture | Modification | Contrôle total |
|---|:---:|:---:|:---:|
| Admins du domaine | X | X | X |
| Utilisateurs du domaine | X | X | |

**Direction :**

| | Lecture | Modification | Contrôle total |
|---|:---:|:---:|:---:|
| Admins du domaine | X | X | X |
| G_Direction | X | X | |
| DL_Direction_ro | X | X | |
| DL_Direction_rw | X | X | X |

**Info :**

| | Lecture | Modification | Contrôle total |
|---|:---:|:---:|:---:|
| Admins du domaine | X | X | X |
| G_Informatique | X | X | |
| DL_Informatique_ro | X | X | |
| DL_Informatique_rw | X | X | X |

### 25. Réaliser les tests nécessaires pour valider vos paramétrages. :

Vérifier les permissions en utilisant plusieurs utilisateurs.
