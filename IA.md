# IA.md — Utilisation de l'intelligence artificielle

**TP2 — Application Web avec LangChain4j**

**Étudiant :** ELBOUDIHI Mohamed Elamine-9

**Outil utilisé :** ChatGPT (OpenAI)

## Remarques concernant les ressources pédagogiques

Lors de la réalisation de ce TP, ainsi que des TP précédents, j'ai rencontré certaines difficultés concernant les ressources pédagogiques mises à disposition. Plusieurs liens vers les fichiers de code et les corrections étaient inaccessibles, notamment en raison d'erreurs HTTP 403. Certaines consignes techniques étaient également réparties dans de longues explications, ce qui rendait parfois difficile l'identification des étapes concrètes à réaliser.

## 1. Problème de prise en compte des dépendances Maven

### Problème rencontré

Après la modification du fichier `pom.xml`, j'ai rencontré une difficulté concernant la prise en compte des dépendances Maven dans IntelliJ.

### Raison de l'utilisation de l'IA

Identifier la cause du problème et comprendre comment actualiser les dépendances du projet dans IntelliJ.

### Prompt utilisé

Reconstitution du prompt (texte original à retrouver) :

> J'ai ajouté les dépendances nécessaires dans le fichier pom.xml, mais IntelliJ ne semble pas les prendre en compte. Comment identifier la cause de ce problème et actualiser les dépendances Maven ?

### Réponse de l'IA

L'IA m'a conseillé de recharger le projet Maven afin qu'IntelliJ prenne en compte les modifications apportées au fichier `pom.xml`, en utilisant l'option Maven → Reload project. La compilation Maven a ensuite réussi.

### Ce que vous avez appris

Modifier le `pom.xml` ne suffit pas toujours à synchroniser les dépendances dans IntelliJ. Le rechargement Maven permet d'actualiser la configuration du projet dans l'IDE.

## 2. Paramètres de déploiement Payara non accessibles

### Problème rencontré

Lors de la configuration de Payara dans IntelliJ, je ne retrouvais pas les champs permettant de configurer les ports HTTP et d'administration. Certains paramètres n'étaient pas visibles dans l'onglet Deployment, notamment le champ Application context.

### Raison de l'utilisation de l'IA

Identifier si l'absence de ces paramètres était due à une mauvaise configuration du projet ou à une particularité du plugin Payara.

### Prompt utilisé

> je n arrives pas a configurer payara , je n ai pas acces aux ports comme mentionne dans cette image

Puis, avec une capture de l'onglet Deployment :

> pourquoi je n ai pas acces aux parametres du deploiment dans Deployment , et comment verifier ou identifier la cause de ca

### Réponse de l'IA

L'IA m'a conseillé de vérifier la configuration de l'artifact dans File → Project Structure → Artifacts, notamment son type, son répertoire de sortie et la présence des dossiers `META-INF` et `WEB-INF`. Elle m'a expliqué que l'absence de certains champs ne signifiait pas nécessairement que la configuration était incorrecte et m'a proposé de lancer le serveur pour vérifier le déploiement.

### Ce que vous avez appris

Il faut distinguer les paramètres affichés dans IntelliJ de la configuration effective du domaine Payara. La vérification de l'artifact et le démarrage réel du serveur permettent de confirmer le fonctionnement du déploiement.

## 3. Problème de mémoire RAM lors du démarrage de Payara

### Problème rencontré

Lors du lancement de l'application dans IntelliJ, aucun message ne s'affichait dans la console Payara, alors que les paramètres de déploiement semblaient correctement configurés. Une notification Windows concernant la mémoire RAM apparaissait également.

### Raison de l'utilisation de l'IA

Identifier si le problème était lié à la configuration de Payara ou aux ressources disponibles sur la machine.

### Prompt utilisé

Reconstitution du prompt envoyé dans une autre conversation (texte original à vérifier) :

