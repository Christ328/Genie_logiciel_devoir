# Projet de sécurisation des motocyclettes à l'UNSTIM

**Démarrage biométrique par empreinte digitale : analyse et modélisation UML**

| | |
|---|---|
| Auteur | GANGNEHESSOU Christanel |
| Classe | GMM2 |
| Cours | Génie logiciel |
| Établissement | UNSTIM, site d'Abomey |
| Année académique | 2026-2027 |

Il faut noter que le word qui avait soumis ne fonctionnait pas correctement et donc un nouveau pdf a été soumis avec les liens fonctionnant correctement . Notons qu'avant ça , les liens avaient été placés dans le README régulièrement . 
Les liens ne marchent dans le document qu'après avoir téléchargé le document sinon le télécharger dans le README ci après

## 1. Contexte

En janvier 2025, l'UNSTIM a enregistré quatre cas de vols de motos. La présidente des étudiants a lancé un hackathon pour sécuriser les motos grâce à un démarrage biométrique. Ce travail présente l'analyse complète du dispositif et sa modélisation en cinq diagrammes UML.

## 2. Contenu du livrable

| Élément | Description |
|---|---|
| `Projet_securisation_motos_UNSTIM_GANGNEHESSOU | Document d'analyse: problème, acteurs, besoins, règles de gestion, scénarios, classes candidates, architecture, risques, tests, bonus. |
| Lien 1 (Lucidchart) | Diagrammes de **cas d'utilisation**, de **classes** et d'**activités**. |
| Lien 2 (Lucidchart) | Diagrammes de **séquence** et de **composants**. |
| `README.md` | Ce guide d'utilisation. |

Voici les liens 

https://lucid.app/lucidchart/4a714632-3529-485b-96a4-6fa2e61a38d3/edit?viewport_loc=-1844%2C-1042%2C3508%2C2128%2C0_0&invitationId=inv_8fa9a658-374a-44b6-a07c-095a4bcd0999



https://lucid.app/lucidchart/bcc0dfe0-f8a2-439f-af92-9f97dab68550/edit?viewport_loc=-214%2C-924%2C4345%2C2636%2C0_0&invitationId=inv_3fa7c37c-a037-4b83-b99a-4a6ee86d355d

## 3. Comment utiliser ce travail

### Étape 1 : lire le document

1. Ouvrir le fichier avec Word ou LibreOffice.
2. Lire dans l'ordre. Les sections 1 à 8 posent le problème, les besoins et les règles. Elles servent de base commune aux diagrammes.
3. La section 9 explique ce que chaque diagramme doit montrer. Un lien vers le diagramme correspondant figure à côté de chaque sous-section.
4. La section 15 regroupe les deux liens Lucidchart.

### Étape 2 : consulter les diagrammes

| Diagramme | Où le trouver | Section du document |
|---|---|---|
| Cas d'utilisation | Lien 1
| Classes | Lien 1 
| Activités | Lien 1 
| Séquence | Lien 2 
| Composants | Lien 2 

Les liens sont aussi cliquables sur la page de garde. Ils ouvrent les cartes Lucidchart ; un compte Lucidchart peut être demandé selon les droits de partage. Utiliser le zoom et le déplacement de Lucidchart pour parcourir un diagramme.

### Étape 3 : vérifier la cohérence

Les cinq diagrammes décrivent le même système. Pour contrôler le travail :

- chaque cas d'utilisation doit se retrouver dans une activité ou une séquence ;
- les objets des séquences doivent exister dans le diagramme de classes ;
- les composants doivent héberger les responsabilités des classes ;
- les règles RG05 (refus par défaut) et RG06 (jamais de coupure du moteur en marche) doivent être respectées partout.


## 4. Principes à retenir

- La décision de démarrage se prend **localement sur la moto**, sans dépendre d'Internet.
- **Refus par défaut** : en cas de doute ou de panne, le démarrage n'est pas autorisé.
- Le dispositif ne doit **jamais couper un moteur en marche**.
- Les données biométriques sont stockées sous forme de **gabarits chiffrés**, jamais en images brutes.
- Toute procédure de secours est limitée, authentifiée et tracée.


## 5. Bonus

Chambre d'hôtel et petit-déjeuner : 160 euros au total, le petit-déjeuner coûtant 120 euros de moins que la chambre. Résultat : **chambre = 140 euros**, petit-déjeuner = 20 euros (détail à la section 16 du document).
