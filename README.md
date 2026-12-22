# Sentinel-Z — Maintenance Prédictive Industrielle (Python)

Script Python léger (100 % bibliothèque standard, zéro dépendance externe) conçu pour surveiller des flux de capteurs industriels (température, vibrations, courant) et détecter les anomalies **avant la panne** grâce à un **score Z dynamique sur fenêtre glissante**.

---

## Fonctionnalités

- **Détection d'anomalies temps réel** : calcul automatique de la moyenne et de l'écart-type sur fenêtre glissante.
- **Protection anti-pollution de la référence** : les mesures anormales ne sont jamais ajoutées à l'historique normal, afin d'éviter qu'une dérive progressive ne soit considérée comme normale.
- **Escalade intelligente des niveaux d'urgence** :
  - `NORMAL` : fonctionnement conforme.
  - `ALERTE` : écart modéré (`|Z| >= 2.5`) → inspection préventive recommandée.
  - `CRITIQUE` : écart fort (`|Z| >= 4.0`) → intervention immédiate.
  - `ARRÊT D'URGENCE` : 3 anomalies consécutives détectées.
- **Lecture de fichiers CSV** (avec création automatique d'un jeu de données de démonstration).
- **Journalisation automatique** : chaque alerte est horodatée et sauvegardée dans `log.txt`.
- **Compatible smartphone** : fonctionne directement sur **Pydroid 3** (Android) comme sur PC/serveur.

---

## Structure du projet

```text
.
├── moniteur_industriel.py   # Script principal de détection et d'alerte
├── capteur_donnees.csv      # Données capteurs (généré automatiquement au 1er lancement)
├── log.txt                  # Historique des alertes (généré automatiquement)
└── README.md                # Documentation du projet
