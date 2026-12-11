# Marisurv

Suite d'expertise maritime : draft survey (UN/ECE), bunker survey (ASTM D1250 54B/54D), plan de chargement et d'arrimage (vraquiers, pétroliers, porte-conteneurs), stabilité, efforts tranchants et moments fléchissants, ségrégation IMDG.

**Application :** https://macaintyrsossoukpe-cyber.github.io/marisurv/

Application web installable (PWA), fonctionne hors ligne.
- Android (Chrome) : menu ⋮ → « Installer l'application »
- Windows (Chrome / Edge) : icône « Installer » dans la barre d'adresse
- iPhone (Safari) : Partager → « Sur l'écran d'accueil »

Les données sont enregistrées sur chaque appareil. Transfert et sauvegarde : onglet Rapports → Exporter / Importer JSON.

## Marisurv Ops (supercargo)

`ops/` — optimisation du chargement / déchargement à quai : affectation dynamique des grues de bord et de quai aux cales (suppression de la cale longue), relèves et repas, pluie, pannes (Monte-Carlo P50/P80), camions et magasin, passes de résistance, suivi du réalisé et replanification, temps de planche (surestaries / prime de célérité), leviers de gain chiffrés. Relié à Marisurv : import des navires et envoi des étapes au plan de chargement pour le contrôle des efforts tranchants et moments fléchissants.

Adresse : https://macaintyrsossoukpe-cyber.github.io/Marisurv/ops/
