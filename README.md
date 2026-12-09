# Mini-CMS

Projet fil rouge de l'Atelier Framework Côté Serveur (Laravel 13, PHP 8.3+), 3e année MDW, ISET Sidi Bouzid.

Auteur : Aziza maghraoui, groupe MDW33.

## Description

Mini-CMS est une petite plateforme de publication : un site public pour lire les articles, un back-office authentifié pour les écrire, et une API JSON en lecture et en écriture protégée par des jetons Sanctum. Le projet est construit pas à pas pendant le semestre ; chaque session se termine par un tag Git (`lab-01`, `lab-01b`, puis un tag par session).

## Fonctionnalités

- Pages publiques : accueil, à propos, heure du serveur, liste paginée des articles, détail d'un article.
- Articles classés par catégorie et par tags, avec une page par catégorie et par tag.
- Back-office des articles : création, modification, suppression, publication ou dépublication.
- Back-office des catégories et des tags, réservé aux administrateurs (Gate `manage-categories` / `manage-tags`).
- Inscription, connexion et déconnexion écrites à la main (`Auth\RegisterController`, `Auth\LoginController`).
- Rôles `admin` et `author` : un auteur ne modifie que ses propres articles (`PostPolicy`), les catégories et les tags sont réservés aux administrateurs.
- Messages de validation et pages 404 / 403 / 503 en français, dans le layout du site.
- API JSON : lecture publique, écriture protégée par un jeton Sanctum (`POST /api/login`).
- Tests Pest : site, authentification, autorisations et API.

## Installation

Prérequis :

