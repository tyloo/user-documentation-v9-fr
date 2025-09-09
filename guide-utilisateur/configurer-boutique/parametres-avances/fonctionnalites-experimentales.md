# Fonctionnalités expérimentales

L'activation d'une fonctionnalité expérimentale vous permet de tester une nouvelle fonctionnalité en cours de développement avant sa sortie officielle.

Les fonctionnalités expérimentales (également connues sous le nom de "feature flags") s'adressent aux utilisateurs expérimentés et aventureux, qui souhaitent tester une fonctionnalité qui n'est pas encore suffisamment stable pour être utilisée par tout le monde.

Même si cela peut être amusant, vous devez être conscient des risques potentiels de telles expériences :

* Les fonctionnalités expérimentales sont encore en cours de développement. Leur activation peut donc avoir des conséquences inattendues et entraîner une perte de données.
* Dans tous les cas, il ne faut jamais expérimenter en production.

### Activer la page produit expérimentale

La page produit expérimentale est disponible sur PrestaShop 1.7.8. Cette page bénéficie de performances accrues et inclut de nouvelles fonctionnalités telles qu'un nouveau système de gestion des déclinaisons. Il s'agit d'un travail en cours et certaines fonctionnalités ne sont pas encore disponibles.

Pour activer la page produit expériementale dans votre back-office, activez la fonctionnalité sur la page **Paramètres avancés > Fonctionnalités expérimentales** et enregistrez.

![](<../../../.gitbook/assets/image (46) (1).png>)

Ensuite, allez dans **Catalogue > Produits**. Vous devriez remarquer quelques changements, notamment un nouveau bouton : "Nouveau produit sur la page expérimentale". Cliquez dessus pour ouvrir la page produit expérimentale.

Vous pouvez également modifier un produit existant sur la page expérimentale, en sélectionnant cette option dans le menu hamburger de la colonne "Actions" dans la liste des produits.

## **Fonctionnalités nouvelles et expérimentales** (PrestaShop 8.1)

{% hint style="info" %}
PrestaShop 8.1 bénéficie d'une [nouvelle page produit.](../../vendre/gerer-catalogue/nouvelle-page-produits-prestashop-8.1.md)

Afin d'utiliser celle-ci, activez la sur la page **Fonctionnalités nouvelles et expérimentales** sur PrestaShop 8.1.
{% endhint %}

<figure><img src="../../../.gitbook/assets/image (7) (1).png" alt=""><figcaption></figcaption></figure>

## Nouvelles fonctionnalités de PrestaShop 9

PrestaShop 9 introduit plusieurs fonctionnalités majeures et améliorations qui sont maintenant **stables et prêtes pour la production** :

### 🚀 Nouvelle API Admin
PrestaShop 9 dispose d'une **nouvelle API Admin** alimentée par API Platform, offrant :
- **API Platform 3** : Points de terminaison RESTful avec architecture moderne
- **Authentification OAuth2** : Système d'authentification sécurisé et moderne
- **Documentation générée automatiquement** : Documentation API interactive à `/api/docs`
- **Architecture CQRS** : Meilleure séparation des préoccupations et performance
- **Permissions granulaires** : Contrôle d'accès fin avec des portées
- **Limitation de débit** : Protection intégrée contre les abus

### 🎨 Thème Hummingbird
Un nouveau thème front-office construit avec des technologies modernes :
- **Bootstrap 5.2 LTS** : Dernière version du framework Bootstrap pour un design cohérent
- **TypeScript & BEM CSS** : Développement amélioré avec sécurité des types et architecture propre
- **Optimisé pour les performances** : Temps de chargement plus rapides et meilleurs Core Web Vitals
- **Support du mode sombre** : Capacité de thème sombre intégrée
- **Accessibilité** : Design conforme WCAG 2.1 AA
- **Mobile First** : Design responsive optimisé pour tous les appareils

### 🛍️ Gestion des produits améliorée
- **Nouvelle Page Produit** : Maintenant l'interface par défaut avec migration Symfony
- **Gestion des Combinaisons Améliorée** : Génération et opérations en lot améliorées
- **Système de Stock Delta** : Ajouter/soustraire les quantités de stock avec meilleur suivi
- **Validation en Temps Réel** : Retour instantané sur les entrées de formulaire
- **Nouveaux Hooks Développeur** : Options de personnalisation améliorées pour les modules

### ⚡ Performance & Technologie
- **Symfony 6.4 LTS** : Support à long terme jusqu'en novembre 2027
- **Compatibilité PHP 8.1-8.4** : Support pour les versions PHP modernes
- **Support WebP et AVIF** : Support natif pour les formats d'image modernes
- **CSS Critique** : Styles above-the-fold intégrés pour un rendu plus rapide
- **Lazy Loading** : Images et contenu chargés à la demande

### 🔒 Améliorations de sécurité
- **Authentification Améliorée** : OAuth2 pour l'API Admin
- **Meilleure Validation d'Entrée** : Pratiques de sécurité améliorées
- **Protection XSS** : Protection cross-site scripting améliorée
- **Sécurité des Sessions** : Gestion des sessions améliorée

{% hint style="success" %}
**Toutes les fonctionnalités de PrestaShop 9 sont maintenant stables et prêtes pour la production.** Aucun drapeau de fonctionnalité expérimentale n'est requis - ces fonctionnalités constituent l'expérience par défaut dans PrestaShop 9.
{% endhint %}

{% hint style="info" %}
Pour des informations détaillées sur ces fonctionnalités, consultez le [Changelog PrestaShop 9](../prestashop-9-changelog.md) et la [documentation de l'API Admin](api-admin.md).
{% endhint %}
