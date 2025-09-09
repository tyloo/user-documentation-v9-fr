# API Admin

PrestaShop 9 introduit une toute nouvelle **API Admin** alimentée par API Platform, remplaçant l'ancien système de webservice. Cette API moderne offre une meilleure sécurité, des performances améliorées et une expérience développeur optimisée pour l'intégration avec des systèmes externes et des applications.

## Vue d'ensemble

L'API Admin est construite sur **API Platform version 3** et utilise **OAuth2** pour l'authentification et l'autorisation. Elle suit les standards modernes d'API REST et fournit des points de terminaison complets pour gérer votre boutique PrestaShop de manière programmatique.

### Avantages clés

- **Architecture moderne** : Construite sur API Platform avec le pattern CQRS (Command Query Responsibility Segregation)
- **Sécurité renforcée** : Authentification OAuth2 avec permissions granulaires
- **Meilleures performances** : Points de terminaison optimisés avec des temps de réponse améliorés
- **Documentation complète** : Documentation API générée automatiquement
- **Convivialité développeur** : Réponses basées sur JSON avec gestion d'erreurs claire
- **Extensible** : Facilement extensible avec des modules personnalisés

## Premiers pas

### Accéder à la documentation API

La documentation de l'API Admin est générée automatiquement et disponible dans votre back-office :

1. Naviguez vers **Paramètres avancés > API Admin**
2. Cliquez sur **"Voir la documentation API"** pour accéder à la documentation interactive
3. La documentation est également disponible à `/api/docs` sur votre boutique

### URL de base

Tous les points de terminaison de l'API sont disponibles sous le chemin `/api/v1/` :

```
https://votre-boutique.com/api/v1/
```

## Authentification

L'API Admin utilise **OAuth2** pour une authentification sécurisée. Vous devrez :

1. **Créer un client API** : Générer des identifiants client dans le back-office
2. **Obtenir un token d'accès** : Utiliser vos identifiants pour obtenir un token d'accès
3. **Inclure le token** : Ajouter le token à vos requêtes API

### Créer des identifiants API

1. Allez dans **Paramètres avancés > API Admin**
2. Cliquez sur **"Ajouter un nouveau client API"**
3. Remplissez les informations requises :
   - **Nom du client** : Un nom descriptif pour votre application
   - **Description** : À quoi ce client API sera utilisé
   - **Portées** : Sélectionnez les permissions dont votre application a besoin
4. Cliquez sur **"Enregistrer"** pour générer vos identifiants client

### Portées disponibles

L'API Admin fournit des permissions granulaires via les portées :

- **Produits** : Gérer le catalogue de produits, les catégories et les attributs
- **Commandes** : Gérer les commandes, les clients et la gestion des commandes
- **Modules** : Installer, configurer et gérer les modules
- **Configuration** : Accéder et modifier les paramètres de la boutique
- **Statistiques** : Voir les analyses et rapports
- **Fichiers** : Gérer les téléchargements et téléversements de fichiers

## Points de terminaison disponibles

### Produits et catalogue
- `GET /api/v1/products` - Lister tous les produits
- `POST /api/v1/products` - Créer un nouveau produit
- `GET /api/v1/products/{id}` - Obtenir les détails d'un produit
- `PUT /api/v1/products/{id}` - Mettre à jour un produit
- `DELETE /api/v1/products/{id}` - Supprimer un produit
- `GET /api/v1/categories` - Lister les catégories
- `GET /api/v1/attributes` - Lister les attributs de produits

### Commandes et clients
- `GET /api/v1/orders` - Lister toutes les commandes
- `GET /api/v1/orders/{id}` - Obtenir les détails d'une commande
- `PUT /api/v1/orders/{id}` - Mettre à jour le statut d'une commande
- `GET /api/v1/customers` - Lister les clients
- `GET /api/v1/customers/{id}` - Obtenir les détails d'un client

### Modules
- `GET /api/v1/modules` - Lister les modules installés
- `POST /api/v1/modules/{name}/install` - Installer un module
- `POST /api/v1/modules/{name}/uninstall` - Désinstaller un module
- `GET /api/v1/modules/{name}/configuration` - Obtenir la configuration d'un module

### Configuration
- `GET /api/v1/configuration` - Obtenir la configuration de la boutique
- `PUT /api/v1/configuration/{key}` - Mettre à jour une valeur de configuration

## Exemples d'utilisation

### Obtenir des informations sur les produits

```bash
curl -H "Authorization: Bearer VOTRE_TOKEN_ACCES" \
     -H "Content-Type: application/json" \
     https://votre-boutique.com/api/v1/products
```

### Créer un nouveau produit

