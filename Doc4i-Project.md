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

### Modèle Conceptuel des Données (MCD)
<img width="1123" alt="Capture d’écran 2024-07-26 à 16 19 39" src="https://github.com/user-attachments/assets/71dc8610-3452-45d4-9078-202c3dc972c3">
### Modèle Logique des Données Relationnel (MLD-R)

### Modèle Physique des Données Relationnel (MPD-R)

## Implémentation de la base de données (Script SQL)

### Script DDL de mise en place de la base de données

```sql
-- Extension pour gen_random_uuid()
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- FK avec option ON DELETE. en fonction du comportement métier :
-- ON DELETE CASCADE : si la suppression d’un parent doit supprimer ses enfants (ex: produit → versions).
-- ON DELETE SET NULL : si on veut garder l’historique mais décorréler l’enfant (ex: customer supprimé → document.customer_id = NULL).
-- NO ACTION / RESTRICT : si suppression doit être interdite s’il y a des enfants. Exemples dans votre script
```

```sql
DROP TABLE IF EXISTS t_civilities;
DROP TABLE IF EXISTS t_contacts;
DROP TABLE IF EXISTS t_customers;
DROP TABLE IF EXISTS t_products;
DROP TABLE IF EXISTS t_product_versions;
DROP TABLE IF EXISTS t_inventories;
DROP TABLE IF EXISTS t_documents;
DROP TABLE IF EXISTS t_document_lines;
DROP TABLE IF EXISTS t_document_histories;
DROP TABLE IF EXISTS t_payment_methods;
DROP TABLE IF EXISTS t_payments;
DROP TABLE IF EXISTS t_credit_notes;
DROP TABLE IF EXISTS t_product_returns;
DROP TABLE IF EXISTS t_loss_records;
DROP TABLE IF EXISTS t_accounting_records;
DROP TABLE IF EXISTS t_journal_entries
DROP TABLE IF EXISTS t_journal_entry_lines;
DROP TABLE IF EXISTS t_geolocalisations;
DROP TABLE IF EXISTS t_categories;
```

```sql
CREATE TABLE t_geolocalisations (
	id UUID DEFAULT gen_random_uuid() NOT NULL,
	name VARCHAR(200) NOT NULL,
	latitude DECIMAL(9,6) NOT NULL,
	longitude DECIMAL(9,6) NOT NULL,
	description VARCHAR(2000),
	category_id UUID,
	CONSTRAINT pk_t_geolocalisations_id PRIMARY KEY (id),
	CONSTRAINT uq_t_geolocalisations_name_latitude_longitude UNIQUE (name, latitude, longitude),
	CONSTRAINT fk_t_geolocalisations_t_categories_id FOREIGN KEY (category_id) REFERENCES t_categories(id_category)  
);

CREATE TABLE t_categories (
   id DEFAULT gen_random_uuid() NOT NULL,
   name VARCHAR(100) NOT NULL,
   CONSTRAINT pk_t_categories_id PRIMARY KEY (id),
   CONSTRAINT uq_t_categories_name UNIQUE (name)
);
```


