/*SECTION DDL – (Data Definition Language)*/

/*CREER LA BASE de donnée nommée banque*/
CREATE DATABASE banque;
USE banque;

/*1- Crée la table clients avec toutes les colonnes ci-dessus.*/
CREATE TABLE clients
(
	Id_client INT PRIMARY KEY,
    Prenom VARCHAR(30),
    Nom VARCHAR(30),
    DateNaissance DATE,
    Adresse VARCHAR(30),
    Email VARCHAR(30)
);
ALTER TABLE clients MODIFY Id_client INT AUTO_INCREMENT PRIMARY KEY;
SELECT* FROM comptes_bancaires ;

/*2- Crée la table comptes avec toutes les colonnes et la clé étrangère vers clients.*/
CREATE TABLE comptes
(
	Id_compte INT AUTO_INCREMENT PRIMARY KEY,
    NumCompte VARCHAR(30) UNIQUE,
    TypeCompte VARCHAR(30),
    Solde DECIMAL(12, 2),
	Id_client INT,
    FOREIGN KEY (Id_client) REFERENCES clients(Id_client)
);

/*3- Crée la table transactions avec toutes les colonnes et la clé étrangère vers comptes.*/
CREATE TABLE transactions
(
	Id_transaction INT AUTO_INCREMENT PRIMARY KEY,
    DateTransaction DATE,
    Montant DECIMAL(12, 0),
	TypeTransaction DECIMAL(12, 0),
    Id_compte INT,
    FOREIGN KEY (Id_compte) REFERENCES comptes(Id_compte) 
);

/*4- Ajoute une colonne Sex dans la table clients.*/
ALTER TABLE clients ADD Sex VARCHAR(10);

/*5- Modifie la colonne Email pour qu’elle soit UNIQUE.*/
ALTER TABLE clients MODIFY COLUMN Email VARCHAR(30) UNIQUE;

/*6- Supprime la colonne Adresse dans la table clients.*/
ALTER TABLE clients DROP COLUMN Adresse;

/*7- Renomme la colonne TypeCompte en CategorieCompte dans la table comptes.*/
ALTER TABLE comptes 
RENAME COLUMN TypeCompte TO CategorieCompte;

/*8- Ajoute une colonne DateOuverture de type DATE dans la table comptes.---appris*/
ALTER TABLE comptes ADD COLUMN DateOuverture DATE;

/*9- Supprime la table transactions*/
DROP TABLE transactions;

/*10- Renomme la table comptes en comptes_bancaires.*/
RENAME TABLE comptes TO comptes_bancaires;


/*SECTION DML – (Data Manipulation Language)*/

/*Insère 5 clients différents dans la table clients.*/
INSERT INTO clients 
	(Id_client, Prenom, Nom, DateNaissance, Email, Sex)
VALUES
	(1, 'Christ', 'LIKIBI', '2001-08-03', 'christlohiclikibimbou@gmail.com','M'),
    (2, 'Laurene', 'MANANGA', '2001-08-11', 'laurenemananga08@gmail.com','F'),
	(3, 'Ketia', 'LIKIBI', '2005-06-16', 'ketialikibi@gmail.com','F'),
	(4, 'Benicia', 'LIKIBI', '2005-06-16', 'benicialikibi@gmail.com','F');
    
INSERT INTO clients 
	(Id_client, Prenom, Nom, DateNaissance, Email, Sex)
VALUES
    (5, 'Darline', 'LIKIBI', '1995-02-12', 'darlinelikibi@gmail.com','F');
    
/* 2- Insérer 7 comptes*/
INSERT INTO comptes_bancaires (NumCompte, CategorieCompte, Solde, Id_client, DateOuverture)
VALUES
('CPT001','Courant',1500000,1,'2023-01-01'),
('CPT002','Epargne',2500000,2,'2023-02-01'),
('CPT003','Courant',2000000,3,'2024-03-15'),
('CPT004','Epargne',300000,'4','2024-04-10'),
('CPT005','Courant',1200000,5,'2024-05-20'),
('CPT006','Epargne',1800000,1,'2025-01-12'),
('CPT007','Courant',2200000,3,'2025-03-05');

/*3- Mets à jour le solde du compte ayant Id_compte = 3 en le portant à 2 500 000.*/
UPDATE
	comptes_bancaires
SET 
	Solde=2500000 
WHERE
	Id_compte = 3;

/*5- Supprime le client ayant Id_client = 6*/
-- D'abord j'ajoute la ligne 6 
		INSERT INTO clients 
	(Id_client, Prenom, Nom, DateNaissance, Email, Sex)
VALUES
    (6, 'SILIMALATOU', 'MBEMBA', '1990-01-09', 'salimatoumbemba@gmail.com','F');
-- Pour voir la table 
	SELECT * FROM clients;

-- Ensuite je supprime
DELETE 
FROM 
	clients 
WHERE 
	Id_client = 6;

/*6- Supprime toutes les transactions dont le montant est inférieur à 500.*/
DELETE 
FROM 
	transactions
WHERE 
	Montant < 500;

/*Mets à jour l’email d’un client spécifique.*/
UPDATE 
	clients
SET 
	Email = 'christlohicliki@gmail.com'
WHERE
	Id_client=1;
	

