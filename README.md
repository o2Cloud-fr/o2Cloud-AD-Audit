# o2Cloud AD Audit

Application web professionnelle d'audit et reporting Active Directory avec interface moderne et exports PDF/Excel.

![PHP](https://img.shields.io/badge/PHP-8.0%2B-blue?logo=php&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-Dependency_Manager-885630?logo=composer)
![LDAP](https://img.shields.io/badge/LDAP-Active_Directory-blue?logo=microsoft&logoColor=white)
![LDAPS](https://img.shields.io/badge/LDAPS-Secure-green?logo=letsencrypt&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-38BDF8?logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## 🚀 Fonctionnalités

### 🔍 Audits disponibles

- ✅ **Comptes inactifs** : Détection des comptes sans connexion depuis X jours (paramétrable)
- ✅ **Comptes expirés/désactivés** : Liste des comptes expirés ou désactivés avec distinction
- ✅ **Dernières connexions** : Classement par date décroissante des dernières connexions
- ✅ **Analyse des mots de passe** :
  - Mots de passe n'expirant jamais
  - Mots de passe expirés
  - Mots de passe expirant bientôt
  - Conformité avec la politique AD
- ✅ **Comptes privilégiés** : Identification des membres de groupes sensibles (Domain Admins, Enterprise Admins, etc.)

### 📊 Reporting et exports

- **Exports Excel** : Rapports détaillés avec mise en forme professionnelle
- **Exports PDF** : Documents prêts à imprimer ou archiver
- **Tableau de bord interactif** : Statistiques globales avec graphiques Chart.js
- **Données en temps réel** : Synchronisation directe avec Active Directory

### ✨ Interface moderne

- 🎨 Design responsive avec TailwindCSS
- 🌙 Mode clair/sombre (détection automatique)
- 📱 Compatible mobile, tablette et desktop
- 🔄 Chargement asynchrone des données
- 📈 Visualisations graphiques interactives

### 🔒 Sécurité

- 🔐 Authentification via Active Directory
- 👥 Contrôle d'accès basé sur les groupes AD
- 🚫 Limitation des tentatives de connexion
- ⏱️ Timeout de session configurable
- 🛡️ Protection CSRF sur tous les formulaires
- 📖 **Mode lecture seule** : Aucune modification d'Active Directory

## 📋 Prérequis

- PHP 8.0 ou supérieur
- Extension PHP LDAP (`php-ldap`)
- Extension PHP OpenSSL (`php-openssl`)
- Extension PHP mbstring (`php-mbstring`)
- Composer
- Serveur web (Apache/Nginx)
- Accès à un serveur Active Directory
- Compte de service AD avec permissions de lecture

## 🛠️ Installation

### 1. Cloner le repository

```bash
git clone https://github.com/o2Cloud-fr/o2Cloud-AD-Audit.git
cd o2Cloud-AD-Audit
```

### 2. Installer les dépendances

```bash
composer install
```

### 3. Configuration du serveur web

#### Apache

Créer un VirtualHost :

```apache
<VirtualHost *:443>
    ServerName audit.exemple.com
    DocumentRoot /var/www/o2Cloud-AD-Audit/public
    
    <Directory /var/www/o2Cloud-AD-Audit/public>
        AllowOverride All
        Require all granted
    </Directory>
    
    SSLEngine on
    SSLCertificateFile /path/to/certificate.crt
    SSLCertificateKeyFile /path/to/private.key
</VirtualHost>
```

#### Nginx

```nginx
server {
    listen 443 ssl;
    server_name audit.exemple.com;
    root /var/www/o2Cloud-AD-Audit/public;
    
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

### 4. Permissions des fichiers

```bash
# Linux
chmod 755 /var/www/o2Cloud-AD-Audit
chmod 755 /var/www/o2Cloud-AD-Audit/public
chmod 644 /var/www/o2Cloud-AD-Audit/public/index.php
chmod 775 /var/www/o2Cloud-AD-Audit/config
chmod 775 /var/www/o2Cloud-AD-Audit/logs
chmod 775 /var/www/o2Cloud-AD-Audit/exports
chown -R www-data:www-data /var/www/o2Cloud-AD-Audit
```

### 5. Installation via l'interface web

1. Accéder à `https://audit.exemple.com/install.php`
2. Suivre l'assistant d'installation
3. Configurer les paramètres Active Directory :
   - **Serveur AD** : dc.contoso.com
   - **Port LDAP** : 636 (LDAPS recommandé) ou 389 (LDAP)
   - **Base DN** : DC=contoso,DC=com
   - **Compte de service** : CN=Service Account,OU=Service Accounts,DC=contoso,DC=com
   - **Mot de passe du compte de service**
4. Configurer le groupe d'administration (qui peut accéder à l'audit)
5. Configurer les paramètres d'audit (seuils d'inactivité, âge des mots de passe)
6. Valider la configuration

L'assistant testera automatiquement la connexion à Active Directory.

## ⚙️ Configuration

### Structure de configuration

```php
return [
    'ad' => [
        'server' => 'dc.contoso.com',
        'port' => 636,
        'use_ssl' => true,
        'base_dn' => 'DC=contoso,DC=com',
        'service_account_dn' => 'CN=Service Account,OU=Service Accounts,DC=contoso,DC=com',
        'service_account_password' => 'VotreMotDePasseSecurise',
    ],
    'security' => [
        'admin_group_enabled' => true,
        'admin_group_dn' => 'CN=AD_Auditors,OU=Security,OU=Grps,DC=contoso,DC=com',
        'session_timeout' => 900,
        'max_login_attempts' => 5,
    ],
    'audit' => [
        'inactive_days' => 90,              // Seuil d'inactivité
        'max_password_age' => 90,           // Âge maximum du mot de passe
        'password_warning_days' => 14,      // Alerte avant expiration
    ],
];
```

## 🔑 Configuration Active Directory

### Compte de service

Le compte de service doit avoir les permissions suivantes en **lecture seule** :

1. **Lecture** sur l'annuaire pour authentifier les utilisateurs
2. **Read All Properties** sur les objets utilisateurs
3. **Read Members** sur les groupes
4. **Pas de permission d'écriture nécessaire** (audit en lecture seule)

### Délégation de contrôle

Pour déléguer les permissions au compte de service :

1. Ouvrir **Active Directory Users and Computers**
2. Clic droit sur le domaine → **Delegate Control**
3. Ajouter le compte de service
4. Sélectionner **Read all user information**
5. Pas besoin de permissions d'écriture

### Groupe d'administration

Exemple de groupe AD pour le contrôle d'accès :

```
DN: CN=AD_Auditors,OU=Security,OU=Grps,DC=contoso,DC=com
Description: Auditeurs autorisés à accéder aux rapports AD
Type: Security Group - Global
Membres: Ajouter les auditeurs autorisés
```

## 📖 Utilisation

### Accès au tableau de bord

1. Se connecter avec un compte membre du groupe auditeur
2. Consulter les statistiques globales
3. Naviguer entre les différents rapports via les onglets

### Exports de rapports

#### Export Excel
- Cliquer sur le bouton **Excel** dans l'onglet souhaité
- Le fichier sera téléchargé automatiquement
- Format : `.xlsx` avec mise en forme professionnelle

#### Export PDF
- Cliquer sur le bouton **PDF** dans l'onglet souhaité
- Le fichier sera téléchargé automatiquement
- Format : `.pdf` prêt à imprimer

### Rapports disponibles

#### 1. Comptes inactifs
- Liste des comptes sans connexion depuis X jours
- Paramétrable : 30, 60, 90, 180, 365 jours
- Informations : utilisateur, dernière connexion, département, statut

#### 2. Comptes expirés/désactivés
- Section **Expirés** : comptes avec date d'expiration dépassée
- Section **Désactivés** : comptes désactivés manuellement
- Distinction claire entre les deux types

#### 3. Dernières connexions
- Top 100 des dernières connexions
- Classement par date décroissante
- Utile pour identifier les utilisateurs actifs

#### 4. Analyse des mots de passe
- **N'expire jamais** : comptes avec politique particulière
- **Expirés** : mots de passe ayant dépassé la durée maximale
- **Expirant bientôt** : alertes dans les 14 jours (paramétrable)

#### 5. Comptes privilégiés
- Identification automatique des groupes sensibles :
  - Domain Admins / Admins du domaine
  - Enterprise Admins / Administrateurs de l'entreprise
  - Schema Admins / Administrateurs du schéma
  - Operators (Account, Backup, Server, Print)
- Liste des membres avec dernière connexion

## 🔒 Sécurité

### Bonnes pratiques implémentées

- ✅ Connexion LDAPS (LDAP over SSL) ou LDAP+STARTTLS
- ✅ Validation des certificats SSL/TLS
- ✅ Protection CSRF
- ✅ Validation des entrées utilisateur
- ✅ Timeout de session
- ✅ Limitation des tentatives de connexion
- ✅ Logs des accès et audits
- ✅ **Mode lecture seule** : aucune modification AD
- ✅ Sanitisation des requêtes LDAP

### Recommandations

1. **Utiliser HTTPS** : Toujours déployer avec un certificat SSL/TLS valide
2. **Firewall** : Limiter l'accès aux ports LDAP/LDAPS uniquement depuis le serveur web
3. **Audit** : Surveiller les logs d'accès régulièrement
4. **Backup** : Sauvegarder régulièrement la configuration
5. **Principe du moindre privilège** : Le compte de service ne doit avoir que les permissions de lecture

## 📊 Structure du projet

```
o2Cloud-AD-Audit/
├── composer.json
├── config/
│   ├── config.php           # Configuration générée
│   └── config.example.php   # Exemple de configuration
├── logs/
│   ├── access.log
│   ├── audit.log
│   └── errors.log
├── exports/                 # Rapports générés
│   ├── *.xlsx
│   └── *.pdf
├── public/
│   ├── index.php           # Point d'entrée
│   ├── install.php         # Assistant d'installation
│   ├── diagnostic.php      # Page de diagnostic
│   └── .htaccess
├── src/
│   ├── ADConnector.php     # Gestion connexion AD
│   ├── AuditManager.php    # Logique d'audit
│   ├── ReportGenerator.php # Génération rapports
│   └── Security.php        # Fonctions de sécurité
├── views/
│   ├── login.php
│   ├── dashboard.php
│   └── install.php
└── README.md
```

## 🛠 Dépannage

### Erreur "Cannot connect to LDAP server"

**Cause** : Problème de connectivité réseau ou certificat SSL

**Solutions** :
1. Vérifier que le serveur AD est accessible
2. Tester la connexion : `telnet dc.contoso.com 636`
3. Vérifier les certificats SSL pour LDAPS

### Erreur "Insufficient access rights"

**Cause** : Le compte de service n'a pas les permissions de lecture

**Solutions** :
1. Vérifier les permissions de lecture sur le domaine
2. Utiliser la page de diagnostic pour tester

### Exports ne fonctionnent pas

**Cause** : Permissions d'écriture sur le dossier exports

**Solutions** :
1. `chmod 775 /var/www/o2Cloud-AD-Audit/exports`
2. `chown www-data:www-data /var/www/o2Cloud-AD-Audit/exports`

## 📄 License

MIT License - Voir le fichier LICENSE pour plus de détails

## 💥 Support

Pour toute question ou problème :
- Ouvrir une issue sur GitHub
- Consulter la documentation
- Utiliser la page de diagnostic intégrée

## 📝 Changelog

### Version 1.0.0 (2025-01-04)

#### Ajouté
- ✨ Interface moderne avec mode clair/sombre
- 🔐 Authentification sécurisée via Active Directory
- 🔍 Audit des comptes inactifs
- 📊 Rapport des comptes expirés/désactivés
- 🕒 Liste des dernières connexions
- 🔑 Analyse complète des mots de passe
- 👑 Identification des comptes privilégiés
- 📄 Exports Excel avec PhpSpreadsheet
- 📑 Exports PDF avec TCPDF
- 📈 Tableau de bord avec graphiques Chart.js
- 🛡️ Sécurité renforcée (CSRF, rate limiting, sessions)
- 📖 Mode lecture seule (pas de modification AD)
- 🌐 Support LDAPS et LDAP+TLS
- 🎨 Design responsive adaptatif
- 🔧 Assistant d'installation guidé
- 🩺 Page de diagnostic complète

## 📧 Contact

Développé avec ❤️ pour simplifier l'audit Active Directory

---

**Note importante** : Cette application fonctionne en **lecture seule**. Aucune modification ne sera jamais apportée à votre Active Directory.