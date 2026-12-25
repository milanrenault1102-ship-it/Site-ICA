# Journal des prompts : site ICA Final 8

- **LLM utilisé :** Claude Opus 5.6 (Anthropic), à toutes les étapes
- **Projet :** site vitrine fictif, M2 STAPS, Université Paris Nanterre
- Les prompts sont ceux réellement envoyés ; seules l'orthographe et la longueur ont été reprises.

## Étape 1 : définir le projet

**Prompt 1.** « ICA serait une organisation de MMA amateur. Le projet est de développer le MMA amateur en Île-de-France avec des championnats départementaux et un championnat final régional. Il y a 2 catégories de poids, donc 16 vainqueurs de département et 2 vainqueurs régionaux. »
- **Apport :** calcul du nombre de combattants et de combats, et repérage du trop grand nombre de combats par personne.
- **Correction :** le format de départ (32 prétendants par catégorie) était trop lourd.

**Prompt 2.** « Les championnats départementaux ont lieu sur un week-end, disons en février, puis le championnat régional en mai. »
- **Apport :** deux options de calendrier, toutes les compétitions en même temps ou étalées.
- **Choix :** deux départements par week-end, sur quatre week-ends.

**Prompt 3.** « OK, 16 prétendants par département et par catégorie, mais 2 catégories. »
- **Apport :** nouveau format à 256 combattants et 16 finalistes, avec un programme samedi et dimanche.

**Prompt 4.** « Le Final 8, je veux que ce soit un événement prestigieux et bien communiqué, avec une arène de 700 places payantes mais pas hors de prix, et une diffusion sur Twitch de bonne qualité. »
- **Apport :** grille de tarifs à 10, 18 et 35 €, plan de communication de mars à mai.
- **Correction :** l'IA proposait une pesée officielle le vendredi. Après vérification sur le formulaire de la FMMAF, la pesée amateur a lieu le jour du combat. Le vendredi est devenu un simple face-à-face.

## Étape 2 : chiffrer et structurer le contenu

**Prompt 5.** « Le but est de proposer des animations, une buvette, etc. Je te laisse compter les dépenses en prenant tout en compte. Pour les recettes : un sponsor, la billetterie, une subvention de la ville, les pubs et les dons sur Twitch et YouTube. »
- **Apport :** budget à trois scénarios. Le budget de communication (3 410 €) et l'objectif de 65 % de remplissage de la page Informations en viennent.
- **Limite :** les prix sont des estimations de l'IA, pas des devis.

**Prompt 6.** « Sans parler de budget, fais-moi un récapitulatif de l'organisation : ce que c'est, son but, puis le projet, le programme et le déroulé. »
- **Apport :** base des textes des pages Événement et Combats.

**Prompt 7.** « C'est -70 et -93, les deux catégories. »
- **Correction :** la première version indiquait -90 kg, qui ne semblait pas être une catégorie du MMA amateur.

## Étape 3 : créer le site

**Prompt 8.** « Crée-moi un site internet. Contexte : les tournois départementaux sont déjà passés, maintenant place au Final 8. Respecte chaque étape et la structure imposée du document : accueil, information, formulaire d'inscription (billetterie), une page événement et 2 autres pages libres. Ajoute l'affiche des 2 combats attendus (92 vs 75 et 78 vs 95). »
- **Apport :** les 6 pages HTML, la feuille style.css, et la fiche marketing.
- **À vérifier :** lien du formulaire, affichage sur téléphone, dates et horaires, cohérence des chiffres du pipeline et des KPI.

## Étape 4 : tests et ajustements

**Prompt 9.** « Mon formulaire doit contenir à peu près 6 questions. Lesquelles sont les plus pertinentes pour ce site ? »
- **Apport :** une sélection de 6 questions, chacune reliée à un KPI ou à une étape du pipeline.
- **Choix :** formulaire créé à la main dans Google Forms. La première proposition de l'IA, à 12 questions, était trop longue.

**Prompt 10.** « J'ai créé le formulaire, comment je l'ajoute ? »
- **Apport :** ajout du lien dans la page Billetterie et vérification de l'accès public.
- **Correction :** la page Informations annonçait des données que le formulaire ne demande pas (âge, téléphone, département). La liste a été alignée.

## Sources

**Images**

| Élément | Origine | Licence |
|---|---|---|
| images/affiche-final8.jpg | Affiche créée par l'équipe. Date, lieu et catégories remplacés avec Claude | Création du projet |
| images/plan-salle.svg | Dessin vectoriel généré avec Claude | Création du projet |
| images/favicon.svg | Dessin vectoriel généré avec Claude | Création du projet |
| fonts/archivo.woff2 | Police Archivo, Omnibus-Type (paquet Fontsource) | SIL Open Font License 1.1 |

**Informations vérifiées en ligne (décembre 2026)**

- Pesée des amateurs le jour du combat : formulaire de demande de tournoi FMMAF, https://form.jotform.com/230812893321352
- Hexagone MMA à Bordeaux, dès 39 € : https://openagenda.com/agendas/1108324/events/50642773
- Octogone MMA, de 30 à 149 € : https://www.jds.fr/artistes/octogone-cage-33456_N