- PHP et Composer (PHP 8.3 ou plus depuis https://www.php.net/downloads, avec les extensions curl, fileinfo, mbstring, openssl, pdo_sqlite, sqlite3 et zip activées dans php.ini, et Composer depuis https://getcomposer.org).
- Node.js LTS et npm.
- Git.

### Bash (Git Bash, macOS, Linux)

```bash
git clone https://github.com/azizamaghraoui02-eng/mini-cms.git
cd mini-cms
composer install
npm install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
composer run dev
```

### PowerShell (Windows)

```powershell
git clone https://github.com/azizamaghraoui02-eng/mini-cms.git
cd mini-cms
composer install
npm install
copy .env.example .env
php artisan key:generate
New-Item database\database.sqlite -ItemType File
php artisan migrate --seed
composer run dev
```

`php artisan migrate --seed` crée les tables et le jeu de données de démonstration (comptes, catégories, tags et articles).

Ouvrir ensuite http://localhost:8000 (adresse de l'application, différente de l'adresse de Vite sur le port 5173).

## Comptes de test

Le seeder crée un compte administrateur :

| Rôle | E-mail | Mot de passe |
|---|---|---|
| admin | `test@example.com` | `password` |

Il crée aussi deux comptes auteurs avec la fabrique : leur mot de passe est `password` et leurs adresses e-mail sont aléatoires. Pour les retrouver :

```bash
php artisan tinker
App\Models\User::pluck('email', 'role');
```

L'inscription est également ouverte sur `/inscription` ; les nouveaux comptes ont le rôle `author`.

## API

Toutes les réponses sont en JSON. En cas d'erreur, le corps contient un champ `message` (et `errors` pour une validation).

### Endpoints

| Méthode | URI | Accès | Description |
|---|---|---|---|
| GET | `/api/posts` | public | Articles publiés, paginés (`?per_page=` de 1 à 50). Filtres `?category=<slug>` et `?tag=<slug>`. |
| GET | `/api/posts/{post}` | public | Un article publié (un brouillon renvoie 403). |
| POST | `/api/posts` | jeton | Crée un article pour le propriétaire du jeton. |
| PUT/PATCH | `/api/posts/{post}` | jeton | Modifie son propre article. |
| DELETE | `/api/posts/{post}` | jeton | Supprime son propre article. |
| GET | `/api/categories` | public | Catégories avec le nombre d'articles publiés. |
| GET | `/api/categories/{category}` | public | Une catégorie avec ce même compteur. |
| GET | `/api/tags` | public | Tags avec le nombre d'articles publiés. |
| GET | `/api/tags/{tag}` | public | Un tag avec ce même compteur. |
| POST | `/api/login` | public | Renvoie un jeton Sanctum (`token`). |
| POST | `/api/logout` | jeton | Révoque le jeton courant (204). |
| GET | `/api/user` | jeton | Le compte associé au jeton. |

### Authentification par jeton

`POST /api/login` avec `email` et `password` renvoie un jeton :

```json
{ "token": "1|un-jeton-secret", "token_type": "Bearer" }
```

Envoyer ensuite ce jeton dans l'en-tête `Authorization: Bearer <jeton>` sur les routes protégées. `POST /api/logout` révoque le jeton courant. Sans jeton valide, une route protégée répond 401 ; un jeton valide mais qui n'a pas le droit d'agir répond 403 ; une entrée invalide répond 422.

### Exemple d'appel

```bash
curl.exe -X POST http://localhost:8000/api/posts \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer VOTRE_JETON" \
  -d '{"title":"Article via curl","slug":"article-via-curl","body":"Un article cree en ligne de commande depuis le README."}'
```

Remplacer `VOTRE_JETON` par le jeton renvoyé par la requête de connexion dans Postman (session 13, Étape 4). Sous PowerShell, remplacer les apostrophes du corps par des guillemets échappés. Sans l'en-tête `Authorization`, la même commande renvoie 401.

Une collection Postman prête à importer se trouve dans `docs/postman/mini-cms.postman_collection.json` : variables de collection `base_url` et `token`, jeton enregistré automatiquement après la connexion, aucune valeur secrète écrite en dur.

## Captures d'écran

### Session 01

![Page de bienvenue renvoyée par une route closure](screenshots/s01-bienvenue.png)

### Page d'accueil

![Page d'accueil de Mini-CMS](screenshots/s01-accueil.png)

### Liste des routes

![Sortie de php artisan route:list](screenshots/s01-route-list.png)

### Page À propos

![Page A propos](screenshots/s02-a-propos.png)

### Accueil avec le layout

![Page d'accueil avec le layout](screenshots/s03-accueil.png)

### Liste des articles

![Liste des articles](screenshots/s03-articles.png)

### Détail d'un article

![Détail d'un article](screenshots/s03-article.png)

### Session 04

![Liste des articles](screenshots/s04-articles.png)

### Session 05

![Liste paginée des articles](screenshots/s05-articles.png)

![Formulaire avec erreurs de validation](screenshots/s05-formulaire.png)

### Session 06

![Formulaire de modification prérempli](screenshots/s06-modification.png)

![Confirmation de suppression](screenshots/s06-suppression.png)

### Session 07

![Liste des articles avec leur catégorie, leur auteur et leurs tags](screenshots/s07-liste-relations.png)

![Page d'un article avec ses tags et les articles de la même catégorie](screenshots/s07-detail-tags.png)

### Session 08

![Formulaire de modification avec la catégorie et les tags](screenshots/s08-formulaire-relations.png)

![Page des articles d'une catégorie](screenshots/s08-page-categorie.png)

### Session 09

![Page d'un article avec le message flash « Article créé. »](screenshots/s09-message-flash.png)

![Page Article introuvable pour un identifiant inexistant](screenshots/s09-article-introuvable.png)

### Session 10

Back-office des catégories et des tags, messages de validation en français, pages 404 et 503 dans le layout du site.

![Formulaire de catégorie envoyé vide, avec les messages de validation en français](screenshots/s10-validation.png)

![Page 404 du site pour une adresse inconnue](screenshots/s10-404.png)

### Session 11

![Barre de navigation d'un utilisateur connecté, avec le message « Vous êtes connecté. »](screenshots/s11-connexion.png)

![Page 403 quand un auteur ouvre la modification de l'article d'un autre auteur](screenshots/s11-interdit.png)

### Session 12

![Page 403 « Réservé aux administrateurs. » pour un compte auteur sur /admin/tags](screenshots/s12-admin-interdit.png)

![Barre de navigation d'un compte auteur, sans les liens Catégories et Tags](screenshots/s12-menu-auteur.png)

### Session 13

![Postman : réponse JSON de GET /api/posts?per_page=2, avec data, links et meta](screenshots/s13-postman-liste.png)

![Postman : réponse 422 de GET /api/posts?per_page=500, avec le message en français](screenshots/s13-postman-422.png)

### Session 14

![Postman : POST /api/posts avec un jeton Bearer, onglet Body, réponse 201 Created](screenshots/s14-postman-201.png)

![Postman : PUT sur l'article d'un autre auteur, réponse 403](screenshots/s14-postman-403.png)

## Défi

**Le dépôt est public. Que risquez-vous si le fichier exporté contient un jeton, et comment l'annuler ?**

N'importe qui peut lire le jeton dans le dépôt et l'utiliser pour se faire passer pour son propriétaire : lire ses brouillons, créer, modifier ou supprimer ses articles, jusqu'à expiration ou révocation. On l'annule en supprimant la ligne correspondante dans `personal_access_tokens`, par exemple avec `App\Models\User::where('email', '...')->first()->tokens()->delete()` dans `php artisan tinker`. La bonne pratique est de ne jamais exporter un jeton : la collection Postman utilise une variable `token` remplie par un script après la connexion, donc le fichier exporté ne contient aucune valeur secrète.

**Pourquoi les écritures de l'API passent-elles par les Form Requests et la PostPolicy plutôt que par des règles écrites dans `Api\PostController` ?**

Parce que les règles sont ainsi partagées entre le site et l'API au lieu d'être dupliquées : `StorePostRequest` et `UpdatePostRequest` valident les mêmes champs dans les deux cas, et `PostPolicy` centralise la propriété de l'article (un auteur ne touche que ses articles). Cela donne aussi un ordre prévisible : le middleware `auth:sanctum` répond 401 avant toute validation, `authorize()` répond 403 avant `rules()`, puis une entrée invalide répond 422. Enfin le contrôleur reste court et ne travaille que sur `$request->validated()`.

## Comparaison avec le starter kit Livewire

| Critère | Mini-CMS (authentification manuelle) | Starter kit Livewire |
|---|---|---|
| Routes d'authentification | `routes/web.php` (routes écrites à la main) | `routes/auth.php` |
| Inscription | `app/Http/Controllers/Auth/RegisterController.php` + `app/Http/Requests/RegisterRequest.php` | `app/Livewire/Auth/Register.php` + `resources/views/livewire/auth/register.blade.php` |
| Connexion | `app/Http/Controllers/Auth/LoginController.php` + `app/Http/Requests/LoginRequest.php` | `app/Livewire/Auth/Login.php` + `app/Livewire/Forms/LoginForm.php` |
| Déconnexion | `LoginController::destroy()` (route POST `/deconnexion`) | `app/Livewire/Actions/Logout.php` |
| Limitation des tentatives | absente (aucun `RateLimiter`) | `app/Livewire/Forms/LoginForm.php` |
| Mot de passe oublié | absent | `app/Livewire/Auth/ForgotPassword.php` + `ResetPassword.php` |
| Vérification de l'e-mail | absente (`MustVerifyEmail` non implémenté) | `app/Livewire/Auth/VerifyEmail.php` + `User implements MustVerifyEmail` |
| Double authentification | absente | `app/Livewire/Settings/TwoFactor.php` + `config/fortify.php` |
| Rôles et autorisations | `app/Policies/PostPolicy.php`, Gates `manage-categories`/`manage-tags` (`app/Providers/AppServiceProvider.php`), `app/Http/Middleware/EnsureUserIsAdmin.php`, colonne `role` | aucun rôle prédéfini dans le kit (les policies sont à ajouter soi-même) |
| Tests | `tests/Feature/` (Pest, 94 tests, dont `ApiReadTest`, `ApiWriteTest` et `TagApiTest`) | `tests/Feature/Auth/*Test.php` (Pest) |
| Framework de test | Pest | Pest |

Ce que je garderais du kit dans un vrai projet : la vérification d'e-mail et la limitation des tentatives de connexion, déjà branchées et testées alors qu'elles seraient à écrire entièrement à la main. Je garderais aussi le découpage en composants Livewire, qui évite de dupliquer les règles de validation entre le formulaire et le contrôleur.
