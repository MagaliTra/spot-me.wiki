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
| Image |  Texte |  41 | Non | ui-zaiuaoi-fyuiahhuafu.png |
| **Latitude** | Décimal | 9,6 | Oui | 48.78787978 |
| **Longitude** | Décimal | 9,6 | Oui | 2.285667 |


### Entité : catégorie 

| Attribut | Type | Longueur/précision | Obligatoire | Exemple |
| -------- | ---- |------------------- | ----------- |---------|
|**Nom** | Texte | 200 | Oui | Restaurant |cinéma, bar |


### Modèle Conceptuel des Données (MCD)
<img width="272" alt="modele-conceptuel" src="https://github.com/MagaliTra/spot-me/assets/111710154/1913d285-97a6-4973-b0cf-323612ce7277">

### Modèle logique des données Relationnelles (MLD-R)
<img width="263" alt="modele_logique-des_donnees_relationnelles" src="https://github.com/MagaliTra/spot-me/assets/111710154/6272c254-fafb-4b35-b32a-153ee4547315">

### Modèle physique des données (MPD)

```
CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   Spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   CONSTRAINT t_spots_pkey PRIMARY KEY(spot_name, spot_lat, Spot_lng)
);

```

##Implémentation de la base de données
### Script DDL de mise en place de la base de données

```

CREATE TABLE categories(
    category_name VARCHAR(100),
    CONSTRAINT t_categories_pkey PRIMARY KEY(category_name),
    CONSTRAINT t_categories_pkey PRIMARY KEY(category_name)

)CREATE TABLE categories(
    category_name VARCHAR(100),
    CONSTRAINT t_categories_pkey PRIMARY KEY(category_name),

);
DROP TABLE IF EXISTS t_spots;

CREATE TABLE t_spots(
    id_spot INT GENERATED ALWAYS AS IDENTITY, --SERIAL
    spot_name VARCHAR(200),
    spot_lat DECIMAL(9,6),
    spot_lng DECIMAL(9,6),
    spot_desc VARCHAR(2000),
    spot_img VARCHAR(41),
    CONSTRAINT t_spots_pkey PRIMARY KEY(id_spot),
    CONSTRAINT t_spots_categories_fkey FOREIGN KEY (category_name) FOREIGN KEY REFERENCES t_categories(category_name)
);

```

### Script DML d'initiation des données 

``` sql
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name, spot_lat, spot_lng, spot_desc)
VALUES ('Dickens', 34.27639, 2.88999, 'English School')

```