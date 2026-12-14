# Ecocert SP4 Mission 1 - Déploiement poste WDS et MDT

*Modèle de recette de validation d'un prototype*

> 💡 Cliquez sur les flèches ▶ pour afficher les explications.

---

## 1. Le poste parvient-il à obtenir une configuration IP via le DHCP avec le PXE ?

- [x] Réussite
- [ ] Échec

**Pour confirmer :**
Créer une VM vierge et la configurer pour démarrer sur le PXE. La machine devrait recevoir une configuration IP, ce qui permet d'appuyer sur F12 afin de lancer le déploiement automatique.

<details>
<summary><b>C'est quoi le PXE ?</b></summary>

*Preboot eXecution Environment* : la carte réseau démarre la machine depuis le réseau, sans système installé sur le disque.
</details>

<details>
<summary><b>C'est quoi le DHCP ?</b></summary>

Le service qui attribue automatiquement au poste son adresse IP, son masque et sa passerelle. Ici, il lui indique aussi où trouver le fichier de démarrage.
</details>

### Extrait de la configuration du serveur DHCP

```text
## PXE / WDS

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

<details>
<summary><b>L'option 93 envoyée par le client PXE</b></summary>

Dans sa requête DHCP, le client PXE indique son **architecture** avec l'option 93. Le serveur s'en sert pour choisir le bon fichier de démarrage.

| Valeur | Type de poste | Fichier envoyé |
|---|---|---|
| `0x0000` | BIOS (ancien mode) | `wdsnbp.com` |
| `0x0007` | UEFI 64 bits | `wdsmgfw.efi` |
| `0x0009` | UEFI 64 bits | `wdsmgfw.efi` |
</details>

<details>
<summary><b>next-server</b></summary>

L'adresse du serveur sur lequel le poste va chercher son fichier de démarrage. Ici `172.16.52.3`, le serveur WDS.
</details>

<details>
<summary><b>client-classes</b></summary>

Des catégories de clients. Si un poste remplit la condition `test`, il reçoit les réglages de la catégorie.
</details>

<details>
<summary><b>boot-file-name</b></summary>

Le chemin du premier fichier que le poste télécharge pour démarrer.
</details>

### Ce qui devrait se passer sur la VM

![Démarrage PXE de la VM](images/vm-pxe.png)

<details>
<summary><b>C'est quoi le TFTP ?</b></summary>

*Trivial File Transfer Protocol* : un protocole de transfert de fichiers très simple, utilisé par le PXE pour télécharger les fichiers de démarrage.
</details>

---

## 2. Le poste parvient-il à utiliser le fichier d'installation .wim ?

- [x] Réussite
- [ ] Échec

**Pour confirmer :**
Une fois lancé, un écran noir s'affiche et le téléchargement du fichier .wim commence. Ce fichier permet le déploiement.

<details>
<summary><b>C'est quoi un fichier .wim ?</b></summary>

*Windows Imaging Format* : une image disque Windows compressée. Ici, `LiteTouchPE_x64.wim` est l'image de démarrage : un mini-Windows (WinPE) qui lance l'installation.
</details>

<details>
<summary><b>C'est quoi le WDS ?</b></summary>

*Windows Deployment Services* : le rôle Windows Server qui distribue les images de démarrage et d'installation par le réseau.
</details>

### L'image (.wim) sur le serveur WDS

![Image de démarrage dans WDS](images/wds-wim.png)

### Ce qui devrait s'afficher sur la VM

![Chargement du fichier wim](images/chargement-wim.png)

---

## 3. Le poste parvient-il à installer l'OS et les règles sans erreur ?

- [x] Réussite
- [ ] Échec

**Pour confirmer :**
Surveiller l'installation et vérifier que les paramètres sont corrects une fois celle-ci terminée.

<details>
<summary><b>C'est quoi le MDT ?</b></summary>

*Microsoft Deployment Toolkit* : l'outil qui automatise l'installation (système, réglages, applications).
</details>

### Extrait des règles sur le MDT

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
```

<details>
<summary><b>Priority et DefaultGateway</b></summary>

`Priority` fixe l'ordre de lecture des sections. MDT regarde d'abord la passerelle du poste pour savoir dans quel service (sous-réseau) il se trouve, puis applique les réglages `[Default]`.
</details>

<details>
<summary><b>Les lignes Skip...=YES</b></summary>

Chacune masque un écran de l'assistant d'installation, pour éviter d'avoir à répondre aux questions.
</details>

<details>
<summary><b>TaskSequenceID</b></summary>

L'identifiant de la séquence de tâches, c'est-à-dire la liste des étapes d'installation à exécuter (ici `W10-PRO`).
</details>

### Ce qui devrait se passer pendant le déploiement

![Progression de l'installation](images/progression.png)

---

## 4. Le poste installe-t-il les applications demandées selon le sous-réseau ?

- [x] Réussite
- [ ] Échec

**Pour confirmer :**
Une fois l'installation terminée et sur le bureau, les applications doivent se télécharger silencieusement et les icônes apparaître.

<details>
<summary><b>Installation silencieuse</b></summary>

L'application s'installe sans fenêtre ni clic de l'utilisateur.
</details>

<details>
<summary><b>C'est quoi un sous-réseau ?</b></summary>

Une partie du réseau, ici réservée à un service. La passerelle permet de l'identifier.
</details>

### Les applications sur le MDT

![Applications dans MDT](images/mdt-applications.png)

### Résultat attendu (ici sur le réseau ADM)

![Bureau avec les applications installées](images/bureau.png)
