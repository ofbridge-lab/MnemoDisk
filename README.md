<p align="center">
  <img src="docs/logo-mnemodisk.png" width="128" alt="Logo MnemoDisk">
</p>

<h1 align="center">MnemoDisk</h1>

<p align="center">
  <b>Diagnostic, test et effacement de disques dans une seule application — pensée pour le dépannage PC.</b><br>
  Santé SMART, usure SSD, scan de surface, benchmark, espace disque, effacement et rapport, pour HDD, SSD et NVMe.
</p>

<p align="center">
  <a href="https://github.com/ofbridge-lab/MnemoDisk/releases"><img src="https://img.shields.io/badge/version-1.0.000-0B0C14?style=flat-square&labelColor=0B0C14&color=00D4FF" alt="Version 1.0.000"></a>
  <a href="#️-prérequis"><img src="https://img.shields.io/badge/platform-Windows-0B0C14?style=flat-square&labelColor=0B0C14&color=00D4FF" alt="Plateforme Windows"></a>
  <a href="#️-prérequis"><img src="https://img.shields.io/badge/.NET_Framework-4.8-0B0C14?style=flat-square&labelColor=0B0C14&color=7B4FFF" alt=".NET Framework 4.8"></a>
  <a href="#-licence"><img src="https://img.shields.io/badge/licence-gratuiciel-0B0C14?style=flat-square&labelColor=0B0C14&color=41B375" alt="Licence gratuiciel"></a>
  <a href="https://ofbridgelab.blogspot.com/"><img src="https://img.shields.io/badge/blog-Ofbridge_Lab-0B0C14?style=flat-square&labelColor=0B0C14&color=FF8C00" alt="Blog"></a>
</p>

<p align="center">
  <a href="docs/captures/tableau-de-bord.png">
    <img width="650" alt="MnemoDisk : le tableau de bord, thème sombre" src="docs/captures/tableau-de-bord.png" />
  </a>
</p>

MnemoDisk fait partie de la **clé TechFixer**, la clé de dépannage d'Ofbridge Lab. Il s'utilise aussi seul.

> **Première version en préparation.** Le téléchargement sera disponible dans les [releases](https://github.com/ofbridge-lab/MnemoDisk/releases).

---

## 💡 Pourquoi MnemoDisk ?

Contrôler un disque demande souvent trois ou quatre logiciels : un pour le SMART, un pour la surface, un pour la vitesse, un pour l'espace. MnemoDisk les réunit et explique le résultat en clair.

Il est né d'un cas d'atelier : un SSD affiché « Bon 100 % » par un outil courant, alors qu'il comptait 3868 secteurs incorrigibles. MnemoDisk croise donc plusieurs signaux avant de donner son verdict.

---

## 🩺 Santé du disque

- **Santé SMART** : une note et une explication en français. Un défaut grave limite la note, même si tout le reste va bien.
- **Usure SSD** : calculée selon le fabricant et le modèle.
- **Température** et **évolution dans le temps**.
- **Événements Windows** : les erreurs de disque enregistrées par Windows sont rapprochées de l'état du disque.
- **Détail technique** : attributs SMART et journaux internes, accessibles d'un clic.

> Une valeur illisible est affichée « indisponible », jamais inventée.

---

## 🔍 Surface et auto-tests

- **Test rapide** : cinq zones réparties sur le disque.
- **Scan de surface** : carte en temps réel des zones lentes ou illisibles, sans rien écrire.
- **Fichiers touchés** : recherche des fichiers situés sur les zones illisibles.
- **Auto-tests SMART** : les tests intégrés au disque, court ou étendu.

---

## ⚡ Benchmark

Vitesses en lecture et en écriture, séquentielles et aléatoires, mesurées avec DiskSpd de Microsoft. Une option **Lecture seule** évite d'écrire sur le support.

---

## 🗂️ Espace disque

Une carte des dossiers et des fichiers montre ce qui prend de la place, et une liste signale ce qui peut être récupéré. Cette page ne supprime rien : elle indique seulement.

---

## 🧹 Effacement

| Mode | Effet |
|---|---|
| **Rapide** | Supprime la table des partitions. Les données restent récupérables. |
| **Écrasement** | Écrit des zéros sur tout le disque, puis contrôle 128 zones. Non garanti sur un SSD. |
| **Sanitize** | Détection seule dans cette version. |

Le disque système et le support d'où MnemoDisk est lancé sont toujours refusés. Il faut déverrouiller, choisir le mode, puis écrire **OUI**.

> ⚠️ **L'effacement est irréversible.** Vérifie le disque choisi et sauvegarde tes données avant.

---

## 📋 Rapport

Un rapport HTML, en version **client** ou **technicien**, est créé sur le Bureau. Tu choisis les disques à y mettre ; les clés USB sont décochées par défaut.

<p align="center">
  <a href="docs/captures/rapport.png">
    <img width="650" alt="Rapport client : verdict, contrôles et mesures d'un SSD NVMe" src="docs/captures/rapport.png" />
  </a>
</p>

---

## 🔒 Données et vie privée

MnemoDisk n'envoie rien sur Internet. L'historique, les journaux et les rapports restent sur le PC, dans `C:\ProgramData\OfbridgeLab\DiskSuite\`.

Ces fichiers peuvent contenir le nom du PC et des numéros de série : relis-les avant de les partager.

---

## 📦 Installation

MnemoDisk est portable, sans installation.

**Avec la clé TechFixer** : MnemoDisk en fait partie. Ouvre le menu [TechfiXhub](https://github.com/ofbridge-lab/TechFixer-HUB), catégorie **Stockage**.

**Téléchargement seul** :

1. Télécharge `MnemoDisk_<version>_portable.exe` depuis les [releases](https://github.com/ofbridge-lab/MnemoDisk/releases).
2. Lance-le et choisis où extraire le dossier `MnemoDisk` : sur le PC ou sur une clé.
3. Dans ce dossier, lance `MnemoDisk.exe`.

L'exe n'est pas signé : Windows SmartScreen peut afficher un avertissement au premier lancement. L'empreinte SHA-256 du fichier est indiquée dans chaque release.

---

## 🖥️ Prérequis

- Windows 10 ou 11, 64 bits
- .NET Framework 4.8
- Droits administrateur (MnemoDisk les demande au lancement)

---

## ⚠️ Limites connues

- Certains boîtiers USB bloquent la lecture SMART : la santé est alors indisponible.
- Un bon résultat ne remplace pas une sauvegarde : un disque peut tomber en panne sans prévenir.

---

## 🤝 Signaler un problème

Un bug, une idée ? Ouvre une [issue](https://github.com/ofbridge-lab/MnemoDisk/issues) en indiquant le modèle du disque, le type de branchement et la version de Windows. Retire d'abord les numéros de série et le nom du PC.

---

## 📄 Licence

Copyright © 2026-2027 Ofbridge Lab. MnemoDisk est un **gratuiciel** : son utilisation est gratuite, y compris en atelier, mais **son code source n'est pas publié**. Ce dépôt sert à la présentation, aux téléchargements et au suivi des problèmes. Conditions complètes : [LICENSE.md](LICENSE.md).

Les composants tiers gardent leurs propres licences : voir [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<p align="center">
  <b><a href="https://ofbridgelab.blogspot.com/">Ofbridge Lab</a></b> ·
  <a href="https://ofbridgelab.blogspot.com/p/telechargement.html">Téléchargement</a> ·
  <a href="https://linktr.ee/ofbridgelab">Linktree</a>
</p>