```sql
-- Extension pour gen_random_uuid()
CREATE EXTENSION IF NOT EXISTS pgcrypto;
-- Table t_civilities (référence pour t_contacts)
CREATE TABLE IF NOT EXISTS t_civilities (
    id UUID DEFAULT gen_random_uuid() NOT NULL,
    code VARCHAR(50),
    is_physical_person BOOLEAN NOT NULL DEFAULT FALSE,
    label VARCHAR(100),
    CONSTRAINT pk_t_civilities_id PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS t_contacts (
  id UUID DEFAULT gen_random_uuid() NOT NULL,
  civility_id UUID,
  givenname VARCHAR(255), -- firstName, forename
  surname VARCHAR(255),  -- lastname,  familyname, 
  phone VARCHAR(20),
  mobile VARCHAR(20),
  email VARCHAR(255),
  street_address TEXT,
  address_npai TEXT,
  department VARCHAR(255),
  city VARCHAR(255),
  state VARCHAR(255),
  zip_code VARCHAR(5),
  country_iso_code VARCHAR(10),
  country VARCHAR(250) NOT NULL,
  website VARCHAR(255),
  function_contact VARCHAR(50) DEFAULT 'ASSISTANT',
  CONSTRAINT pk_t_contacts_id PRIMARY KEY (id),
  CONSTRAINT fk_t_contacts_t_civilities FOREIGN KEY (civility_id) REFERENCES t_civilities(id) ON DELETE SET NULL
);

-- index de la table t_contacts
-- Indexes pour t_contacts
CREATE INDEX IF NOT EXISTS idx_t_contacts_civility_id ON t_contacts (civility_id);
CREATE INDEX IF NOT EXISTS idx_t_contacts_email ON t_contacts (LOWER(email));
CREATE INDEX IF NOT EXISTS idx_t_contacts_phone ON t_contacts (phone);
CREATE INDEX IF NOT EXISTS idx_t_contacts_mobile ON t_contacts (mobile);
CREATE INDEX IF NOT EXISTS idx_t_contacts_surname_givenname ON t_contacts (surname, givenname);
CREATE INDEX IF NOT EXISTS idx_t_contacts_country_iso_code ON t_contacts (country_iso_code);
CREATE INDEX IF NOT EXISTS idx_t_contacts_city ON t_contacts (city);
CREATE INDEX IF NOT EXISTS idx_t_contacts_zip_code ON t_contacts (zip_code);
CREATE INDEX IF NOT EXISTS idx_t_contacts_function_contact ON t_contacts (function_contact);

-- Table t_customers (Client)
CREATE TABLE IF NOT EXISTS t_customers (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    name VARCHAR(100) NOT NULL, 
    customer_type VARCHAR(50), 
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(), 
    status VARCHAR(20) CHECK (status IN ('active', 'inactive')), 
    acquisition_cost DECIMAL(10, 2), 
    lifetime_value DECIMAL(10, 2), 
    retention_rate DECIMAL(5, 2), 
    satisfaction_rating DECIMAL(5, 2), 
    acquisition_channel VARCHAR(50),
    CONSTRAINT pk_t_customers_id PRIMARY KEY (id),
    CONSTRAINT uq_t_customers_name UNIQUE (name)
);

-- Indexes pour t_customers
CREATE INDEX IF NOT EXISTS idx_t_customers_name ON t_customers (LOWER(name));
CREATE INDEX IF NOT EXISTS idx_t_customers_created_at ON t_customers (created_at);
CREATE INDEX IF NOT EXISTS idx_t_customers_status ON t_customers (status);
```


```sql
-- Table t_products (Produit)
CREATE TABLE IF NOT EXISTS t_products (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    name VARCHAR(100) NOT NULL, 
    category VARCHAR(50), 
    status VARCHAR(20) CHECK (status IN ('active', 'out of stock', 'discontinued')),
    CONSTRAINT pk_t_products_id PRIMARY KEY (id)
);

-- Table t_product_versions (Version de Produit)
CREATE TABLE IF NOT EXISTS t_product_versions (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    product_id UUID  NOT NULL, 
    version_number INT NOT NULL, 
    price DECIMAL(10, 2) NOT NULL, 
    cost DECIMAL(10, 2), 
    attributes JSONB, 
    created_at TIMESTAMPTZ DEFAULT now(), -- '2026-03-19 14:30:00+01'.
    CONSTRAINT pk_t_product_versions_id PRIMARY KEY (id),
    CONSTRAINT fk_t_product_versions_t_products_id FOREIGN KEY (product_id) REFERENCES t_products(id) ON DELETE CASCADE,
    CONSTRAINT uq_t_product_versions_version_number_product_id UNIQUE (product_id, version_number)
);



-- Index GIN possible si on filtre fréquemment sur attributes
CREATE INDEX IF NOT EXISTS idx_t_product_versions_product_id ON t_product_versions (product_id);
CREATE INDEX IF NOT EXISTS gin_t_product_versions_attributes ON t_product_versions USING gin (attributes);
CREATE INDEX IF NOT EXISTS idx_t_product_versions_version_number_product_id ON t_product_versions (product_id, version_number);

-- Table t_inventories (Inventaire)
CREATE TABLE IF NOT EXISTS t_inventories (
    product_id UUID NOT NULL,
    quantity INT CHECK (quantity >= 0), 
    restock_date TIMESTAMPTZ, 
    stock_threshold INT CHECK (stock_threshold >= 0), 
    turnover_rate DECIMAL(5, 2), 
    expiration_date DATE, 
    status VARCHAR(20) CHECK (status IN ('in stock', 'out of stock', 'restocking')), 
    CONSTRAINT pk_inventory_id PRIMARY KEY (product_id),
    CONSTRAINT fk_product_id FOREIGN KEY (product_id) REFERENCES t_products(id)
);

```


