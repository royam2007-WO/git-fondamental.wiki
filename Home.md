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
sequenceDiagram
    participant Client
    participant API
    participant Database

    Client->>API: POST /users
    API->>Database: INSERT user
    Database-->>API: User created
    API-->>Client: 201 Created
```