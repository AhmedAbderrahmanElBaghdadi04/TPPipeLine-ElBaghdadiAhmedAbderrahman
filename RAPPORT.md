# Rapport — TP Jenkins Pipeline

**Étudiant :** EL BAGHDADI Ahmed Abderrahman
**Encadrant :** M. Kouissi Mohamed
**Date :** décembre 2026

---

## 1. Introduction

L'intégration continue (CI) consiste à intégrer, compiler et tester automatiquement le code à chaque modification. Elle permet de détecter les erreurs tôt et de toujours disposer d'une version livrable du logiciel.

**Jenkins** est un serveur d'automatisation open source très utilisé pour la CI/CD. Depuis Jenkins 2, les traitements peuvent être décrits sous forme de **Pipeline as Code** dans un fichier `Jenkinsfile`, versionné avec le code source.

L'objectif de ce TP est de créer un pipeline Jenkins complet pour un projet Java/Maven hébergé sur GitHub.

## 2. Notions clés

- **Pipeline** : suite d'étapes automatisées qui mènent le code du dépôt jusqu'au livrable.
- **Jenkinsfile** : fichier texte qui décrit le pipeline (syntaxe Groovy).
- **Pipeline déclaratif** : syntaxe structurée (`pipeline { agent … stages { … } }`), plus lisible que la syntaxe scriptée.
- **Agent** : machine (ou nœud) qui exécute le pipeline. `agent any` = n'importe quel nœud disponible.
- **Stage** : grande étape logique (Build, Test…), visible dans la *Stage View*.
- **Step** : commande élémentaire exécutée dans un stage (`sh`, `bat`, `echo`, `junit`…).
- **Post** : actions exécutées après le pipeline ou un stage, selon le résultat (`always`, `success`, `failure`).

## 3. Projet réalisé

Il s'agit d'une application Java simple, une **calculatrice** (addition, soustraction, multiplication, division) avec gestion de la division par zéro.

- `Calculatrice.java` : la logique métier.
- `App.java` : programme principal qui affiche quelques calculs.
- `CalculatriceTest.java` : **5 tests unitaires JUnit 5**, dont un qui vérifie l'exception levée lors d'une division par zéro.
- `pom.xml` : configuration Maven (Java 17, JUnit 5, JAR exécutable).

## 4. Description du Jenkinsfile

| Élément | Rôle |
|---|---|
| `agent any` | Exécute le pipeline sur n'importe quel agent disponible |
| `tools` | Utilise le JDK 17 et Maven configurés dans Jenkins |
| `options` | Horodatage des logs, conservation des 10 derniers builds, timeout de 15 min |
| `environment` | Variables `APP_NAME` et `APP_VERSION` |
| Stage **Checkout** | `checkout scm` récupère le code du dépôt GitHub |
| Stage **Build** | `mvn clean compile` compile le code |
| Stage **Test** | `mvn test` puis `junit` publie les résultats dans Jenkins |
| Stage **Package** | `mvn package` crée le JAR, `archiveArtifacts` l'archive |
| Stage **Run** | Lance l'application avec `java -jar` |
| `post` | Affiche un message de succès ou d'échec et le numéro de build |

La fonction `runCmd()` utilise `isUnix()` pour exécuter `sh` sous Linux/macOS et `bat` sous Windows, ce qui rend le pipeline portable.

## 5. Mise en œuvre

1. Création du projet Maven et vérification de la compilation en local (`mvn clean package`).
2. Création du dépôt GitHub `TPPipeLine-ElBaghdadiAhmedAbderrahman` et envoi du code (`git push`).
3. Configuration de Jenkins : plugins (Pipeline, Git, JUnit) et outils (`JDK17`, `Maven3`).
4. Création d'un job de type **Pipeline** avec l'option *Pipeline script from SCM* pointant vers le dépôt GitHub et le `Jenkinsfile`.
5. Lancement du build et vérification de chaque étape.

## 6. Résultats

- Les 5 étapes (Checkout, Build, Test, Package, Run) s'exécutent avec succès.
- Les 5 tests unitaires passent : 0 échec.
- Le fichier `tp-pipeline-1.0.0.jar` est archivé comme artefact du build.
- L'application affiche les résultats des calculs dans la console Jenkins.

Les captures d'exécution sont présentées dans le [README.md](README.md#7-captures-dexécution).

## 7. Difficultés rencontrées

- **Noms des outils** : les noms utilisés dans le bloc `tools` (`JDK17`, `Maven3`) doivent correspondre exactement à ceux déclarés dans *Administrer Jenkins > Tools*, sinon le pipeline échoue dès le début.
- **Windows / Linux** : la commande `sh` ne fonctionne pas sous Windows. Une fonction utilisant `isUnix()` a été ajoutée pour choisir entre `sh` et `bat`.
- **Branche Git** : la branche par défaut de GitHub est `main` et non `master`. Il faut l'indiquer dans la configuration du job.

## 8. Conclusion

Ce TP a permis de mettre en place une chaîne d'intégration continue complète avec Jenkins. Le pipeline décrit en code (`Jenkinsfile`) est versionné avec le projet, reproductible et facile à faire évoluer. Chaque modification poussée sur GitHub peut ainsi être compilée, testée et empaquetée automatiquement.

Pistes d'amélioration :
- déclencher le build automatiquement à chaque `push` grâce à un **webhook GitHub** ;
- ajouter une analyse de qualité de code avec **SonarQube** ;
- construire une image **Docker** et la déployer automatiquement.
