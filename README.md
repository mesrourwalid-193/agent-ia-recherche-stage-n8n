# 🤖 Agent IA de Recherche de Stage Automatisée (n8n)

[![n8n](https://img.shields.io/badge/n8n-Workflow-FF6C37?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![OpenAI o3-mini](https://img.shields.io/badge/OpenAI-o3--mini-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)
[![LangChain](https://img.shields.io/badge/LangChain-Integration-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white)](https://langchain.com)
[![Gmail](https://img.shields.io/badge/Gmail-Automated-D14836?style=for-the-badge&logo=gmail&logoColor=white)]()
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Database-34A853?style=for-the-badge&logo=google-sheets&logoColor=white)]()
[![Jina AI](https://img.shields.io/badge/Jina%20AI-Reader%20API-009688?style=for-the-badge&logo=jina&logoColor=white)](https://jina.ai)

Un système autonome de niveau industriel construit sur **n8n** pour automatiser l'intégralité du processus de recherche de stage. Cet agent IA gère à la fois la prospection sortante hyper-personnalisée et le suivi automatique des réponses des recruteurs en temps réel.

---

## 🧭 Architecture Générale

Le projet se compose de deux pipelines principaux entièrement automatisés qui collaborent via une feuille de calcul **Google Sheets** faisant office de base de données (CRM).

### 1. Flux de Prospection Outbound (Envoi)
```mermaid
graph TD
    A["Trigger : Formulaire n8n (Upload CV PDF)"] --> B["Extract Text from PDF"]
    B --> C["Agent IA (Analyse CV & Structuration JSON)"]
    C --> D["Lecture Base Google Sheets (Entreprises cibles)"]
    D --> E["Scraping Web temps réel (Jina AI Reader)"]
    E --> F["AI Agent (o3-mini : Rédaction d'Email Hyper-Personnalisé)"]
    F --> G["Envoi Gmail automatique (avec CV en pièce jointe)"]
    G --> H["Mise à jour Google Sheets (Statut: Envoyé, Date, etc.)"]
    
    style A fill:#ff9990,stroke:#333,stroke-width:2px
    style C fill:#d6e4ff,stroke:#333,stroke-width:1px
    style F fill:#d6e4ff,stroke:#333,stroke-width:1px
    style G fill:#b7eb8f,stroke:#333,stroke-width:2px
    style H fill:#ffe58f,stroke:#333,stroke-width:1px
```

### 2. Flux de Suivi Inbound (Réception & Suivi)
```mermaid
graph TD
    A["Trigger Gmail (Nouveau message non lu)"] --> B["Extraction & Nettoyage sémantique du corps du mail"]
    B --> C["Recherche & Matching dans Google Sheets via l'expéditeur"]
    C --> D["Classificateur IA (Intéressé, Demande_Info, Refus, Autre)"]
    D --> E["Switch de routage intelligent"]
    
    E -->|Intéressé| F["AI Agent : Rédaction d'email de confirmation de RDV"]
    E -->|Demande_Info| G["AI Agent : Rédaction de réponse proactive"]
    E -->|Refus| H["AI Agent : Rédaction de remerciement stratégique"]
    E -->|Autre| I["AI Agent : Rédaction de suivi intelligent"]
    
    F & G & H & I --> J["Envoi automatique de la réponse (Gmail)"]
    J --> K["Mise à jour automatique CRM Google Sheets (Type réponse, date_reponse, thread_id)"]

    style A fill:#ff9990,stroke:#333,stroke-width:2px
    style D fill:#d6e4ff,stroke:#333,stroke-width:1px
    style J fill:#b7eb8f,stroke:#333,stroke-width:2px
    style K fill:#ffe58f,stroke:#333,stroke-width:1px
```

---

## ⚡ Fonctionnalités Clés

* **Extraction Sémantique Multilingue :** Analyse le document PDF du CV à l'aide d'un agent IA pour structurer toutes les informations clés (nom, compétences clés, pitch de 30 mots, durée et type de stage) sous forme d'un objet JSON propre.
* **Scraping Sémantique (Jina AI) :** Analyse l'activité de l'entreprise cible en temps réel en extrayant le contenu textuel de leur site web afin de garantir une personnalisation authentique.
* **Modèle de Raisonnement Avancé :** Utilise la puissance du modèle de raisonnement **o3-mini** d'OpenAI pour rédiger des e-mails percutants, sans fautes, naturels et hautement convaincants.
* **Classification de Sentiments & Intention :** Analyse chaque e-mail entrant des recruteurs pour en déduire leur intérêt réel et orienter automatiquement la réponse stratégique adéquate.
* **Routage Automatisé :** Répond automatiquement dans le fil de discussion existant en moins de 2 minutes pour maximiser le taux de conversion.

---

## 📁 Contenu du Dépôt

* 📄 **`walid mesrour.json`** : L'export complet et directement importable du workflow sous n8n.
* 📕 **`rapport.pdf`** : Rapport détaillé décrivant l'implémentation, les concepts théoriques, l'architecture et les résultats obtenus.
* 🎥 **`video-projet_final.mp4`** : Vidéo de démonstration pratique du fonctionnement de l'agent IA, des formulaires de déclenchement, de l'exécution dans n8n et de la boîte de réception Gmail.

---

## 🚀 Guide de Configuration & Import

### Prérequis
* Un compte [n8n](https://n8n.io/) (Self-hosted ou Cloud).
* Des comptes configurés sur les plateformes suivantes :
  * **OpenAI** (Clé API avec crédits pour `o3-mini`).
  * **Google Sheets** (Accès à l'API Google avec OAuth2).
  * **Gmail** (Accès à l'API Gmail avec OAuth2).

### Étape 1 : Importer le workflow dans n8n
1. Connectez-vous à votre instance n8n.
2. Créez un nouveau workflow vide.
3. Cliquez sur le menu en haut à droite (trois petits points) et sélectionnez **"Import from File..."**.
4. Importez le fichier `walid mesrour.json` présent dans ce dépôt.

### Étape 2 : Préparer la feuille Google Sheets
Créez une feuille Google Sheets nommée **"Liste Rh"** avec une feuille principale appelée **"Liste"** contenant les colonnes suivantes :
* `Entreprise`
* `Secteur`
* `Email RH`
* `Nom_Prénom_RH`
* `Site_Web`
* `Statut` (ex. Envoyé, Intéressé, Refus)
* `Date_Envoi`
* `date_reponse`
* `type_reponse`
* `thread_id`
* `nb_relances`

### Étape 3 : Configurer les connexions (Credentials)
Double-cliquez sur les nœuds n8n suivants pour associer vos propres accès sécurisés :
* **Google Sheets nodes** -> Associez votre compte Google Sheets OAuth2.
* **OpenAI Chat Model node** -> Saisissez votre clé API OpenAI.
* **Gmail / Gmail Trigger nodes** -> Associez votre compte Gmail OAuth2.

*(Note : Aucune clé d'API ou identifiant sensible n'est présent dans le fichier JSON partagé, préservant la sécurité des accès originaux).*

---

## ⚙️ Sécurité et Confidentialité
Conformément aux meilleures pratiques de sécurité logicielle :
* Les **clés API** et les **tokens OAuth2** sont gérés de manière sécurisée en interne par l'instance locale n8n et ne sont **jamais exportés** ou partagés dans le fichier de workflow JSON.
* Vous devez associer vos propres clés et connexions lors de l'importation.

---

Créé avec 💻 et 🧠 par **Walid Mesrour**.
