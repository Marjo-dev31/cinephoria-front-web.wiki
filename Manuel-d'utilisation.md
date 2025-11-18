Cinephoria est une application web pour un réseau de cinéma présent en France et en Belgique. Elle permet de faire une réservation pour une séance pour les utilisateurs mais également de faire la gestion de ces cinémas par les employés et administrateurs.

## Parties

Il y a 3 parties:
* le front-office (pour tous les visiteurs)
* le back-office pour la gestion (pour les administrateurs et employés)
* l'espace personnel user (pour les visiteurs devenus utilisateurs)

### Front-office
Cette partie permet de voir toutes les informations disponibles sur les cinémas.

Il y a un menu (navbar) qui permet de naviguer à travers le site.
Les différentes pages sont:

* Accueil : accessible via le click sur le logo. Cette page nous permet de voir un descriptif de Cinéphoria aisni que les derniers sorties de films (carrousel des films sorties depuis le mercredi précédent)

* Films : affiche tous les films ayant ou ayant eu une séance avec leurs détails. La page offre la possibilité de faire un tri par cinéma, par genre ou par date de séance. Au clic sur le bouton séance d'un film, la liste des séances à venir est affichée. Au clic sur une séance, l'utilisateur est redirigé vers la page réservation.

* Réservation: Affiche un formulaire de recherche de séance. Une fois le cinéma, le film et le nombre de places sélectionnées, la page affiche les séances disponibles. Au click sur une séance, il est possible de choisir sa place. Le total est mis a jour en fonction du nombre de place et de la qualité de la séance. Il faut coche les 2 checkboxs pour cliquer sur valider la réservation qui va afficher une modal de paiement (mock).

* Se connecter: Affiche un formulaire de connexion où il. faut renseigner son email et son mot de passe. Au click sur le lien _"Cliquez--ici"_ redirige vers le formulaire d'inscription.

* Contact: Fonctionnalité en cours de développement -> à termes comprendra un formulaire de contact afin de contact les administrateurs du cinéma

### Back-office

Cette partie est accessible uniquement après connexion avec un compte administrateur ou employé. La connexion est valable pour une durée de 3h.
Le lien "connexion" de la navbar laisse place à un bouton déconnexion et un nouveau lien est affiché, "administration" pour les utilisateurs avec le rôle admin et "intranet" pour les utilisateurs avec le rôle employee.
Une sidebar est affichée sur la gauche afin de naviguer dans cette espace. 

* Salle: Affiche un tableau avec toutes les salles de tous les cinémas. Au clic sur l'icône corbeille, la salle correspondante est supprimée. Au clic sur l'icône edit, un formulaire de modification déjà peuplé avec les données est affiché en bas de page. Au clic sur le bouton "+ ajouter une salle", un formulaire d'ajout est affiché en bas de page. Toutes les fonctionnalités sont accessibles au rôle admin et employee.

* Séance: Affiche un tableau avec toutes les séances de tous les cinémas. Au clic sur l'icône corbeille, la séance correspondante est supprimée. Au clic sur l'icône edit, un formulaire de modification déjà peuplé avec les données est affiché en bas de page. Au clic sur le bouton "+ ajouter une séance", un formulaire d'ajout est affiché en bas de page. Toutes les fonctionnalités sont accessibles au rôle admin et employee.

* Film: Affiche un tableau avec toutes les films de tous les cinémas. Au clic sur l'icône corbeille, le film correspondant est supprimé. Au clic sur l'icône edit, un formulaire de modification déjà peuplé avec les données est affiché en bas de page. Au clic sur le bouton "+ ajouter un film", un formulaire d'ajout est affiché en bas de page. Toutes les fonctionnalités sont accessibles au rôle admin et employee.

* Dashboard: Affiche un graphique de suivi des ventes sur les 7 derniers jours trié par film. Accessible uniquement au rôle admin.

* Compte employé: Affiche un formulaire pour créer un compte employé et un formulaire pour changer le mot de passe d'un compte employé djà existant. Accessible uniquement au rôle admin

* Modération des avis: Affiche un tableau avec tous les avis laissés par les utilisateurs ayant vu le film en question. Au clic sur l'icône de la colonne action, change le statut de l'avis. False = Non publié, True = publié. Accessible uniquement au rôle employé.

### Espace personnel user

Cette partie est accessible uniquement après connexion avec un compte ayant le rôle user. La connexion est valable 3h.
Le lien "connexion" de la navbar laisse place à un bouton déconnexion. Un nouveau lien "Mon espace" est affiché.

Cette partie affiche un tableau avec le détails de toutes les séances achetées par l'utilisateur.
Un formulaire permet de laisser un avis sur les films dont la date de la séance est passée. 


## Elements redondants

* Bouton: Tous les boutons sont disabled si le formulaires est invalid. Tous les boutons change au hover de la souris.
* Len: Tous les liens changent au hover de la souris.
* Formulaire: Tous les inputs (ou select) des formulaires possèdent un attribut 'required' et certains possèdent des règles supplémentairesp our être valides (email pattern, password pattern, min, max...). S'il y a une erreur dans un input, un message d'alerte est affiché
* Menu: Sur les écrans <768 pixels, la navbar est remplacée par un burger-menu. Au clic sur le burger-menu, la liste des liens disponibles est affichée.
* Footer: Sur toutes les pages, le footer affiche les coordonnées de la maison mère du réseau de cinéma, les horaires communes à tous les cinémas, un lien vers la page contact, un lien vers la page politique de confidentialité et un lien vers la page des conditions générales de vente.