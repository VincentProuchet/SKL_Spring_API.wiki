Comment organizer les différentes saveur de templates ?
Le programmeur arrivant sur le projet doit trouver ce qu'il souhaite le plus rapidement possible ?
Le programmeur souhaitant participer doit facilement obtenir les informations sur les procédures ?

## Le Main
N'est pas une branche que vous devriez utiliser comme template 
Je compte y supprimer tout code, en faire une branche d’accueil sur le projet

## Quelle Branche prendre comme Template ?
les branches de template prête à "l'usage " (parce que il vous faudra toujours coder ce qui ne s'y trouve pas ) 
seront dans la sous-designation **T/**

## Ou fait-on les pull requests ?
Les développements se feront dans des branches séparés sous l'arborescence dev/nom de la branche 
les PR seront d'abord crées en pointant vers la branche qui à servit de base pour vos ajouts 
si vous êtes partit de dev/bare-minimum votre PR doit pointer vers dev/bare-minimum 
cela permettra d'avoir un diff de ce que vous ajoutez ou enlevez du code-source