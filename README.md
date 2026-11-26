# Projet de sécurisation des motocyclettes à l'UNSTIM

**Démarrage biométrique par empreinte digitale : analyse et modélisation UML**

| | |
|---|---|
| Auteur | GANGNEHESSOU Christanel |
| Classe | GMM2 |
| Cours | Génie logiciel |
| Établissement | UNSTIM, site d'Abomey |
| Année académique | 2026-2027 |

## 1. Contexte

En janvier 2025, l'UNSTIM a enregistré quatre cas de vols de motos. La présidente des étudiants a lancé un hackathon pour sécuriser les motos grâce à un démarrage biométrique. Ce travail présente l'analyse complète du dispositif et sa modélisation en cinq diagrammes UML.

## 2. Contenu du livrable

| Élément | Description |
|---|---|
| `Projet_securisation_motos_UNSTIM_GANGNEHESSOU.docx` | Document d'analyse (14 pages) : problème, acteurs, besoins, règles de gestion, scénarios, classes candidates, architecture, risques, tests, bonus. |
| Lien 1 (Lucidchart) | Diagrammes de **cas d'utilisation**, de **classes** et d'**activités**. |
| Lien 2 (Lucidchart) | Diagrammes de **séquence** et de **composants**. |
| `README.md` | Ce guide d'utilisation. |

## 3. Comment utiliser ce travail

### Étape 1 : lire le document

1. Ouvrir le fichier `.docx` avec Word ou LibreOffice.
2. Lire dans l'ordre. Les sections 1 à 8 posent le problème, les besoins et les règles. Elles servent de base commune aux diagrammes.
3. La section 9 explique ce que chaque diagramme doit montrer. Un lien vers le diagramme correspondant figure à côté de chaque sous-section.
4. La section 15 regroupe les deux liens Lucidchart.

### Étape 2 : consulter les diagrammes

| Diagramme | Où le trouver | Section du document |
|---|---|---|
| Cas d'utilisation | Lien 1 | 9.1 |
| Classes | Lien 1 | 9.2 |
| Activités | Lien 1 | 9.3 |
| Séquence | Lien 2 | 9.4 |
| Composants | Lien 2 | 9.5 |

Les liens sont aussi cliquables sur la page de garde. Ils ouvrent les cartes Lucidchart ; un compte Lucidchart peut être demandé selon les droits de partage. Utiliser le zoom et le déplacement de Lucidchart pour parcourir un diagramme.

### Étape 3 : vérifier la cohérence

Les cinq diagrammes décrivent le même système. Pour contrôler le travail :

- chaque cas d'utilisation doit se retrouver dans une activité ou une séquence ;
- les objets des séquences doivent exister dans le diagramme de classes ;
- les composants doivent héberger les responsabilités des classes ;
- les règles RG05 (refus par défaut) et RG06 (jamais de coupure du moteur en marche) doivent être respectées partout.

### Étape 4 : réutiliser ou prolonger le projet

- **Pour un rapport ou une soutenance** : suivre l'ordre du document et montrer les diagrammes dans l'ordre de la section 9.
- **Pour développer un prototype** : suivre les étapes de la section 12.1 (capteur d'empreintes, microcontrôleur, relais de test sécurisé), puis dérouler les cas de test de la section 12.2.
- **Pour modifier un diagramme** : demander les droits d'édition sur la carte Lucidchart, puis mettre à jour le document si une règle ou un nom change.

## 4. Principes à retenir

- La décision de démarrage se prend **localement sur la moto**, sans dépendre d'Internet.
- **Refus par défaut** : en cas de doute ou de panne, le démarrage n'est pas autorisé.
- Le dispositif ne doit **jamais couper un moteur en marche**.
- Les données biométriques sont stockées sous forme de **gabarits chiffrés**, jamais en images brutes.
- Toute procédure de secours est limitée, authentifiée et tracée.

## 5. Avertissements

- Ce travail est une **conception** : aucune valeur de performance n'est annoncée sans essais.
- Le prototype ne doit pas être installé sur un véhicule réel sans validation électrique et mécanique.
- Les obligations légales sur les données biométriques au Bénin doivent être vérifiées avant tout déploiement.
- Les éléments non précisés dans l'énoncé sont des hypothèses de conception à valider.

## 6. Bonus

Chambre d'hôtel et petit-déjeuner : 160 euros au total, le petit-déjeuner coûtant 120 euros de moins que la chambre. Résultat : **chambre = 140 euros**, petit-déjeuner = 20 euros (détail à la section 16 du document).
