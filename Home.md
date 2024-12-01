# Fabrique Abstraite & Visiteur

Bienvenue sur le wiki présentant deux modèles de conception :  
- **Fabrique Abstraite** (modèle de création)  
- **Visiteur** (modèle comportemental)  

Nous allons explorer ces deux modèles individuellement, puis examiner leurs interactions.

---

## Fabrique Abstraite

La **Fabrique Abstraite** est un modèle de conception qui permet de standardiser la création d'objets et de garantir leur inter-compatibilité.  
Elle est particulièrement utile pour créer des familles d'objets cohérents tout en rendant le système modulaire et extensible.  

### Objectifs  
- Centraliser la logique de création d’objets.  
- Garantir la compatibilité entre des objets liés.  
- Permettre de remplacer facilement une famille d’objets par une autre sans modifier le code client.  

### Structure  
1. **Fabrique Abstraite** : Définit une interface pour créer des familles d'objets.  
2. **Fabrique Concrète** : Implémente la création d’une famille d'objets spécifique.  
3. **Produit Abstrait** : Définit les interfaces ou classes abstraites pour les objets produits.  
4. **Produit Concret** : Implémente les objets spécifiques.

### Exemple d’utilisation  
Un jeu vidéo peut inclure plusieurs thèmes, comme **médiéval** ou **futuriste**, chacun nécessitant des objets liés (personnages et armes).  
Grâce à la Fabrique Abstraite, on peut facilement changer le thème du jeu sans modifier la logique principale, en utilisant des fabriques spécifiques à chaque thème.

---

## Visiteur

Le modèle **Visiteur** est un modèle comportemental permettant de séparer les algorithmes de la structure des objets sur lesquels ils opèrent.  
Il est particulièrement utile lorsque vous souhaitez ajouter de nouveaux comportements à une hiérarchie d’objets sans modifier leur implémentation.

### Objectifs  
- Ajouter facilement de nouveaux comportements à des classes existantes.  
- Éviter de modifier les classes des objets ou de les surcharger avec de multiples responsabilités.  
- Maintenir une séparation claire entre les données (les objets) et les comportements.  

### Structure  
1. **Visiteur** : Définit une interface pour les opérations applicables aux objets.  
2. **Visiteur Concret** : Implémente les comportements spécifiques.  
3. **Élément Abstrait** : Définit une méthode `accept(visitor)` permettant d’accepter un visiteur.  
4. **Élément Concret** : Implémente la méthode `accept(visitor)` et délègue l’opération au visiteur.

### Exemple d’utilisation  
Dans une application graphique, un visiteur peut être utilisé pour calculer la surface des formes géométriques, générer des rendus ou exporter les données vers différents formats.  
Cela permet de maintenir les classes des formes simples tout en ajoutant facilement de nouveaux comportements.

---

## Interactions entre Fabrique Abstraite et Visiteur

Lorsque les deux modèles sont combinés, ils permettent une flexibilité accrue dans la création et l’évolution des systèmes complexes.  

### Scénario d’utilisation  
Dans un jeu vidéo :  
1. La **Fabrique Abstraite** est utilisée pour créer les objets spécifiques à un thème (par exemple, personnages et armes médiévaux ou futuristes).  
2. Le **Visiteur** est utilisé pour appliquer des comportements variés à ces objets (par exemple, calculer des points de dégâts, générer des rapports ou appliquer des effets visuels).

### Avantages de la combinaison  
- **Découplage complet** entre la création des objets et leurs comportements.  
- Possibilité d’ajouter de nouveaux thèmes (Fabrique Concrète) ou de nouveaux comportements (Visiteurs) sans modifier le code existant.  
- Maintien d’une architecture propre et modulaire.  

---

## Conclusion

Les modèles **Fabrique Abstraite** et **Visiteur** se complètent parfaitement dans des systèmes complexes.  

- La **Fabrique Abstraite** centralise et standardise la création d’objets liés, garantissant leur compatibilité.  
- Le **Visiteur** permet d’ajouter des comportements extensibles aux objets sans modifier leur structure.  

Ensemble, ces modèles renforcent la **modularité**, la **maintenabilité** et l’**extensibilité** du système, rendant le code plus robuste face aux changements et évolutions futures.

### **Cependant**, 
il demeure certains point de tension entre les deux :

- Couplage aux types concrets :

Le modèle Visiteur repose souvent sur une connaissance détaillée des types concrets dans une hiérarchie (grâce à la surcharge des méthodes visit). Cela va à l'encontre de l'idée centrale de Fabrique Abstraite, qui cherche à éviter de révéler les types concrets et à travailler uniquement avec des interfaces ou des abstractions.

- Dépendance aux familles d'objets :

Une Fabrique Abstraite est généralement conçue pour produire des objets qui partagent des caractéristiques ou appartiennent à une famille homogène. Mais le modèle Visiteur peut nécessiter des comportements qui traversent plusieurs familles ou catégories d'objets, rendant difficile l'intégration des deux modèles.

- Rigidité dans l'extension :

Si vous ajoutez de nouveaux types d'objets à la famille produite par la Fabrique Abstraite, vous devrez probablement aussi modifier le Visiteur pour gérer ces nouveaux types. Cela crée une dépendance supplémentaire et peut introduire de la complexité
