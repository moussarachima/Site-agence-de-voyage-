# VISTAGRAM — Plateforme de Voyage et Réservation

**VISTAGRAM** est un site web vitrine et fonctionnel dédié à la planification et à la réservation de voyages (vols, hôtels, activités et packs tout compris). Le site propose une navigation fluide entre la découverte de destinations, les offres promotionnelles, les articles d'inspiration et la gestion complète d'un espace voyageur.

---

## Fonctionnalités et pages du site

### 1. Accueil et recherche rapide (`Accueil.html`)
* **Bannière principale et moteur de recherche :** Recherche rapide d'un séjour par destination, dates et type de prestation (Vol, Hôtel, Activités, Pack).
* **Mise en avant éditoriale :** Présentation des engagements (sélection premium, paiement sécurisé, support, offres claires), destinations phares (Paris, Marrakech, Rome, Barcelone), collections thématiques (*Escapades Luxe & Calme*, *Packs tout compris*) et inscription à la newsletter.

### 2. Exploration des destinations (`destinations.html` & `carte-continents.html`)
* **Catalogue par continent (`destinations.html`) :** Sélection de destinations classées par grandes régions géographiques (Europe, Asie, Amérique du Nord, etc.) avec aperçu visuel des villes incontournables (Paris, Londres, Hong Kong, Tokyo, New York).
* **Exploration interactive (`carte-continents.html`) :** Carte interactive permettant de découvrir une ville à travers des galeries photos et d'accéder directement aux options de vols et d'hôtels associés.

### 3. Réservation et gestion des séjours (`réservations.html` & `gestion_des_réservations.html`)
* **Module de réservation (`réservations.html`) :** Formulaires dédiés selon la formule souhaitée : réservation d'un vol sec, d'un hôtel, d'activités sur place ou d'un pack combiné **Vol + Hôtel**.
* **Suivi et modification (`gestion_des_réservations.html`) :** Consultation de la liste des réservations en cours, affichage des détails de chaque séjour et interface de modification des paramètres de réservation.

### 4. Espace personnel (`espace_utilisateur.html` & `favoris.html`)
* **Profil voyageur (`espace_utilisateur.html`) :** Tableau de bord regroupant les informations personnelles de l'utilisateur, le récapitulatif et l'historique complet de ses voyages passés ou à venir.
* **Liste d'envies (`favoris.html`) :** Sauvegarde et consultation rapide des destinations favorites (Paris, New York, Rome, etc.) pour préparer de futurs séjours.

### 5. Offres, inspirations et contenus éditoriaux (`offre.html`, `inspiration.html`, `blog.html`)
* **Bons plans et promotions (`offre.html`, `offre1.html`, `offre2.html`, `offre3.html`) :** Sélection d'offres du moment (hôtels, séjours en Grèce, circuits en Italie, croisières aux Caraïbes) complétée par trois pages dédiées aux **Vols Flash – Dernière Minute**, aux **Resorts Tout Inclus** et aux **Séjours Nature**.
* **Idées de voyages (`inspiration.html`) :** Suggestions d'escapades le temps d'un week-end et classement des destinations phares (*Top 10 Voyages*).
* **Magazine de voyage (`blog.html`) :** Guides pratiques, conseils et récits de voyage autour de grandes villes (Paris, Marrakech, Rome, Barcelone, Lisbonne, Istanbul).

### 6. Assistance et informations légales (`contacts.html` & `politiques.html`)
* **Contact (`contacts.html`) :** Formulaire permettant aux utilisateurs de joindre le service client pour toute demande d'information ou d'assistance.
* **Confidentialité (`politiques.html`) :** Présentation détaillée de la politique de protection des données personnelles (données collectées, utilisation, sécurité, droits des utilisateurs et contact).

---

## Arborescence du projet

```text
VISTAGRAM/
├── Accueil.html                    # Page d'accueil principale
├── destinations.html               # Catalogue des destinations par continent
├── carte-continents.html           # Carte interactive (photos, vols, hôtels)
├── réservations.html               # Formulaires de réservation (vol, hôtel, activité, pack)
├── gestion_des_réservations.html   # Consultation et modification des réservations
├── espace_utilisateur.html         # Profil, récapitulatif et historique des voyages
├── favoris.html                    # Destinations enregistrées en favoris
├── offre.html                      # Vue d'ensemble des offres et bons plans
├── offre1.html                     # Offre détaillée : Vols Flash – Dernière Minute
├── offre2.html                     # Offre détaillée : Resorts Tout Inclus
├── offre3.html                     # Offre détaillée : Séjours Nature
├── inspiration.html                # Idées de week-ends et Top 10 des voyages
├── blog.html                       # Articles et guides de voyage
├── contacts.html                   # Formulaire de contact
├── politiques.html                 # Politique de confidentialité
├── styles.css                      # Feuille de style globale du site
└── img/                            # Ressources graphiques (logos, icônes, photos des destinations)
