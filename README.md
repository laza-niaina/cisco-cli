# CISCO CLI

**Outil en ligne de commande** pour la consultation des résultats d'examens officiels du **Ministère de l'Éducation Nationale de Madagascar**.

Consultez les résultats du **CEPE**, du **BEPC** et du **CAE/EP2026** directement depuis votre terminal, sans navigateur.

> **⚠️ Avis — Données du MEN**  
> Ce projet permet d'accéder aux données publiques du Ministère de l'Éducation Nationale de Madagascar.  
> Les données consultées via cet outil restent la propriété du MEN. Veuillez respecter leurs conditions d'utilisation.

## Fonctionnalités

- **Recherche par matricule**: Interrogez les résultats avec un numéro matricule
- **Recherche par nom**: Recherchez les résultats à partir du nom d'un candidat
- **Liste des CISCO**: Affiche les Circonscriptions Scolaires (CISCO) disponibles
- **Formats de sortie**: Texte formaté ou JSON
- **Sortie colorée**: Résultats en vert (admis) / rouge (non admis)

## Installation

```bash
# Cloner le dépôt
git clone https://github.com/laza-niaina/cisco-cli.git
cd cisco-cli

# Installer les dépendances
npm install

# Installer globalement (optionnel)
npm link
```

## Utilisation

```bash
cisco search <matricule|nom> [options]
cisco list [options]
cisco help
```

### Recherche par matricule

```bash
cisco search 034*****-T05/03
```

### Recherche par nom

```bash
cisco search "RAKOTO Fnampiny"
```

### Recherche avec type d'examen

```bash
cisco search 034*****-T05/03 --exam cepe
cisco search "RAKOTO" --exam bepc
```

### Sortie au format JSON

```bash
cisco search 034*****-T05/03 --format json
```

### Lister les CISCO disponibles

```bash
cisco list
cisco list --exam bepc
```

## Options

| Option         | Description      | Valeurs                   |
| -------------- | ---------------- | ------------------------- |
| `-e, --exam`   | Type d'examen    | `cepe` (défaut) ou `bepc` |
| `-f, --format` | Format de sortie | `text` (défaut) ou `json` |

## Examens supportés

- **CEPE** — Certificat d'Études Primaires Élémentaires
- **BEPC** — Brevet d'Études du Premier Cycle
- **CAE/EP2026** — Certificat d'Aptitude à l'Enseignement / Enseignement Primaire

Les données proviennent du serveur officiel du MEN (Ministère de l'Éducation Nationale).

## Script de test

Un script de scan séquentiel est fourni pour tester des plages de matricules :

```bash
node random-test.js -n 50 -d 1400 -c T05 -s 03
```

Options du script :

| Option          | Description                   | Défaut |
| --------------- | ----------------------------- | ------ |
| `-n, --nombre`  | Nombre de matricules à tester | `50`   |
| `-d, --debut`   | Numéro de début               | `1400` |
| `-c, --centre`  | Code centre (ex: T05, A01)    | `T05`  |
| `-p, --prefixe` | Préfixe à 3 chiffres          | `034`  |
| `-s, --suffixe` | Suffixe                       | `03`   |
| `-e, --exam`    | Type d'examen                 | `cepe` |

## Licence

[MIT](LICENSE)

---

_Outil non officiel — Les données appartiennent au Ministère de l'Éducation Nationale de Madagascar._
