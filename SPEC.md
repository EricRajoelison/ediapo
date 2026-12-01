# eDiapo : cahier des charges du MVP

## But

Aider les créateurs de diapos du culte du dimanche à produire la diapo automatiquement à partir d'étapes saisies, la modifier, la faire valider par une autre personne, puis l'exporter en PDF.

Vocabulaire : voir `GLOSSARY.md`.

## Organisation du code

Trois dépôts git, au même niveau dans `eDiapo/` :
- `ediapo` : ce dépôt de référence (glossaire, cahier des charges, décisions).
- `ediapo-backend` : Java 21, Spring Boot, Maven, PostgreSQL, API REST.
- `ediapo-frontend` : React, TypeScript, Vite.

Claude Code travaille dans un seul dossier à la fois : une session par dépôt.

## Fonctionnalités du MVP

### Création d'une diapo
Champs : titre, numéro de liturgie (1 à 4), date du culte, couleur du thème. La première slide affiche titre, liturgie et date. La couleur du texte (blanc ou noir) est choisie automatiquement selon la couleur du thème.

### Étapes
Le créateur ajoute, supprime et réordonne les étapes. Sept types :
1. **Chant** : numéro du chant et strophes choisies. Une slide par strophe. Le texte vient de l'API fihirana.org (voir « Intégrations »). Il reste modifiable.
2. **Lecture biblique** : référence et version (français ou malgache). Le texte vient de YouVersion. Seule la référence est stockée. Les lectures longues sont découpées en slides par groupes de versets, sans couper un verset. Le texte n'est pas modifiable au MVP.
3. **Déclaration de foi** : texte choisi dans une petite liste modifiable, ou saisi à la main.
4. **Prière** : texte saisi.
5. **Image** : fichier téléversé, 5 Mo maximum, stocké dans PostgreSQL.
6. **Nouvelles de l'église** : texte libre, éventuellement en liste à puces.
7. **Slide libre** : titre et texte au choix.

### Écran de travail
Trois zones : liste des étapes à gauche (avec « Ajouter une étape », monter, descendre, supprimer), aperçu des slides au centre, panneau de saisie à droite. Le validateur voit le même écran sans la saisie, avec la zone de remarques à droite.

### Rôles et accès
Pas de comptes. Chaque diapo a un lien privé non devinable. Un champ choisit le rôle (créateur ou validateur) et le prénom pour signer les remarques. N'importe qui ayant le lien peut se déclarer validateur : acceptable pour le MVP, à remplacer par de vrais comptes plus tard.

### Validation
Statuts : brouillon → à valider → à corriger → validé.
- Le créateur passe de « brouillon » à « à valider ».
- Le validateur ne modifie pas les slides. Il laisse des remarques globales à la diapo, puis choisit « à corriger » ou « validé ».
- Une diapo validée est verrouillée. Le créateur peut la rouvrir.
- Le créateur peut marquer chaque remarque comme « traitée ».
- Pas de temps réel : il faut actualiser la page. Si deux sauvegardes se croisent, la dernière l'emporte.

### Export PDF
Bouton « Exporter en PDF » : impression du navigateur avec une feuille de style d'impression en 16:9. Rien de spécifique côté serveur.

### Interface
Uniquement en français. Le contenu des lectures peut être en malgache : la police du thème doit gérer les caractères du malgache.

## Intégrations

### Chants : fihirana.org
- Base : `https://fihirana.org/wp-content/plugins/fihirana/api/post.php`, requêtes GET.
- `d=idsearch&da=<ID>` : recherche par numéro (`427`, `AN12`, `TS10`, `FF6`). `d=textsearch&da=q%3D<texte>%26l%3D<max>` : recherche par texte. `r=json` demande le JSON.
- La doc cite une syntaxe `427:1-2-3` pour ne garder que certaines strophes (usage dans l'API non confirmé).
- Non documenté : structure du JSON, authentification, quotas, licence, droits d'auteur.
- État au 2026-12-01 : tous les appels testés, y compris l'exemple de la doc, renvoient HTTP 500.
- Décision : développer derrière une interface avec des **données fictives**. Contacter fihirana.org pour la structure du JSON, les conditions d'usage et l'erreur 500. Repli si l'API est inutilisable : saisie manuelle des chants.

### Versets : YouVersion
- Base : `https://api.youversion.com/v1`. Clé d'application dans l'en-tête `X-YVP-App-Key`, créée sur platform.youversion.com.
- Il faut accepter la licence de chaque version de Bible utilisée.
- Lister les versions : `GET /v1/bibles?language_ranges[]=fr` (et `mg`). Passage : `GET /v1/bibles/{id}/passages/JHN.3.16-18`. Une plage sur deux chapitres renvoie 404 : demander chaque chapitre séparément.
- La clé reste dans une variable d'environnement du backend, jamais dans git ni dans le navigateur. Le navigateur n'appelle jamais YouVersion directement.
- En dev, on appelle l'API réelle.
- À vérifier : disponibilité de Louis Segond et du Baiboly Malagasy, quotas, et surtout les conditions d'utilisation (stockage, export PDF). Elles n'ont pas été lues. D'où la décision de ne stocker que la référence.
- Attribution du copyright de la version à afficher avec le texte (champs `copyright` ou `promotional_content`).

## Hors MVP

- Déroulés de liturgie préremplis (1 à 4)
- Vrais comptes et droits d'accès
- Temps réel
- Choix de thème avancé
- Export PDF côté serveur
- Remarques par slide
- Stockage de fichiers pour les images
- Hébergement : développement en local d'abord (PostgreSQL dans Docker). Pas de budget : offres gratuites à vérifier au moment de la mise en ligne.

## Actions en attente côté produit

1. Créer la clé YouVersion, accepter les licences, indiquer quelles versions fr et mg apparaissent.
2. Contacter fihirana.org.
3. Fournir les textes des déclarations de foi utilisées.
4. Lancer une recherche sur les conditions d'utilisation de YouVersion (stockage, export).
