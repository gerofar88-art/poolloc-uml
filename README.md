# PoolLoc — Cahier des charges et conception UML

Dossier de conception d'une plateforme web de **location de piscines entre particuliers**, réalisé en équipe de 3 dans le cadre de l'UE *Conception Objet* (L3 Informatique, semestre 5, Université de Lorraine, décembre 2026).

Le projet couvre l'analyse et la modélisation complètes de l'application, de l'expression des besoins jusqu'au modèle de données.

## Contenu du dossier

- **Cahier des charges** : [`PoolLoc_cahier_des_charges.pdf`](PoolLoc_cahier_des_charges.pdf) (37 pages).
- **Modélisation** :
  - diagramme de contexte statique ;
  - cas d'utilisation globaux et spécifications détaillées (inscription, validation, authentification, profils, piscines, disponibilités, recherche, réservations, participants, listes d'amis, signalements, messagerie, conversation, modération) ;
  - diagrammes de séquence, d'activité et d'états ;
  - diagramme de classes, schéma entité-association et dictionnaire des données.

## Périmètre fonctionnel

- **Compte utilisateur** : inscription avec dépôt de pièce d'identité, validation par un modérateur, authentification, réinitialisation du mot de passe, gestion du profil.
- **Piscines** : publication, description, photos, disponibilités et recherche multicritères.
- **Réservations** : demande, traitement par le propriétaire, participants, annulation, gestion des problèmes.
- **Social** : listes d'amis, messagerie et signalement de profils.

## Technologies et outils

UML · PlantUML · Graphviz (`.dot`) · LaTeX (PDF final inclus)

## Sources

```
PoolLoc_cahier_des_charges.pdf   # Document final
main.tex                         # Source LaTeX principale
autres_cas.tex                   # Spécifications complémentaires
src/                             # Diagrammes PlantUML et Graphviz
img/                             # Figures exportées pour la compilation
```

Pour régénérer le PDF (MiKTeX ou TeX Live) :

```bash
pdflatex main.tex
pdflatex main.tex
pdflatex main.tex
```

## Auteur

Projet réalisé en équipe de 3 — Licence Informatique, Université de Lorraine (FST Nancy), 2026.

## Licence

[MIT](LICENSE)
