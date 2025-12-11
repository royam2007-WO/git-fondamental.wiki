# 📋 TaskMaster

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Python](https://img.shields.io/badge/python-3.8+-green)
![License](https://img.shields.io/badge/license-MIT-yellow)

> Une application CLI simple et puissante pour gérer vos tâches quotidiennes.

## 📖 Table des matières

- [Fonctionnalités](#fonctionnalités)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Configuration](#configuration)
- [Roadmap](#roadmap)
- [Contribution](#contribution)
- [Licence](#licence)

## ✨ Fonctionnalités

- ✅ Création rapide de tâches
- 📅 Gestion des dates d'échéance
- 🎯 Système de priorités (haute, moyenne, basse)
- 🏷️## `` Tags et catégories
- 📊 Statistiques de productivité


**📖 Documentation**

* [Home](Home)
* [Getting Started](Getting-Started)

**⚙️ Configuration**

* [Installation](Installation)
* [Configuration](Configuration)

**📚 Référence**

* [API Reference](API-Reference)
* [FAQ](FAQ)

**🤝 Communauté**

* [Contributing](Contributing)
* [Code of Conduct](Code-of-Conduct)

```mermaid
graph TD
    A[Début] --> B{Utilisateur connecté?}
    B -->|Oui| C[Afficher dashboard]
    B -->|Non| D[Page de connexion]
    D --> E[Saisir identifiants]
    E --> F{Identifiants valides?}
    F -->|Oui| C
    F -->|Non| G[Afficher erreur]
    G --> D
```

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Database

    Client->>API: POST /users
    API->>Database: INSERT user
    Database-->>API: User created
    API-->>Client: 201 Created
```

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +login()
        +logout()
    }
    class Task {
        +int id
        +string title
        +boolean completed
        +complete()
    }
    User "1" --> "*" Task : owns
```