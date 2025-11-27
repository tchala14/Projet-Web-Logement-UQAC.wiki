# Welcome to the Projet-Web-Logement-UQAC wiki!

La plateforme UQAC Logement est une application Web frontale statique permettant aux étudiants de trouver facilement un logement à proximité du campus. Elle est organisée en plusieurs sections accessibles depuis une barre de navigation et fonctionne entièrement dans le navigateur, sans backend ni framework externe.​

## Structure et navigation
Le site est construit autour d’une page principale (index.html) qui regroupe quatre sections majeures : Accueil, Logements, Favoris et Contact. La navigation adopte un fonctionnement de type Single Page Application (SPA) : un script JavaScript affiche ou masque les sections en fonction du lien cliqué, tout en mettant à jour l’état actif de la barre de navigation.​

## Accueil et présentation
La section d’accueil propose une bannière héro avec un titre, un sous‑titre et une barre de recherche stylisée permettant de saisir une localisation, un budget maximal et un type de logement. Des cartes de statistiques (nombre de logements, nombre d’étudiants satisfaits, distance moyenne) ainsi qu’un bloc “Pourquoi choisir notre plateforme ?” détaillent les principaux avantages du service.​

## Gestion des logements
Les logements sont décrits dans un fichier data.json qui joue le rôle de source de données simulée, avec pour chaque élément des informations comme le prix, la distance, la surface, les services et les coordonnées du propriétaire. Le fichier script.js charge ces données avec fetch, génère dynamiquement les cartes de logements et applique des filtres sur le prix, la distance, le type, le caractère meublé, la disponibilité et les services inclus.​

## Détails, favoris et contact propriétaire
Chaque carte de logement ouvre une fenêtre modale qui affiche des images supplémentaires, les caractéristiques complètes du logement, la liste des services et les informations de disponibilité. Depuis cette modale, un bouton “Contacter le propriétaire” construit un lien mailto: prérempli en utilisant les champs ownerName et ownerEmail, permettant à l’utilisateur d’envoyer facilement une demande d’information.​

Le site intègre un système de favoris basé sur localStorage : un clic sur l’icône cœur ajoute ou retire un logement d’un ensemble de favoris persistant. L’onglet Favoris affiche uniquement ces logements sauvegardés et présente un message spécifique lorsqu’aucun favori n’est enregistré.​

Page de contact et design
La section Contact combine un bloc d’informations institutionnelles (adresse, téléphone, courriel) et un formulaire de contact avec champs nom, courriel et message. Le script gère l’envoi simulé en réinitialisant le formulaire et en affichant un message de confirmation, sans traitement côté serveur.​

Le design général repose sur style.css, qui utilise variables CSS, flexbox et CSS Grid pour assurer une mise en page moderne et responsive adaptée aux écrans de bureau et mobiles. Les composants principaux (cartes, boutons, modale, grilles de logements et de contact) sont stylisés de manière cohérente pour offrir une expérience utilisateur fluide.

# À faire

##Supabase
Mettre en place un projet Supabase (PostgreSQL managé) et y créer les tables pour les utilisateurs, les propriétaires, les logements et les favoris.​

Configurer l’authentification (email/mot de passe, éventuellement OAuth étudiant) et sécuriser les accès avec des règles RLS (Row Level Security).​

Remplacer le data.json et le localStorage par des appels API Supabase (CRUD des logements, lecture/écriture des favoris, informations propriétaire).​

##Page propriétaires
Créer une interface dédiée aux propriétaires connectés pour publier, modifier et supprimer leurs logements (formulaires, upload de photos, gestion de l’état “en attente / approuvé / refusé”).​

Lier chaque annonce au compte propriétaire correspondant, avec validation de base côté front (champs obligatoires, formats).​

##Page administrateur
Développer une page Admin accessible uniquement aux comptes ayant un rôle spécifique (par exemple role = 'admin' dans Supabase).​

Y ajouter les fonctionnalités de validation des propriétaires (approbation/refus), de modération des annonces et de gestion des utilisateurs (blocage/déblocage, éventuellement suppression).