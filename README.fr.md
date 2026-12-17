# Musée biblique 3D · Modèles Blender libres

<p align="center"><a href="README.md">English</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <b>Français</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)

Des modèles Blender modifiables de lieux de la Bible et des premiers siècles de l’histoire de l’Église. Chaque œuvre citée est créditée et accompagnée d’un lien vers l’original. Ce sont les modèles du musée en ligne **[3dbiblemuseum.org](https://3dbiblemuseum.org/?lang=fr)**.

**[Visiter le musée](https://3dbiblemuseum.org/?lang=fr)** · **[Parcourir le Second Temple](https://3dbiblemuseum.org/jerusalem?lang=fr)** · **[Vérifier, corriger ou contribuer](#vérifier-corriger-ou-contribuer)**

![Le vestibule et le parvis intérieur du Second Temple](previews/second-temple.jpg)

| Le Grand Théâtre, milieu du Iᵉʳ siècle | Le Grand Théâtre, milieu du IIᵉ siècle | La basilique Saint-Jean, fin du VIᵉ siècle |
| --- | --- | --- |
| ![Le théâtre d’Éphèse au temps de Paul](previews/great-theatre-1st-century.jpg) | ![Le théâtre romain après son remaniement](previews/great-theatre-2nd-century.jpg) | ![La basilique à coupoles sur la colline d’Ayasuluk](previews/basilica-of-st-john.jpg) |

## Modèles

| Lieu | Bâtiment | Avec ses environs | Crédits |
| --- | --- | --- | --- |
| Jérusalem, vers 66 apr. J.-C. | [second-temple.blend](models/01-jerusalem-second-temple/second-temple.blend) | [second-temple-surroundings.blend](models/01-jerusalem-second-temple/second-temple-surroundings.blend) | [Œuvres citées](models/01-jerusalem-second-temple/CREDITS.md) |
| Éphèse, milieu du Iᵉʳ siècle | [great-theatre-1st-century.blend](models/02-ephesus/great-theatre-1st-century.blend) | [great-theatre-1st-century-surroundings.blend](models/02-ephesus/great-theatre-1st-century-surroundings.blend) | [Œuvres citées](models/02-ephesus/CREDITS.md) |
| Éphèse, milieu du IIᵉ siècle | [great-theatre-2nd-century.blend](models/02-ephesus/great-theatre-2nd-century.blend) | [great-theatre-2nd-century-surroundings.blend](models/02-ephesus/great-theatre-2nd-century-surroundings.blend) | [Œuvres citées](models/02-ephesus/CREDITS.md) |
| Éphèse, fin du VIᵉ siècle | [basilica-of-st-john.blend](models/02-ephesus/basilica-of-st-john.blend) | [basilica-of-st-john-surroundings.blend](models/02-ephesus/basilica-of-st-john-surroundings.blend) | [Œuvres citées](models/02-ephesus/CREDITS.md) |

Le Second Temple et [Éphèse](https://3dbiblemuseum.org/ephesus?lang=fr) sont ouverts sur le site. Vous pouvez aussi télécharger leurs modèles ici.

Le site, l’audioguide et les films sont disponibles en neuf langues : anglais, hébreu, grec, allemand, espagnol, portugais, français et chinois, en caractères traditionnels et simplifiés.

## Ouvrir un modèle

Sur la [page d’accueil du dépôt](https://github.com/leveo/3dbiblemuseum-open-source), cliquez sur **Code › Download ZIP** pour télécharger tous les modèles (environ 200 Mo). Git n’est pas nécessaire. Pour un seul fichier, choisissez-le dans le tableau ci-dessus, puis cliquez sur **Download raw file**. Utilisez Blender 5.2 ou une version plus récente. Les textures sont incluses dans chaque fichier de bâtiment. Un fichier avec les environs est lié au bâtiment placé à côté de lui. Gardez donc les deux dans le même dossier.

- Une unité correspond à un mètre et l’axe Z pointe vers le haut.
- Les collections séparent les parties restituées des ajouts conjecturaux et des éléments de présentation.
- Dans un fichier de bâtiment, chaque objet porte dans ses propriétés personnalisées un identifiant `id`, l’élément auquel il appartient, `component`, et un titre, `title`.
- Dans le Second Temple, n’affichez qu’une entrée du vestibule à la fois : `B · 14A`, ou les deux collections `14B`. Elles suivent des récits antiques différents. Le fichier s’ouvre avec `14A`.
- Dans le même fichier, **Scene › Custom Properties › Walk openings** ouvre les portes du Temple et écarte le voile de devant.
- L’intérieur du Saint des Saints suit la Mishna : deux voiles, des murs couverts de feuilles d’or et une pierre basse. Là où le texte ne donne ni dimension ni motif, les détails sont une proposition de notre part.
- La salle qui le précède abrite le chandelier, la table avec les pains et l’autel des parfums. La Bible et les textes rabbiniques en donnent l’ordre. Les distances exactes sont notre choix.
- Le grand prêtre se tient près du grand autel, avec un mouton pour l’holocauste, et une seconde fois dans la salle. Six autres offrandes sont masquées dans `B · 11B`. N’en affichez qu’une à la fois et masquez le mouton.
- Dans un fichier avec les environs, la ligne de temps comporte des repères pour les saisons et les heures d’ensoleillement.

## Jusqu’où s’y fier

Ce sont des restitutions fondées sur la recherche, et non des relevés. Une grande partie de chaque bâtiment a disparu. Là où les indices manquent, la forme est une proposition de notre part, et pour certaines parties sur lesquelles les spécialistes divergent, nous avons dû retenir une solution. Les maisons, les arbres et la végétation des environs sont là à titre d’illustration. Aucun des auteurs ou institutions cités dans les crédits n’a relu ni cautionné ce travail, et aucun spécialiste indépendant n’a encore examiné les modèles.

Les modèles ont été réalisés pour le Musée biblique 3D avec OpenAI Codex, Claude d’Anthropic, Blender et Python. Dans le Second Temple, le grand prêtre, certains animaux et les récipients de farine proviennent de maillages générés avec Tripo Studio. Le mouton et le taureau adaptent des modèles CC0 de Grab3D, et les arbres de tous les environs ont été générés avec ProcThreeTree. Les [crédits](models/01-jerusalem-second-temple/CREDITS.md) détaillent ces éléments et leurs conditions.

Cette traduction a été réalisée avec l’aide de l’intelligence artificielle. La relecture par des spécialistes indépendants et la vérification par des locuteurs natifs restent à faire.

## Vérifier, corriger ou contribuer

Nous aimerions que des spécialistes mettent ces modèles à l’épreuve. Si vous travaillez en archéologie, en histoire ancienne, en études bibliques ou juives, en architecture ou en conservation, c’est votre avis qui nous aiderait le plus. Les musées et les modélisateurs expérimentés sont également les bienvenus.

- **Vérifier.** Comparez aux sources une mesure, un mur ou un bâtiment entier. Dites-nous ce qui tient aussi bien que ce qui ne tient pas.
- **Corriger.** Dites-nous ce qui est faux et quelle source le montre.
- **Contribuer.** Apportez une publication qui nous a échappé, vos propres recherches, une meilleure lecture d’un plan ou l’idée d’un nouveau lieu.

[Ouvrez un ticket (issue)](https://github.com/leveo/3dbiblemuseum-open-source/issues/new) en indiquant le modèle, l’`id` de l’objet et une source que nous pouvons consulter. Pour nous écrire en privé, utilisez le [formulaire du site](https://3dbiblemuseum.org/about?lang=fr&kind=review#contribute) ou l’adresse [contributions@3dbiblemuseum.org](mailto:contributions@3dbiblemuseum.org).

En mode [Recherche](https://3dbiblemuseum.org/jerusalem?lang=fr&audience=research), chaque partie du Second Temple présente ses fondements, les autres interprétations et ce que l’on ignore encore. La page [À propos](https://3dbiblemuseum.org/about?lang=fr) explique notre méthode et le rôle de l’IA.

**Et ensuite ?** Nous vérifions chaque remarque dans sa source. Les éditions achevées sont exportées ici depuis l’atelier du musée. Une correction paraît donc avec l’édition suivante. Pour la même raison, proposez les modifications d’un `.blend` dans un ticket et non par une pull request.

Si vous le souhaitez, nous vous nommons dans les crédits. Ce que vous envoyez reste à vous. En l’envoyant, vous nous autorisez à l’utiliser dans les expositions, dans nos publications et dans ces modèles, selon la licence de chacun.

## Licence

Copyright (C) 2026 3dbiblemuseum.

Les modèles, les textures et les aperçus sont publiés sous licence [Creative Commons Attribution - Partage dans les mêmes conditions 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/deed.fr) (CC BY-SA 4.0). Vous pouvez les partager et les adapter, y compris à des fins commerciales, à condition :

- de citer les auteurs et de mettre un lien vers la licence
- d’indiquer ce que vous avez modifié
- de partager un modèle adapté sous la même licence.

Une mention à copier :

> 3dbiblemuseum, CC BY-SA 4.0, https://github.com/leveo/3dbiblemuseum-open-source

**Les images et les vidéos ne demandent que cette mention.** C’est une autorisation supplémentaire de notre part : ce que vous produisez en rendu à partir des modèles, comme une diapositive, une vidéo ou une page imprimée, n’a pas à porter la même licence.

Ce résumé ne constitue pas un avis juridique. Seul le texte de [`LICENSE`](LICENSE) fait foi.

Les œuvres citées dans les crédits appartiennent à leurs auteurs et gardent leurs propres conditions. Chaque `.blend` contient les mêmes crédits dans un bloc de texte nommé `LICENCE AND CREDITS`.
