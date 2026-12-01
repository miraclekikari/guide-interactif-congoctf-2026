🛡️ CongoCTF 2026 — Quartier Général & Guide Tactique

Application web interactive (SPA) de préparation et de coordination pour notre équipe de 4 étudiants (L2 Informatique) participant au CongoCTF 2026 organisé par l'ANSSI Congo et GTC.

📅 Calendrier de la Compétition

Pré-qualifications (En ligne) : Mercredi 2 décembre 2026 (Durée : 120 minutes)

Publication des résultats (Top 40) : 6 décembre 2026 à 12h00

Finale Nationale (Présentiel - Brazzaville) : 8 et 9 décembre 2026

🗂️ Structure du Dépôt

congoctf-2026-qg/
├── index.html                  # Tableau de bord interactif (Révisions, Simulateur Crypto, Checklist)
├── README.md                   # Documentation de l'équipe
└── outils-equipe/
    ├── crypto/                 # Scripts Python (XOR, RSA, AES) de l'équipe
    ├── reverse/                # Notes d'analyse Ghidra, jadx, strings
    └── writeups-finale/        # Rapports techniques obligatoires (Top 10 Finale)


👥 Répartition de l'Équipe (4 Joueurs)

Binôme A — Pôle Cryptographie (2 joueurs) : Décodages rapides (CyberChef, dCode), scripts Python (pycryptodome, gmpy2).

Binôme B — Pôle Reverse Engineering (2 joueurs) : Analyse statique/dynamique (file, strings, upx, Ghidra, jadx, dnSpy).

🚀 Lancer le site en local ou sur GitHub Pages

En local : Ouvrez simplement index.html dans votre navigateur (aucun serveur requis).

En ligne (GitHub Pages) : Activez Settings > Pages > Branch: main sur ce dépôt pour obtenir un lien partageable avec toute l'équipe.