> Lors du lancement du run, quand tu vois dans la console Pyara, rien ne s'affiche. J'ai bien assuré la présence de mes paramètres de déploiement, mais la console n'affiche toujours rien. Et je vois cette notification ou bien message Windows qui s'affiche avec des infos sur la RAM de ma machine

### Réponse de l'IA

L'IA a indiqué que le problème pouvait être lié à une saturation de la mémoire RAM, notamment par des processus Oracle. Elle m'a conseillé de libérer de la mémoire en arrêtant les processus non nécessaires avant de relancer Payara. Après avoir essayé de libérer de la mémoire, j'ai pu accéder à l'application depuis le navigateur, où j'ai rencontré une erreur HTTP 500. La responsabilité exacte des processus Oracle n'a pas été confirmée indépendamment.

### Ce que vous avez appris

Un problème de démarrage peut venir des ressources système, et pas uniquement du code. Il est utile de vérifier la consommation de mémoire des processus avant de modifier la configuration du projet.

## 4. Erreur HTTP 500 lors de l'affichage de la page JSF

### Problème rencontré

Après le lancement de Payara, une erreur HTTP 500 empêchait l'affichage de la page `index.xhtml`.

### Raison de l'utilisation de l'IA

J'avais relu le contenu du fichier `index.xhtml`, mais je ne parvenais pas à identifier l'origine de l'erreur. Je ne voyais aucune erreur apparente dans la syntaxe ou dans la logique du code.

### Prompt utilisé

```text
j ai essaye de vider ma RAM , maintenant je suis devant un probleme au niveau de mon navigateur , je vois cette erreur :
HTTP Status 500 - Internal Server Error

Error Parsing /index.xhtml: Error Traced[line: 2]
La cible de l'instruction de traitement correspondant
à "[xX][mM][lL]" n'est pas autorisée.


comme mentionne dans la captures


je crois que le probleme vient maintenant du code de index.xhtml , mais je n arrive pas a bien l indentyifier , car j ai relu mon code et je n e vois aucune erreur de syntaxe ou de logique 


precise moi ce que je devais faire pour resoudre ce probleme
```

### Réponse de l'IA

L'IA m'a expliqué que la déclaration XML, lorsqu'elle est présente, doit se trouver au tout début du fichier, sans ligne vide, espace ou commentaire avant celle-ci. Elle m'a proposé de vérifier les premières lignes et de rechercher une éventuelle duplication de la déclaration XML. Elle m'a également donné une commande PowerShell pour afficher les premières lignes avec leurs numéros.

Après correction et redéploiement, la page JSF s'est affichée correctement. La correction a été enregistrée dans le commit `3ebd7ae` (une ligne supprimée).

### Ce que vous avez appris

Une simple ligne vide avant la déclaration XML peut empêcher l'analyse du fichier XHTML. Une compilation Maven réussie ne garantit pas que la page JSF est valide à l'exécution.

## 5. Rédaction du fichier IA.md

### Problème rencontré

À la fin du TP, je devais rédiger le fichier IA.md afin de documenter les différentes utilisations de l'intelligence artificielle pendant la réalisation du travail, tout en respectant la structure demandée par l'enseignant.

### Raison de l'utilisation de l'IA

J'ai sollicité l'IA pour organiser les échanges précédents, structurer les difficultés rencontrées et mettre en forme le fichier Markdown. Je souhaitais également ajouter une remarque concernant les problèmes d'accès aux ressources pédagogiques.

### Prompt utilisé

« en se basant sur tes interventions dans le travail d aujordhui , rediges moi un fichier markdown pour le module de Langchain4j (comme deja fait) , ce md sera nomme comme la derniere fois IA.md , ajoutes une section au debut concerenant ce que je t ai dit a propos des ressources pedagogiques »

### Réponse de l'IA

L'IA m'a proposé un fichier Markdown structuré selon les cinq rubriques demandées par l'enseignant pour chaque utilisation.

Elle a également ajouté une section introductive concernant les difficultés d'accès aux ressources pédagogiques et m'a aidé à organiser les problèmes techniques rencontrés, leurs causes et les solutions proposées.