```bash
curl -X POST \
     -H "Authorization: Bearer VOTRE_TOKEN_ACCES" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Nouveau produit",
       "price": 29.99,
       "description": "Description du produit",
       "active": true
     }' \
     https://votre-boutique.com/api/v1/products
```

### Mettre à jour le statut d'une commande

```bash
curl -X PUT \
     -H "Authorization: Bearer VOTRE_TOKEN_ACCES" \
     -H "Content-Type: application/json" \
     -d '{
       "status": "expedie"
     }' \
     https://votre-boutique.com/api/v1/orders/123
```

## Gestion des erreurs

L'API Admin fournit des réponses d'erreur claires avec des codes de statut HTTP :

- **200 OK** : Requête réussie
- **201 Created** : Ressource créée avec succès
- **400 Bad Request** : Données de requête invalides
- **401 Unauthorized** : Authentification requise
- **403 Forbidden** : Permissions insuffisantes
- **404 Not Found** : Ressource non trouvée
- **500 Internal Server Error** : Erreur serveur

### Format de réponse d'erreur

```json
{
  "error": "validation_failed",
  "message": "Les données fournies sont invalides",
  "details": {
    "name": "Ce champ est requis",
    "price": "Le prix doit être un nombre positif"
  }
}
```

## Limitation de débit

L'API Admin inclut une limitation de débit pour assurer une utilisation équitable :

- **Limite par défaut** : 1000 requêtes par heure par client
- **Limite de rafale** : 100 requêtes par minute
- **En-têtes** : Les informations de limitation de débit sont incluses dans les en-têtes de réponse

## Migration depuis l'ancien webservice

Si vous effectuez une mise à niveau depuis PrestaShop 8, l'ancien système de webservice a été remplacé. Principales différences :

### Ce qui a changé
- **Authentification** : OAuth2 au lieu des clés API
- **Structure d'URL** : `/api/v1/` au lieu de `/api/`
- **Format de réponse** : JSON au lieu de XML
- **Gestion d'erreurs** : Réponses d'erreur améliorées
- **Documentation** : Documentation API interactive

### Étapes de migration
1. **Mettre à jour l'authentification** : Passer des clés API à OAuth2
2. **Mettre à jour les URLs** : Changer les URLs des points de terminaison vers la nouvelle structure
3. **Mettre à jour l'analyse** : Passer de l'analyse XML à JSON
4. **Tester l'intégration** : Vérifier que toutes les fonctionnalités fonctionnent correctement

## Bonnes pratiques

### Sécurité
- **Utiliser HTTPS** : Toujours utiliser des connexions sécurisées
- **Faire tourner les tokens** : Actualiser régulièrement les tokens d'accès
- **Limiter les portées** : Ne demander que les permissions nécessaires
- **Surveiller l'utilisation** : Garder une trace de l'utilisation de l'API

### Performance
- **Utiliser la pagination** : Pour les grands ensembles de données, utiliser les paramètres de pagination
- **Mettre en cache les réponses** : Mettre en cache les données fréquemment accédées
- **Opérations par lot** : Utiliser les points de terminaison en lot quand disponibles
- **Optimiser les requêtes** : Utiliser les filtres pour réduire la taille de la réponse

### Développement
- **Utiliser la documentation** : Se référer toujours à la documentation interactive
- **Gérer les erreurs** : Implémenter une gestion d'erreurs appropriée
- **Tester soigneusement** : Tester toutes les interactions API
- **Contrôle de version** : Garder une trace des versions API

## Dépannage

### Problèmes courants

**Erreurs d'authentification**
- Vérifiez que vos identifiants client sont corrects
- Vérifiez que votre token d'accès est valide et n'a pas expiré
- Assurez-vous d'utiliser le bon format d'en-tête d'autorisation

**Erreurs de permissions**
- Vérifiez que votre client API a les portées requises
- Vérifiez que le compte utilisateur a les permissions nécessaires
- Assurez-vous que la ressource existe et est accessible

**Limitation de débit**
- Surveillez votre fréquence de requêtes
- Implémentez un backoff exponentiel pour les nouvelles tentatives
- Considérez la mise en cache des réponses pour réduire les appels API

### Obtenir de l'aide

- **Documentation API** : Utilisez la documentation interactive à `/api/docs`
- **Documentation développeur** : Visitez [devdocs.prestashop-project.org](https://devdocs.prestashop-project.org/9/admin-api/)
- **Support communautaire** : Rejoignez les forums communautaires PrestaShop
- **Support professionnel** : Contactez PrestaShop pour le support entreprise

{% hint style="info" %}
L'API Admin est conçue pour être le moyen principal d'intégration avec PrestaShop 9. Elle fournit une façon moderne, sécurisée et efficace de gérer votre boutique de manière programmatique.
{% endhint %}
