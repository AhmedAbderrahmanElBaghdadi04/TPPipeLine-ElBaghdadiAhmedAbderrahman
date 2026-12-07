# TPPipeLine-ElBaghdadiAhmedAbderrahman — TP Jenkins Pipeline

**Étudiant :** EL BAGHDADI Ahmed Abderrahman
**Encadrant :** M. Kouissi Mohamed
**Module :** Intégration continue / DevOps

## 1. Objectif

Mettre en place un pipeline d'intégration continue avec **Jenkins** qui récupère le code depuis GitHub, le compile, exécute les tests unitaires, génère le livrable (JAR) et lance l'application. Le pipeline est décrit en code dans le fichier `Jenkinsfile`.

## 2. Technologies

| Outil | Rôle |
|---|---|
| Java 17 | Langage du projet |
| Maven 3 | Build et gestion des dépendances |
| JUnit 5 | Tests unitaires |
| Git / GitHub | Gestion de version et hébergement du code |
| Jenkins | Serveur d'intégration continue |

## 3. Structure du projet

```
TPPipeLine-ElBaghdadiAhmedAbderrahman/
├── Jenkinsfile                 # Script du pipeline
├── pom.xml                     # Configuration Maven
├── README.md
├── RAPPORT.md                  # Rapport du TP
├── captures/                   # Captures d'exécution
└── src/
    ├── main/java/com/tp/pipeline/
    │   ├── App.java            # Point d'entrée
    │   └── Calculatrice.java   # Logique métier
    └── test/java/com/tp/pipeline/
        └── CalculatriceTest.java   # 5 tests unitaires
```

## 4. Compilation locale

```bash
mvn clean package
java -jar target/tp-pipeline-1.0.0.jar
```

Résultat attendu :

```
=== TP Jenkins Pipeline ===
10 + 5 = 15
10 - 5 = 5
10 * 5 = 50
10 / 5 = 2.0
```

## 5. Le pipeline (`Jenkinsfile`)

| Étape | Action |
|---|---|
| **Checkout** | Récupère le code depuis le dépôt GitHub |
| **Build** | `mvn clean compile` |
| **Test** | `mvn test` + publication des rapports JUnit |
| **Package** | `mvn package` + archivage du JAR |
| **Run** | `java -jar target/tp-pipeline-1.0.0.jar` |

Le bloc `post` affiche le statut final (succès / échec).

## 6. Configuration de Jenkins

1. **Administrer Jenkins > Plugins** : vérifier que *Pipeline*, *Git* et *JUnit* sont installés.
2. **Administrer Jenkins > Tools** :
   - JDK : nom `JDK17` (chemin du JDK 17 installé)
   - Maven : nom `Maven3` (installation automatique ou chemin local)
3. **Nouvel item > Pipeline** nommé `TPPipeLine`.
4. Section *Pipeline* : **Pipeline script from SCM** → SCM : *Git* → URL du dépôt → branche `*/main` → Script Path : `Jenkinsfile`.
5. **Lancer un build**.

## 7. Captures d'exécution

### 7.1 Configuration du job
![Configuration du job](captures/01-configuration.png)

### 7.2 Vue des étapes du pipeline (Stage View)
![Stage View](captures/02-stage-view.png)

### 7.3 Sortie console
![Console Output](captures/03-console-output.png)

### 7.4 Résultats des tests JUnit
![Tests JUnit](captures/04-tests.png)

### 7.5 Artefact archivé (JAR)
![Artefact](captures/05-artefact.png)

## 8. Rapport

Voir [RAPPORT.md](RAPPORT.md).
