# Comment déployer des postes de manière flexible ?

*Crys 901 Boisseau*

## Contexte et prérequis

| Élément | Valeur |
|---|---|
| Serveur WDS / MDT | `172.16.52.3/24` |
| Domaine | `local.ecocert2.fr` |
| Serveur DHCP | `172.16.52.2` (d'après la capture PXE) |
| Stockage du Deployment Share | Lecteur `F:` |

**Versions requises pour que le tout fonctionne :**

- ADK version **2004**
- ADK WinPE (extension) version **2004**
- MDT version **8456** (6.3.8456.1000)
- Le correctif **MDT_KB4564442**

**Principe :** WDS fournit le boot réseau (PXE), WinPE + MDT pilotent l'installation, et le fichier de règles MDT (`CustomSettings.ini`) automatise tout : système, langue, nom du poste, jonction au domaine, OU et applications selon le service (déterminé par la passerelle du poste).

---

## 1. WDS (Services de déploiement Windows)

Dans l'**Assistant Ajout de rôles et de fonctionnalités** :

1. **Rôles de serveurs** : cocher **Services de déploiement Windows**. (DNS et AD DS sont déjà installés sur le serveur.)
2. **Services de rôle** : cocher **Serveur de déploiement** et **Serveur de transport**.
3. Installer.

### Configuration du service WDS

- Allez sur WDS (Services de déploiement Windows)
- Dossier d'installation à distance : `C:\RemoteInstall`
- Réponse PXE : **répondre à tous les ordinateurs clients (connus et inconnus)**
- Décocher : **Ajouter des images au serveur maintenant**

### Image de démarrage (à effectuer après l'update du deployment share)

- Allez sur WDS (Services de déploiement Windows)
- Sur votre serveur.
- Image de démarrage
- Clique droit (Ajouter une image de démarrage)
- Dans F:/DeploymentShare/boot le fichier .wim x64 de préférence.

---

## 2. ADK et WinPE

### ADK

Télécharger le `.exe` sur le site officiel de Microsoft.

- Emplacement : `C:\Program Files (x86)\Windows Kits\10\`
- Fonctionnalités à installer :
  - ✅ Outils de déploiement
  - ✅ Outil de migration utilisateur (USMT)
  - Les autres cases restent décochées

### WinPE

Installer l'extension **Windows PE** (Env. de préinstallation Windows) via le site officiel de Microsoft (environ 3,6 Go, versions AMD64 et ARM64).

---

## 3. MDT (Microsoft Deployment Toolkit)

La version la plus récente de MDT n'est plus téléchargeable sur le site officiel de Microsoft : utiliser la **Wayback Machine** pour retrouver le lien de téléchargement.

- Version : `6.3.8456.1000`
- Installation complète (Documents + Tools and templates) dans `C:\Program Files\Microsoft Deployment Toolkit\`

### Création du Deployment Share

Dans le Deployment Workbench : **Deployment Shares** → clic droit → **New Deployment Share**.

Dans mon cas, le chemin pointe vers mon TrueNAS :

| Paramètre | Valeur |
|---|---|
| Path | `F:\DeploymentShare` |
| Share name | `DeploymentShare$` |
| Descriptive name | `MDT Deployment Share` |

Page **Options** : toutes les cases sont décochées (sauvegarde, clé de produit, mot de passe administrateur local, capture d'image, BitLocker). Ces réglages sont modifiables plus tard via les règles du Deployment Share.

> Clique droit sur le deployment share propriétés, mettre x64 seulement dans general et x64 dans Windows PE avant d'appliquer de préférence pour ne pas créer d'erreur.

---

## 4. Importer l'OS, les applications et configurer les règles

### Windows 10 Pro

Dans le Deployment Workbench :

1. **MDT Deployment Share** → **Operating Systems** → **New folder** : nom `Windows iso`.
2. **Import Operating System** : télécharger l'ISO de Windows 10, **décompresser** son contenu dans un dossier, puis sélectionner ce dossier dans l'assistant d'import.
3. Clic droit sur **MDT Deployment Share** → **Update Deployment Share** → **Completely regenerate the boot images**.
4. Appliquer le correctif (déplacer les dossiers x86 et x64 générer par le correctif dans F:/DeploymentShare/tool).
5. Retourner sur WDS pour ajouter l'image de démarrage.

> La task sequence utilisée par les règles porte l'ID `W10-PRO` : elle doit être créée avec cet identifiant.

### Logiciels (Firefox et LibreOffice)

1. Récupérer les installateurs `.msi` de Firefox et de LibreOffice.
2. Sur **MDT Deployment Share** → **Applications** → **New Folder** : créer deux dossiers, `Firefox` et `Libre Office`.
3. Pour chaque logiciel, **New application** :
   1. **Application with source files**
   2. **Details** : uniquement le nom (`libreoffice` ou `firefox`)
   3. **Source** : créer un dossier contenant uniquement le `.msi` et choisir ce chemin
   4. **Commande d'installation** :

```bat
msiexec /i "LibreOffice.msi" /qn /norestart UI_LANGS=fr REGISTER_ALL_MSO_TYPES=1
```

**Détail de la commande :**

| Élément | Rôle |
|---|---|
| `msiexec` | Programme Windows Installer qui exécute les paquets `.msi` |
| `/i "LibreOffice.msi"` | Installe le paquet indiqué |
| `/qn` | Mode silencieux : aucune interface, aucune interaction |
| `/norestart` | Empêche le redémarrage automatique (MDT gère les redémarrages lui-même) |
| `UI_LANGS=fr` | Installe l'interface en français |
| `REGISTER_ALL_MSO_TYPES=1` | Associe LibreOffice aux formats Microsoft Office (`.docx`, `.xlsx`, `.pptx`…) |

Même principe pour Firefox, avec le `.msi` de Firefox (les deux dernières options sont propres à LibreOffice) :

```bat
msiexec /i "Firefox.msi" /qn /norestart
```

### Règles du Deployment Share (`CustomSettings.ini`)

Les règles identifient le service du poste grâce à la **passerelle par défaut** (`DefaultGateway`), puis appliquent l'OU et les applications correspondantes.

```ini
[Settings]
Priority=DefaultGateway, Default
Properties=MyCustomProperty

[DefaultGateway]
192.168.2.1=ADMINISTRATION
192.168.2.65=CERTIFICATION
192.168.2.129=EXPERTISE
192.168.2.161=REFERENTIELS
192.168.2.193=TECHNIQUES
192.168.2.209=PROFESSIONNELLES

; -- Reglages postes --
[Default]
OSInstall=Y
SkipBDDWelcome=YES
SkipTaskSequence=YES
TaskSequenceID=W10-PRO
SkipComputerName=YES
OSDComputerName=etudiant
SkipUserData=YES
SkipCapture=YES
SkipProductKey=YES
SkipBitLocker=YES
SkipSummary=YES
SkipFinalSummary=YES
FinishAction=REBOOT

; Langue et clavier
SkipLocaleSelection=YES
KeyboardLocale=fr-FR
UserLocale=fr-FR
UILanguage=fr-FR
SkipTimeZone=YES
TimeZoneName=Romance Standard Time

; Mot de passe administrateur local
SkipAdminPassword=YES
AdminPassword=etudiant_007

; Jonction au domaine (OU definie dans chaque section de service)
SkipDomainMembership=NO
JoinDomain=local.ecocert2.fr
DomainAdmin=Administrateur
DomainAdminDomain=local.ecocert2.fr
DomainAdminPassword=etudiant_007
FinishAction=REBOOT

; Les applications viennent des sections de service
SkipApplications=YES
EventService=http://WDS:9800

; -- Services --
[ADMINISTRATION]
MachineObjectOU=OU=Administration,OU=Workstations,DC=local,DC=ecocert2,DC=fr
Applications001={8e12fe48-0ca8-45c0-9417-fc2ba120dfb5}
Applications002={3559e17c-cf99-4857-842f-2e02abcd9cfd}

[CERTIFICATION]
MachineObjectOU=OU=Certification,OU=Workstations,DC=local,DC=ecocert2,DC=fr
Applications001={8e12fe48-0ca8-45c0-9417-fc2ba120dfb5}

[EXPERTISE]
MachineObjectOU=OU=Expertise,OU=Workstations,DC=local,DC=ecocert2,DC=fr
Applications001={3559e17c-cf99-4857-842f-2e02abcd9cfd}

[REFERENTIELS]
MachineObjectOU=OU=Referentiels,OU=Workstations,DC=local,DC=ecocert2,DC=fr
Applications001={8e12fe48-0ca8-45c0-9417-fc2ba120dfb5}

[TECHNIQUES]
MachineObjectOU=OU=Techniques,OU=Workstations,DC=local,DC=ecocert2,DC=fr
Applications001={8e12fe48-0ca8-45c0-9417-fc2ba120dfb5}

[PROFESSIONNELLES]
MachineObjectOU=OU=Professionnelles,OU=Workstations,DC=local,DC=ecocert2,DC=fr
Applications001={8e12fe48-0ca8-45c0-9417-fc2ba120dfb5}
```

---

## 5. Configuration du DHCP pour le PXE

Pour que le client obtienne une adresse IP **et** les informations de boot PXE, il faut modifier la configuration DHCP (format JSON, de type Kea) :

```json
##------------------------------------------------------------
##  PXE / WDS
##------------------------------------------------------------

    "next-server": "172.16.52.3",

    "client-classes": [
      {
        "name": "PXE_UEFI_x64",
        "test": "option[93].hex == 0x0007 or option[93].hex == 0x0009",
        "boot-file-name": "boot\\x64\\wdsmgfw.efi"
      },
      {
        "name": "PXE_BIOS",
        "test": "option[93].hex == 0x0000",
        "boot-file-name": "boot\\x64\\wdsnbp.com"
      }
    ],

"subnet4": [
```

- `next-server` : adresse du serveur WDS (`172.16.52.3`)
- `PXE_UEFI_x64` : clients UEFI (architecture 0x0007 ou 0x0009) → `wdsmgfw.efi`
- `PXE_BIOS` : clients BIOS legacy (0x0000) → `wdsnbp.com`

---

## 6. Test du déploiement

Démarrer une VM en PXE puis appuyer sur **F12** quand « Press F12 for network service boot » s'affiche. Selon les règles, l'installation se fait alors automatiquement.

Exemple de sortie PXE (capture) :

- Poste : `192.168.2.6`, masque `255.255.255.192`, passerelle `192.168.2.1` → service **ADMINISTRATION**
- Serveur DHCP : `172.16.52.2`
- WDSNBP téléchargé depuis `172.16.52.3` (`WDS.local.ecocert2.fr`)
- Sans appui sur F12 : `Windows Deployment Services: PXE Boot Aborted.`

**Résultat :** un poste Windows 10 avec **Firefox** et **LibreOffice 26.8** installés sur le bureau.
