# TD 07 & TD 08 — Tests unitaires, validateur et tests end-to-end

## Structure

```
src/Validator.php            Classe testée : demain() (JSON) + contrainte Apres(date)
tests/MesDatesTest.php       TD 07 : tests PHPUnit de demain()
tests/ApresTest.php          TD 08 : tests PHPUnit de la contrainte Apres(date)
tests/e2e/nom.test.js        TD 08 : test end-to-end TestCafe
public/forms/apres.php       TD 08 : exemple d'utilisation de la contrainte
public/forms/demain.php      Renvoie la date de demain en JSON
public/nom/index.html        Formulaire (nom + bouton Enregistrer)
public/nom/resultat.php      Affiche le nom en MAJUSCULES
phpunit.xml                  Configuration PHPUnit + couverture de src/
phpcs.xml                    Conventions de codage (PSR-12)
.github/workflows/qualite.yml  Lint + tests + couverture 100 % + TestCafe
```

## Installation (une seule fois)

```bash
composer install
npm install
```

## Lancer les tests

| Commande | Rôle |
|---|---|
| `vendor/bin/phpunit` | Tests unitaires |
| `composer coverage` | Tests + rapport de couverture (ouvrir `coverage/index.html`) |
| `vendor/bin/phpcs` | Lint (convention PSR-12) |
| `npm run test:e2e` | Tests TestCafe (Chrome sans fenêtre) |
| `npm run test:e2e:visible` | Tests TestCafe en voyant Chrome |

Sous Windows (PowerShell) : `vendor\bin\phpunit`, `vendor\bin\phpcs`.

La couverture nécessite Xdebug (ou PCOV) activé dans PHP.
Avec Xdebug, lancer d'abord : `$env:XDEBUG_MODE="coverage"` (PowerShell).

## Voir les exemples dans le navigateur

```bash
php -S localhost:8000 -t public
```

- http://localhost:8000/forms/apres.php
- http://localhost:8000/forms/demain.php
- http://localhost:8000/nom/index.html
