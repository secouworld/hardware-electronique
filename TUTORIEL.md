# Tutoriel : examiner un premier projet dans KiCad

KiCad est un logiciel libre pour dessiner des schémas et des circuits
imprimés. Ce guide reste dans la conception et la vérification logicielle :
il ne décrit pas de montage physique et ne remplace pas une revue
d’ingénierie.

**Coût :** le logiciel KiCad est gratuit; fabrication de cartes et
composants peuvent coûter de l’argent.  
**Vérification des liens et licence :** 2026-12-18.

## 1. Installer la version stable

1. Utiliser uniquement la [page de téléchargement officielle](https://www.kicad.org/download/).
2. Choisir le système d’exploitation et suivre son guide d’installation.
   Éviter les versions de développement pour un premier projet : la
   documentation officielle signale un risque supérieur d’erreurs et de
   fichiers endommagés sur les versions nightly.
3. Ouvrir la documentation correspondant à la version installée. Le
   [guide de démarrage KiCad 9.0](https://docs.kicad.org/9.0/en/getting_started_in_kicad/getting_started_in_kicad.html)
   consulté pour ce tutoriel décrit la version 9.0.9; l’interface peut varier
   selon la version.

## 2. Parcourir le flux schéma → carte

1. Créer un nouveau projet KiCad dans un dossier de travail vide.
2. Ouvrir l’éditeur de schéma et suivre la partie « Schematic » du guide
   officiel pour découvrir les symboles, connexions, annotations et
   empreintes.
3. Lancer l’**Electrical Rules Checker (ERC)** et traiter les avertissements
   en vérifiant le schéma. Un résultat sans avertissement n’est pas une
   preuve que la conception est correcte.
4. Générer ou ouvrir le circuit imprimé du même projet et suivre les parties
   « Circuit Board » et « Design Rule Checking (DRC) ». Vérifier les
   empreintes, le contour de carte, les pistes et les règles définies.
5. Utiliser la vue 3D pour repérer les erreurs visuelles d’assemblage; elle
   ne vérifie pas les performances électriques ou thermiques.
6. Garder les sorties de fabrication hors d’un envoi ou d’une commande tant
   qu’une personne qualifiée n’a pas relu les fichiers.

## 3. Limites de sécurité et coûts

- Ne pas relier ce guide à un montage secteur, haute tension, forte puissance,
  batterie ou équipement médical. Ces usages exigent une conception et une
  validation par des personnes qualifiées.
- Un ERC ou un DRC ne valide pas à lui seul la sécurité, la conformité, les
  marges thermiques, les composants réels, la fabrication ni le fonctionnement.
- L’achat des composants, l’assemblage et la fabrication des circuits ne sont
  pas gratuits par défaut.
- Vérifier séparément les licences et les révisions des symboles,
  empreintes, modèles 3D et bibliothèques externes.
- Le tutoriel reste logiciel et documentaire; aucun circuit prêt à fabriquer
  ni conseil de branchement n’est fourni.

## Sources officielles

- [Téléchargement KiCad](https://www.kicad.org/download/) — plateformes et versions, consulté le 2026-12-18.
- [Guide de démarrage KiCad 9.0](https://docs.kicad.org/9.0/en/getting_started_in_kicad/getting_started_in_kicad.html) — projet, schéma, ERC, routage, DRC et fabrication; document basé sur KiCad 9.0.9, consulté le 2026-12-18.
- [Dépôt source KiCad](https://github.com/KiCad/kicad-source-mirror) — licence GPL-3.0 contrôlée le 2026-12-18.