```sql

-- Table t_documents (Document général)
CREATE TABLE IF NOT EXISTS t_documents (
    id UUID DEFAULT gen_random_uuid() NOT NULL,
    document_type VARCHAR(50) CHECK (document_type IN ('Quotation', 'Order', 'Invoice', 'Delivery_Note', 'Credit_Note')), 
    customer_id UUID, 
    status VARCHAR(20) CHECK (status IN ('draft', 'approved', 'in progress', 'completed', 'cancelled')), 
    reference_id UUID, 
    created_at TIMESTAMPTZ NOT NULL, --  '2026-03-19 14:30:00+01'.
    total_amount DECIMAL(10, 2), 
    amount_due DECIMAL(10, 2), 
    is_accounted BOOLEAN DEFAULT FALSE, 
    CONSTRAINT pk_t_documents_id PRIMARY KEY (id),
    CONSTRAINT fk_t_documents_reference_id FOREIGN KEY (reference_id) REFERENCES t_documents(id), 
    CONSTRAINT fk_t_documents_t_customers_id FOREIGN KEY (customer_id) REFERENCES t_customers(id)
);

-- Indexes pour t_documents
CREATE INDEX IF NOT EXISTS idx_t_documents_customer_id ON t_documents (customer_id);
CREATE INDEX IF NOT EXISTS idx_t_documents_created_at ON t_documents (created_at);
CREATE INDEX IF NOT EXISTS idx_t_documents_status ON t_documents (status);
CREATE INDEX IF NOT EXISTS idx_t_documents_document_type ON t_documents (document_type);

-- Pour très grandes tables temporelles : BRIN
CREATE INDEX IF NOT EXISTS brin_t_documents_created_at ON t_documents USING brin (created_at);


-- Table t_document_lines (Lignes de Document)
CREATE TABLE IF NOT EXISTS t_document_lines (
    id UUID DEFAULT gen_random_uuid() NOT NULL,
    document_id UUID, 
    product_version_id UUID, 
    quantity INT CHECK (quantity > 0), 
    price DECIMAL(10, 2), 
    status VARCHAR(20) CHECK (status IN ('active', 'returned', 'cancelled')), 
    CONSTRAINT pk_t_document_lines_id PRIMARY KEY (id),
    CONSTRAINT fk_t_document_lines_t_documents_id FOREIGN KEY (document_id) REFERENCES t_documents(id), 
    CONSTRAINT fk_t_document_lines_t_product_versions_id FOREIGN KEY (product_version_id) REFERENCES t_product_versions(id)
);

-- Indexes pour t_document_lines
CREATE INDEX IF NOT EXISTS idx_t_document_lines_document_id ON t_document_lines (document_id);
CREATE INDEX IF NOT EXISTS idx_t_document_lines_product_version_id ON t_document_lines (product_version_id);

-- Table t_document_histories (Historique des Documents)
CREATE TABLE IF NOT EXISTS t_document_histories (
    id UUID DEFAULT gen_random_uuid() NOT NULL,
    document_id UUID, 
    action VARCHAR(50), 
    details JSONB, 
    created_at TIMESTAMPTZ DEFAULT now(), -- '2026-03-19 14:30:00+01'
    CONSTRAINT pk_t_document_histories_id PRIMARY KEY (id),
    CONSTRAINT fk_t_document_histories_t_documents_id FOREIGN KEY (document_id) REFERENCES t_documents(id)
);

CREATE INDEX IF NOT EXISTS idx_t_document_histories_document_id ON t_document_histories (document_id);
CREATE INDEX IF NOT EXISTS idx_t_document_histories_created_at ON t_document_histories (created_at);

```


