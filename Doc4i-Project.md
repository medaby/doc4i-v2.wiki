# Projet doc4i

le projet doc4i est une application innovante de gestion commerciale. Cette solution vise à simplifier et automatiser l’ensemble des processus commerciaux, allant de la création de devis jusqu’à la facturation et au transfert comptable.
L'application s'adresse au grand public, professionnel commercial que ça soit TPE, PME qui souhaite Facilité leur processus métier.
Cependant l'application sera utilisable avec un ordinateur de bureau, un navigateur ou un mobile (à l'avenir) avec un connexion internet peut être aussi en mode déconnecté.

Cette Solution intègre plusieurs fonctionnalités:

## Principales fonctionnalités : 
**Gestion des Devis et des Commandes** : Saisir, établir , modifier, et supprimer des devis et des commandes en quelques clics. 
Une fois qu’un devis est accepté, il peut être facilement transformé en commande.

**Facturation** : Vous pouvez convertir les commandes en factures et les envoyer directement aux clients par email, rendant le processus de facturation rapide et sans tracas.

**Impression des Documents** : Besoin d’un format papier ? Doc4i permet d’imprimer des devis, des commandes et des factures avec des formats personnalisables.

**Transfert Comptable** : Simplifiez la clôture des comptes en transférant les écritures comptables directement à votre logiciel de comptabilité.

**Importation/Exportation de Données** : Gérez facilement votre base de données clients avec des fichiers Excel. Vous pouvez importer et exporter des données clients et des documents contractuels. 


- Créer un compte (utilisateur non enregistrer: pour créer un compte il faut être visiteur)
- S'authentifier (utilisateur enregistré)
- Créer une Organisation 
- Modifier son mot de passe (agent)
- Ajouter des documents de ventes (agent)
- Modifier des documents de ventes(agent)
- Supprimer des documents de ventes (agent)
- Accéder aux documents de ventes des autres collaborateur (Manager)
- Ajouter des documents de ventes en favoris (agent)
- Retrouver ses des documents de ventes (agent)
- Consulter ces propres des documents ventes

## Acteur du projet (rôles)
- visiteur (utilisateur non enregistré): un futur utilisateur qui n'a pas encore créé de compte
- Anonyme (utilisateur enregistrer): un utilisateur enregistrer qui n'est pas authentifier
- agent (enregistré): utilisateur qui est authentifié et qui établie ses documents de vente (membre actif de l'application)
- Manager (enregistré): visualiser tous les documents de ventes, visualise la productivité de chaque collaborateurs (agent)
- Stackholder (enregistré): visualiser tous les documents de ventes, visualise la productivité de chaque collaborateurs (agent)
- Administrer (enregistré): supervise l'application dans sa globalité 


## Divers
- Persona: utilisateur idéal avec son identité, culture, objectifs et frustrations
- Benchmark, SWOT, MOSCOW
- Gestion de projet
- A partir du moment où des fonctionnalités sont spécifiés (détaillées): maquettage, charte graphic (couleur, iconographie, polices)


## Conception et modélisation de la base de données

### Dictionnaire de données

#### Entité: Contacts
Attribut          | Type            | Longueur/Précision | Obligatoire | Exemple
----------------- | --------------- | ------------------ | ----------- | -------
id                | uuid            |                    | Oui         | qsdqsdqs-qsdqsdqs-qsdqsdqs-qsdqsd
Nom               | Text            | 250                | Non         | DUBOIS
Prénom            | Text            | 250                | Non         | jean-lui
Fonction          | Text            | 250                | Non         | support IT
Service           | Text            | 250                | Nom         | Service, Bureau
Telephone         | Text            | 20                 | Non         |  
Cellulaire        | Text            | 20                 | Non         |  
Fax               | Text            | 20                 | Non         |

#### Entité: Customers
Attribut          | Type            | Longueur/Précision | Obligatoire | Exemple
----------------- | --------------- | ------------------ | ----------- | -------
id                | Nombre          |                    | Oui         | qsdqsdqs-qsdqsdqs-qsdqsdqs-qsdqsd
Civilité          | Text            | 50                 | Oui         | Monsieur, Madame, Docteur, Maître, SASU, SARL, SAS, EURL
Nature client     | Text            | 20                 | Non         | Personne Physique, Moral
type client       | Text            | 20                 | Non         | Pro, Comités d'entreprise, Particulier, Gouvernement Etat,
Denomination      | Text            | 100                | Non         |  
Forme Juridique   | Text            | 5                  | Non         | Societe a responsabilite limitee, Societe a responsabilite limitee a associe unique
siret             | Text            | 14                 | Non         |  
siren             | Text            | 9                  | Non         |  
code APE NAF      | Text            | 5                  | Non         |  
Territorialité    | Text            | 100                | Non         |  
N° IntraCommunautaire | Text        | 100                | Non         |  
Latitude          | Décimal         | 9,6                | Oui         | 48.862725
Longitude         | Décimal         | 9,6                | Oui         | 2.287592

### Entité: Mode de règlement
Attribut          | Type            | Longueur/Précision | Obligatoire | Exemple
----------------- | --------------- | ------------------ | ----------- | -------
id                | Text            | 100                | Oui         | CB30 , CBC, CH, CH2 
libelle           | Text            | 100                | Oui         | CB à 30 jours,  CB au comptant, Chèque au Comptant, Chèque en 2 fois  

### Entité: Moyen de paiement
Attribut          | Type            | Longueur/Précision | Obligatoire | Exemple
----------------- | --------------- | ------------------ | ----------- | -------
id                | Text            | 100                | Oui         |  
libelle           | Text            | 100                | Oui         | Chèque, Espèce, Prélèvement, Virement, Carte Bancaire

### Entité: Type de paiement
Attribut          | Type            | Longueur/Précision | Obligatoire | Exemple
----------------- | --------------- | ------------------ | ----------- | -------
id                | Text            | 100                | Oui         |  
libelle           | Text            | 100                | Oui         | Au comptant, Net, Net le, Fin de mois, Fin de mois le,...


