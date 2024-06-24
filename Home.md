Le chef d'œuvre n'est pas un concours de start-up, pas une innovation, pas non un produit fini, pas même un MVP. C'est un prototype.

# Projet Spot-me

Le projet Spot-me permet de géolocaliser des évènements, des bons plans, des bonnes tables pour les partager avec une communauté. L'application s'adresse au grand public et qui utilisera majoritairement sn téléphone portable. Cependant l'application sera utilisable avec son ordinateur de bureau.  

## Principales fonctionnalités 
- Créer un compte (visiteur - utilisateur non enregistré)
- S'authentifier (utilisateur enregistré)
- Modifier son mot de passe (spoter)
- Ajouter des spots (spoter)
- Modifier des spots (spoter)
- Supprimer des spots (spoter)
- Consulter ses spots (spoter)
- Accéder aux spots des autres utilisateurs (tout le monde)
- Ajouter des spots en favoris (spoter)
- Retrouver ses spots favoris (spoter)

## Acteurs (rôles)
- Visiteur (utilisateur non enregistré): un futur utilisateur qui n'a pas encore créer de compte 
- Anonyme (utilisateur enregistré) : utilisateur enregistré qui n'est pas authentifié
- Spoter (enregistré) : un utilisateur qui est authentifié et qui partage ses spots

## Divers
- Persona : utilisateur idéal avec son identité, culture, objectifs et ses frustrations
- Benchmark, SWOt, MOSCOW
- Gestion de projet
- A partir du moment ou des fonctionnalités sont détaillées: maquettage, charte graphique (couleurs, iconographie, polices)

## Conception et modélisation de la base de données

### Dictionnaire des données 

### Entité : spot 

| Attribut | Type | Longueur/précision | Obligatoire | Exemple |
| -------- | ---- |------------------- | ----------- |---------|
|**Nom** | Texte | 200 | Oui | Bowling des dunes |
| Description | Texte | 20000 | Non | Un super Bowling en famille |
| Image |  Texte |  60 | Non | ui-zaiuaoi-fyuiahhuafu.png |
| **Latitude** | Décimal | 9,6 | Oui | 48.78787978 |
| **Longitude** | Décimal | 9,6 | Oui | 2.285667 |

