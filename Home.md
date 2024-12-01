# Fabrique Abstraite & Visiteur

Bienvenue dans ce guide dédié à deux modèles de conception :  
- **Fabrique Abstraite** (modèle de création)  
- **Visiteur** (modèle comportemental)  

Nous examinerons chaque modèle individuellement avant de comprendre comment ils peuvent interagir dans des systèmes complexes.

---

## Fabrique Abstraite

La **Fabrique Abstraite** est un modèle de conception qui facilite la création d'objets tout en assurant leur inter-compatibilité.  
Elle est idéale pour générer des familles d'objets cohérents dans des systèmes modulaires et extensibles.

### **Objectifs**
- **Centraliser** la logique de création d’objets.  
- **Assurer la compatibilité** entre des objets liés.  
- **Simplifier les remplacements** : Permet de changer une famille d’objets par une autre sans modifier le code client.

### **Structure**
1. **Fabrique Abstraite** : Déclare une interface pour créer des familles d'objets.  (créeArme())
2. **Fabrique Concrète** : Implémente la création d’une famille d’objets spécifique.  (Médiéval)
3. **Produit Abstrait** : Définit des interfaces ou classes abstraites pour les objets créés.  (tirer())
4. **Produit Concret** : Fournit les implémentations spécifiques des objets.   (arc)

### **Exemple d’utilisation**
Dans un **jeu vidéo**, vous pourriez avoir plusieurs thèmes, comme :  
- **Médiéval** (chevaliers, arc)  
- **Futuriste** (robots, blaster)
  
//Produit Abstrait

    interface Character {

    void attack();

    }

    interface Weapon {

    void fire();

    }

//Produit Concret : Medieval

    class Knight implements Character {

    public void attack() { System.out.println("Le chevalier attaque avec un arc !"); }

    }

    class Bow implements Weapon {

    public void fire() { System.out.println("L'arc transperce l'ennemi !"); }

    }

//Produit Concret : Futuriste

    class Robot implements Character {

    public void attack() { System.out.println("Le robot attaque avec un blaster !"); }

    }

    class Blaster implements Weapon {

    public void fire() { System.out.println("Le blaster tire une rafale d'énergie !"); }

    }

// Fabrique abstraite

    interface AbstractFactory {

    Character createCharacter();

    Weapon createWeapon();

    }

// Fabrique concrète : Médiéval

    class MedievalFactory implements AbstractFactory {

    public Character createCharacter() { return new Knight(); }

    public Weapon createWeapon() { return new Bow(); }

    }

// Fabrique concrète : Futuriste

    class FuturisticFactory implements AbstractFactory {

    public Character createCharacter() { return new Robot(); }

    public Weapon createWeapon() { return new Blaster(); }

    }

    public class Game {

    public static void main(String[] args) {

        AbstractFactory factory = new MedievalFactory();

        Character hero = factory.createCharacter();

        Weapon weapon = factory.createWeapon();

        hero.attack();

        weapon.fire();
    }
    }

Avec une Fabrique Abstraite, vous pouvez créer des objets spécifiques à chaque thème sans modifier la logique principale. Changer le thème revient simplement à utiliser une Fabrique Concrète différente.

---

## Visiteur

Le modèle **Visiteur** permet de séparer les comportements des structures d'objets sur lesquelles ils opèrent.  
Il est particulièrement utile pour ajouter des fonctionnalités à une hiérarchie d’objets sans modifier leur code.

### **Objectifs**
- **Ajouter facilement de nouveaux comportements** à des classes existantes.  
- **Maintenir une séparation claire** entre données (les objets) et comportements.  
- **Éviter la surcharge des classes** en déplaçant les responsabilités dans des visiteurs.

### **Structure**
1. **Visiteur** : Déclare une interface pour des opérations applicables aux objets.  
2. **Visiteur Concret** : Implémente des comportements spécifiques.  
3. **Élément Abstrait** : Fournit une méthode `accept(visitor)` pour accepter un visiteur.  
4. **Élément Concret** : Implemente `accept(visitor)` et délègue les opérations au visiteur.

### **Exemple d’utilisation**
Dans une **application graphique**, un visiteur pourrait :  
- Calculer la surface des formes géométriques.  
- Exporter des données dans différents formats (PDF, SVG).  
- Générer des rendus visuels.  

Cela permet de garder les classes des formes simples tout en ajoutant des fonctionnalités sans modifier leur structure.

---

## Interactions entre Fabrique Abstraite et Visiteur

Ces deux modèles, combinés, offrent une grande flexibilité dans la conception de systèmes évolutifs.

### **Scénario d’utilisation**
Dans un jeu vidéo :  
1. La **Fabrique Abstraite** crée des objets thématiques (personnages et armes médiévaux ou futuristes).  
2. Le **Visiteur** applique des comportements variés à ces objets (calcul des dégâts, effets visuels, rapports).  

### **Avantages de la combinaison**
- **Découplage** entre la création des objets et leurs comportements.  
- **Extensibilité** : Ajouter un nouveau thème ou un nouveau comportement devient simple.  
- **Modularité** : Les deux modèles maintiennent une architecture propre et adaptable sur l'entièreté du projet.  

---

## Limites et tensions entre les deux modèles

Bien qu’ils soient complémentaires, certaines tensions peuvent survenir :

### **1. Couplage aux types concrets**
Le Visiteur repose souvent sur une connaissance fine des types concrets d'une hiérarchie, via la surcharge des méthodes `visit`.  
Cela peut contredire l’objectif de la Fabrique Abstraite, qui cherche à masquer ces types concrets.

### **2. Dépendance aux familles d'objets**
Une Fabrique Abstraite produit généralement des objets homogènes (appartenant à une même famille).  
Cependant, le Visiteur peut nécessiter des comportements qui s’étendent à des objets de plusieurs familles, compliquant leur intégration.

### **3. Rigidité dans l’extension**
Ajouter de nouveaux types d'objets à une famille (via la Fabrique Abstraite) implique de modifier le Visiteur pour inclure ces nouveaux types, créant une dépendance supplémentaire.

---

## Conclusion

Les modèles **Fabrique Abstraite** et **Visiteur** sont puissants lorsqu’ils sont utilisés ensemble pour concevoir des systèmes complexes.

- La **Fabrique Abstraite** centralise et standardise la création d’objets.  
- Le **Visiteur** ajoute des comportements extensibles sans modifier la structure des objets.  

**Cependant**, leur combinaison peut introduire des défis liés à :  
- La gestion des types concrets.  
- L’extension simultanée des familles d’objets et des comportements.  

Bien compris et maîtrisés, ces deux modèles renforcent la **modularité**, la **maintenabilité** et l’**extensibilité** de votre système, le rendant robuste face aux évolutions futures.
