# Quitoque - POC Conversion CTA

POC qui démontre l'ajout de CTAs de conversion dans un article du blog Quitoque, **sans toucher au reste du contenu ni au design original**.

**Article de référence** : [9 recettes de grand-mère](https://www.quitoque.fr/blog/article/recettes-grand-mere-plats-traditionnels)

## Aperçu en ligne

L'article avec les CTAs est consultable directement via GitHub Pages.

## Principe

Le HTML, le CSS et la structure originale du blog Quitoque sont conservés à l'identique. Seules **3 zones de contenu ont été enrichies** avec des CTAs visuels orientés conversion vers les pages produit (paniers).

## Les 3 CTAs ajoutés

### CTA 1 - Top de l'article (après l'intro)
- **Position** : juste avant la section "Les entrées de grand-mère"
- **Style** : bandeau vert (gradient Quitoque)
- **Message** : "Pas envie de cuisiner sans plan ?"
- **Cible** : `https://www.quitoque.fr/au-menu` (panier de la semaine)
- **Objectif** : capter l'utilisateur dès le début, avant qu'il ne consomme tout le contenu

### CTA 2 - Mid-article (entre les sections)
- **Position** : juste avant la section "Les plats familiaux"
- **Style** : encart crème avec bordure orange (Quitoque secondary)
- **Message** : "Et si on s'occupait des courses pour vous ?"
- **Cible** : `https://www.quitoque.fr/nos-paniers`
- **Objectif** : relancer l'attention au milieu de la lecture, avec un argument anti-charge mentale

### CTA 3 - Bas de l'article (avant la newsletter existante)
- **Position** : entre la dernière recette et le formulaire de newsletter Quitoque
- **Style** : bandeau vert plein avec ombre marquée
- **Message** : "Cuisinez plus, sans la charge mentale"
- **Cible** : `https://www.quitoque.fr/commander` (commande directe)
- **Objectif** : convertir le lecteur qui a consommé tout le contenu et qui est en pic d'engagement

## Pourquoi cette approche

L'article actuel du blog Quitoque génère un trafic massif mais ne pousse quasiment pas à la conversion. Les seuls éléments transactionnels sont :
- Le formulaire newsletter en fin d'article
- Quelques liens contextuels vers des recettes connexes

Aucun bandeau visuel ne pousse explicitement vers les paniers (le coeur business). Ce POC démontre qu'on peut intégrer 3 CTAs visuels efficaces sans dégrader l'expérience de lecture, en respectant la charte graphique existante.

## Structure des fichiers

```
quitoque-conversion-poc/
├── index.html       # Article original + 3 CTAs ajoutés
├── assets/          # Tous les fichiers CSS, JS, images du blog Quitoque (renommé depuis _files)
└── README.md        # Ce fichier
```

## Différences vs la version GEO

Ce POC est complémentaire au repo `quitoque-geo-poc` :
- **`quitoque-geo-poc`** : refonte complète du contenu pour optimisation GEO (Answer-First, FAQ, schema markup, tableau comparatif)
- **`quitoque-conversion-poc`** (ce repo) : conservation à l'identique du blog actuel, ajout uniquement de CTAs de conversion

Les deux approches peuvent être combinées en production.

---

POC réalisé par datashake dans le cadre de l'audit SEO + GEO Quitoque.