```sql

-- Table t_payment_methods (Mode de Paiement)
CREATE TABLE IF NOT EXISTS t_payment_methods (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    method_name VARCHAR(50) NOT NULL, 
    description TEXT,
    CONSTRAINT pk_t_payment_methods_id PRIMARY KEY (id)
);

-- Index pour t_payment_methods
CREATE INDEX IF NOT EXISTS idx_t_payment_methods_method_name ON t_payment_methods (LOWER(method_name));

-- Table t_payments (Paiement)
CREATE TABLE IF NOT EXISTS t_payments (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    document_id UUID, 
    amount_paid DECIMAL(10, 2) NOT NULL, 
    payment_date DATE, 
    due_date DATE, 
    status VARCHAR(20) CHECK (status IN ('paid', 'unpaid', 'overdue')), 
    payment_method_id UUID, 
    CONSTRAINT pk_t_payments_id PRIMARY KEY (id),
    CONSTRAINT fk_t_payments_t_documents_id FOREIGN KEY (document_id) REFERENCES t_documents(id) ON DELETE SET NULL, 
    CONSTRAINT fk_t_payments_t_payment_methods_id FOREIGN KEY (payment_method_id) REFERENCES t_payment_methods(id) ON DELETE SET NULL
);

-- Indexes pour t_payments
CREATE INDEX IF NOT EXISTS idx_t_payments_document_id ON t_payments (document_id);
CREATE INDEX IF NOT EXISTS idx_t_payments_status ON t_payments (status);
CREATE INDEX IF NOT EXISTS idx_t_payments_payment_date ON t_payments (payment_date);

-- Table Credit_Note (Avoir)
CREATE TABLE IF NOT EXISTS t_credit_notes (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    document_id UUID, 
    issue_date TIMESTAMPTZ NOT NULL, 
    amount DECIMAL(10, 2) NOT NULL, 
    reason VARCHAR(255), 
    status VARCHAR(20) CHECK (status IN ('active', 'used', 'cancelled')),
    CONSTRAINT pk_t_credit_notes_id PRIMARY KEY (id),
    CONSTRAINT fk_t_credit_notes_t_documents_id FOREIGN KEY (document_id) REFERENCES t_documents(id)
);

CREATE INDEX IF NOT EXISTS idx_t_credit_notes_document_id ON t_credit_notes (document_id);
CREATE INDEX IF NOT EXISTS idx_t_credit_notes_issue_date ON t_credit_notes (issue_date);

-- Table t_product_returns (Retour de Produit)
CREATE TABLE IF NOT EXISTS t_product_returns (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    document_id UUID, 
    product_version_id UUID, 
    return_date DATE NOT NULL, 
    reason VARCHAR(255), 
    quantity INT CHECK (quantity > 0), 
    status VARCHAR(20) CHECK (status IN ('processed', 'pending')), 
    CONSTRAINT pk_t_product_returns_id PRIMARY KEY (id),
    CONSTRAINT fk_t_product_returns_t_documents_id FOREIGN KEY (document_id) REFERENCES t_documents(id) ON DELETE SET NULL, 
    CONSTRAINT fk_t_product_returns_t_product_versions_id FOREIGN KEY (product_version_id) REFERENCES t_product_versions(id) ON DELETE SET NULL
);

-- Indexes pour t_product_returns
CREATE INDEX IF NOT EXISTS idx_t_product_returns_document_id ON t_product_returns (document_id);
CREATE INDEX IF NOT EXISTS idx_t_product_returns_product_version_id ON t_product_returns (product_version_id);


-- Table t_loss_records (Pertes)
CREATE TABLE IF NOT EXISTS t_loss_records (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    product_version_id UUID, 
    loss_date DATE NOT NULL, 
    quantity INT CHECK (quantity > 0), 
    reason VARCHAR(255), 
    value_loss DECIMAL(10, 2), 
    CONSTRAINT pk_t_loss_records_id PRIMARY KEY (id),
    CONSTRAINT fk_t_loss_records_t_product_versions_id FOREIGN KEY (product_version_id) REFERENCES t_product_versions(id) ON DELETE SET NULL
);

-- Indexes pour t_loss_records
CREATE INDEX IF NOT EXISTS idx_t_loss_records_product_version_id ON t_loss_records (product_version_id);
CREATE INDEX IF NOT EXISTS idx_t_loss_records_loss_date ON t_loss_records (loss_date);

```


