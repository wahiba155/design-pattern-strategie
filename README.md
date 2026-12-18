# Design Pattern Strategy – Java

Ce projet présente une implémentation du **patron de conception Strategy** en Java. Il permet de choisir une stratégie pendant l'exécution du programme, puis de déléguer l'opération à l'implémentation sélectionnée.

Le projet met également en pratique le **chargement dynamique des classes avec la réflexion Java** et la réutilisation des instances grâce à une `Map`.

## Sommaire

- [Objectif du projet](#objectif-du-projet)
- [Principe du pattern Strategy](#principe-du-pattern-strategy)
- [Organisation du projet](#organisation-du-projet)
- [Rôle des classes](#rôle-des-classes)
- [Sélection dynamique et mise en cache](#sélection-dynamique-et-mise-en-cache)
- [Technologies et prérequis](#technologies-et-prérequis)
- [Lancer le projet](#lancer-le-projet)
- [Exemple de test](#exemple-de-test)
- [Ajouter une stratégie](#ajouter-une-stratégie)

---

## Objectif du projet

L'objectif est de montrer comment plusieurs comportements peuvent être définis séparément et sélectionnés à la demande, sans devoir modifier le fonctionnement du contexte à chaque changement de stratégie.

L'utilisateur saisit le numéro d'une stratégie dans la console. Le programme charge la classe correspondante, l'utilise, puis conserve son instance afin de pouvoir la réutiliser lors d'une prochaine sélection.

## Principe du pattern Strategy

Le pattern **Strategy** est un patron comportemental qui consiste à :

1. définir une interface commune pour plusieurs algorithmes ou comportements ;
2. créer une classe concrète pour chaque comportement ;
3. confier l'exécution au contexte, qui utilise l'interface sans dépendre directement d'une classe concrète ;
4. pouvoir remplacer le comportement utilisé par le contexte pendant l'exécution.

Dans ce projet, `Strategy` représente le contrat commun, tandis que `Context` exécute la stratégie qui lui est fournie.

## Organisation du projet

```text
design-pattern-strategie/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── org/
                └── moussaoui/
                    ├── Strategy.java
                    ├── DefaultStratImp.java
                    ├── StratImp1.java
                    ├── StratImp2.java
                    ├── Context.java
                    └── Main.java
```

## Rôle des classes

| Classe | Responsabilité |
|---|---|
| `Strategy` | Interface qui définit l'opération commune `OperationStrategy()`. |
| `DefaultStratImp` | Implémentation par défaut de l'interface `Strategy`. |
| `StratImp1` | Première stratégie concrète. |
| `StratImp2` | Deuxième stratégie concrète. |
| `Context` | Contient la stratégie courante et lui délègue l'exécution. |
| `Main` | Gère la saisie utilisateur, le chargement dynamique et le cache des stratégies. |

### Relations entre les classes

- `StratImp1`, `StratImp2` et `DefaultStratImp` implémentent `Strategy`.
- `Context` possède une référence vers une `Strategy`.
- `Main` choisit l'implémentation à utiliser et la transmet à `Context` avec `setStrategy()`.

## Sélection dynamique et mise en cache

La classe `Main` utilise une `HashMap<String, Strategy>` pour conserver les stratégies déjà créées.

Le fonctionnement est le suivant :

1. Le programme demande à l'utilisateur de saisir un numéro.
2. Il vérifie si la stratégie correspondante existe déjà dans la `Map`.
3. Si elle existe, l'instance conservée est réutilisée.
4. Sinon, la classe est chargée par réflexion avec `Class.forName(...)`, puis une nouvelle instance est créée et ajoutée à la `Map`.
5. La stratégie est transmise au contexte, qui exécute son opération.

Le nom de classe est construit à partir du numéro saisi :

```java
Class.forName("org.moussaoui.StratImp" + str)
    .getConstructor()
    .newInstance();
```

Par exemple, la saisie `2` permet de charger `org.moussaoui.StratImp2`.

### Schéma du fonctionnement

```mermaid
flowchart TD
    A["Saisie du numéro"] --> B{"Stratégie déjà en cache ?"}
    B -- Oui --> E["Réutiliser l'instance"]
    B -- Non --> C["Charger la classe par réflexion"]
    C --> D["Créer l'instance et l'ajouter à la Map"]
    D --> F["Transmettre la stratégie au Context"]
    E --> F
    F --> G["Exécuter effectuerOperation()"]
    G --> A
```

## Technologies et prérequis

- **Java 21**
- **Maven** pour la configuration du projet
- Un IDE Java, par exemple IntelliJ IDEA, ou un terminal avec le JDK et Maven installés

Le projet utilise les propriétés Maven `maven.compiler.source` et `maven.compiler.target` configurées sur la version `21`.

## Lancer le projet

Depuis la racine du projet :

```bash
mvn clean compile
```

Lancer ensuite la classe `org.moussaoui.Main` depuis l'IDE, ou depuis le terminal après compilation :

```bash
java -cp target/classes org.moussaoui.Main
```

Le programme attend ensuite un numéro de stratégie dans la console.

> Le programme utilise une boucle interactive continue. Pour arrêter l'exécution, interrompez le processus depuis l'IDE ou le terminal (`Ctrl+C`).

## Exemple de test

Voici une capture d'une exécution réalisée dans IntelliJ IDEA. Les saisies sont `2`, `2`, puis `1`.

![Capture de l'exécution du programme montrant la sélection des stratégies et leur réutilisation](assets/execution-test.png)

### Analyse du résultat

- À la première saisie de `2`, une nouvelle instance de `StratImp2` est créée et exécutée.
- À la deuxième saisie de `2`, le message de création ne réapparaît pas : l'instance est récupérée depuis la `Map`.
- À la saisie de `1`, une nouvelle instance de `StratImp1` est créée.

Ce test permet donc de constater que le programme ne crée pas une nouvelle instance à chaque sélection : il réutilise les stratégies déjà présentes dans le cache.

## Ajouter une stratégie

Pour ajouter une nouvelle stratégie, par exemple la stratégie numéro `3` :

1. Créer une classe `StratImp3` dans le package `org.moussaoui`.
2. Lui faire implémenter l'interface `Strategy`.
3. Implémenter la méthode `OperationStrategy()`.
4. Recompiler et relancer le programme, puis saisir `3`.

Exemple :

```java
package org.moussaoui;

public class StratImp3 implements Strategy {
    @Override
    public void OperationStrategy() {
        System.out.println("STRATEGY 3");
    }
}
```

Le nom `StratImp3` respecte la convention utilisée par le chargement dynamique. Avec cette convention, `Main` peut retrouver la nouvelle classe sans devoir modifier le mécanisme de sélection.

---

## Auteur

**Wahiba Moussaoui**

- GitHub : [wahiba155](https://github.com/wahiba155)
- Dépôt du projet : [design-pattern-strategie](https://github.com/wahiba155/design-pattern-strategie)
