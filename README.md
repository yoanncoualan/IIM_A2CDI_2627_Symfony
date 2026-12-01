# IIM A2 CDI – Cours Symfony

Projet Symfony 8.1 (PHP ≥ 8.4) avec Doctrine ORM (MySQL), Twig et AssetMapper.

## Prérequis

À installer sur l'ordinateur :

- [PHP 8.4+](https://www.php.net/downloads) avec les extensions `ctype`, `iconv`, `pdo_mysql`, `intl`
- [Composer](https://getcomposer.org/download/)
- [Symfony CLI](https://symfony.com/download) (recommandé)
- [Git](https://git-scm.com/downloads)
- Un serveur MySQL 8 (ex. [MAMP](https://www.mamp.info/), WAMP, XAMPP ou Docker)

Vérifier que tout est prêt :

```bash
symfony check:requirements
```

## Installation

### 1. Cloner le projet

```bash
git clone https://github.com/yoanncoualan/IIM_A2CDI_2627_Symfony.git
cd IIM_A2CDI_2627_Symfony
```

### 2. Installer les dépendances PHP

```bash
composer install
```

Le dossier `vendor/` n'est pas versionné : cette commande le recrée à partir de `composer.lock`.

### 3. Configurer l'environnement local

Créer un fichier `.env.local` à la racine (il n'est pas versionné) :

```dotenv
DATABASE_URL="mysql://UTILISATEUR:MOT_DE_PASSE@127.0.0.1:PORT/NOM_DE_LA_BASE?serverVersion=8.0&charset=utf8mb4"
APP_SECRET=une_chaine_aleatoire
```

Adapter les valeurs à votre serveur MySQL. Exemples :

| Serveur      | Utilisateur | Mot de passe | Port   |
|--------------|-------------|--------------|--------|
| MAMP (macOS) | `root`      | `root`       | `8889` |
| WAMP / XAMPP | `root`      | *(vide)*     | `3306` |

Pour générer un `APP_SECRET` :

```bash
php -r "echo bin2hex(random_bytes(16)), PHP_EOL;"
```

### 4. Créer la base de données et les tables

Démarrer MySQL, puis :

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate --no-interaction
```

### 5. Lancer le serveur

```bash
symfony serve -d
```

Le site est accessible sur l'URL affichée (en général https://127.0.0.1:8000).

Sans Symfony CLI :

```bash
php -S 127.0.0.1:8000 -t public
```

Pour arrêter le serveur Symfony : `symfony server:stop`.

## Mettre à jour le projet

Après un `git pull`, penser à relancer :

```bash
composer install
php bin/console doctrine:migrations:migrate --no-interaction
```

## En cas de problème

- Vider le cache : `php bin/console cache:clear`
- Vérifier la connexion à la base : `php bin/console dbal:run-sql "SELECT 1"`
- Consulter les logs : `var/log/dev.log`