```sql

-- Table t_accounting_records (Compte Comptable)
CREATE TABLE IF NOT EXISTS t_accounting_records (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    code VARCHAR(10) NOT NULL, 
    name VARCHAR(100) NOT NULL, 
    account_type VARCHAR(20) CHECK (account_type IN ('asset', 'liability', 'income', 'expense')), 
    description TEXT,
    CONSTRAINT pk_t_accounting_records_id PRIMARY KEY (id)
);


-- Indexes pour t_accounting_records
CREATE INDEX IF NOT EXISTS idx_t_accounting_records_code ON t_accounting_records (code);
CREATE INDEX IF NOT EXISTS idx_t_accounting_records_account_type ON t_accounting_records (account_type);

-- Table Journal_Entry (Écriture Comptable)
CREATE TABLE IF NOT EXISTS t_journal_entries (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    document_id UUID, 
    entry_date DATE NOT NULL, 
    description TEXT, 
    total_debit DECIMAL(10, 2) NOT NULL, 
    total_credit DECIMAL(10, 2) NOT NULL, 
    CONSTRAINT pk_t_journal_entries_id PRIMARY KEY (id), 
    CONSTRAINT fk_t_journal_entries_t_documents_id FOREIGN KEY (document_id) REFERENCES t_documents(id) ON DELETE SET NULL
);

-- Indexes pour t_journal_entries
CREATE INDEX IF NOT EXISTS idx_t_journal_entries_document_id ON t_journal_entries (document_id);
CREATE INDEX IF NOT EXISTS idx_t_journal_entries_entry_date ON t_journal_entries (entry_date);

-- Table t_journal_entry_lines (Ligne d'Écriture Comptable)
CREATE TABLE IF NOT EXISTS t_journal_entry_lines (
    id UUID DEFAULT gen_random_uuid() NOT NULL, 
    entry_id UUID, 
    accounting_record_id UUID, 
    debit DECIMAL(10, 2), 
    credit DECIMAL(10, 2), 
    description TEXT, 
    CONSTRAINT pk_t_journal_entry_lines_id PRIMARY KEY (id),
    CONSTRAINT fk_t_journal_entry_lines_t_journal_entries_id FOREIGN KEY (entry_id) REFERENCES t_journal_entries(id) ON DELETE CASCADE, 
    CONSTRAINT fk_t_journal_entry_lines_t_accounting_records_id FOREIGN KEY (accounting_record_id) REFERENCES t_accounting_records(id) ON DELETE SET NULL
);

CREATE INDEX IF NOT EXISTS idx_t_journal_entry_lines_entry_id ON t_journal_entry_lines (entry_id);
CREATE INDEX IF NOT EXISTS idx_t_journal_entry_lines_accounting_record_id ON t_journal_entry_lines (accounting_record_id);

```
