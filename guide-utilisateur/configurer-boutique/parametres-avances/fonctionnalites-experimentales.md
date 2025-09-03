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

PrestaShop 9 introduit plusieurs fonctionnalités majeures et améliorations :

### Nouvelle API Admin
PrestaShop 9 dispose d'une **nouvelle API Admin** alimentée par API Platform, offrant :
- Des points de terminaison RESTful pour une meilleure intégration avec les systèmes externes
- Des capacités d'automatisation améliorées pour la gestion de la boutique
- Une conception d'API moderne utilisant JSON et les standards REST
- Une meilleure expérience développeur pour les intégrations personnalisées

### Thème Hummingbird
Un nouveau thème front-office construit avec :
- **Bootstrap 5 LTS** pour des composants de design modernes et cohérents
- **TypeScript** et convention de nommage CSS BEM
- Performance et maintenabilité améliorées
- Support des thèmes sombres et standards web modernes

### Gestion des produits améliorée
- Nouvelle interface de page produit dans le back-office
- Système de gestion des déclinaisons amélioré
- Meilleure performance et expérience utilisateur

### Support WebP et AVIF
- Support natif des formats d'image modernes
- Performance de chargement des pages améliorée
- Meilleure optimisation SEO

### Symfony 6.4 LTS
- Support à long terme jusqu'en novembre 2027
- Performance et sécurité améliorées
- Compatibilité PHP 8.1-8.4 moderne
- Meilleurs outils et architecture développeur

{% hint style="info" %}
Ces fonctionnalités sont maintenant stables dans PrestaShop 9 et ne nécessitent plus l'activation de drapeaux de fonctionnalités expérimentales.
{% endhint %}
