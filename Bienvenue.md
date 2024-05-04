# Bienvenue 

## principe du projet 

 Le Squelette d'APÏ Spring utilisant uniquement du Spring security pour la sécurité 
 C'est un Template, une base que vous devrez modifier et étendre.
 C'est aussi un outils censé nous épargner de refaire les projets Spring d'une page blanche 
Avec différentes saveurs pour différents usage.

## Branch organization 
la question c'est comment organizer les différentes saveur de templates ?
pour que le programmeur arrivant sur le projet trouve ce qu'il souhaite le plus rapidement possible ?
pour que le programmeur souhaitant participer puisse avoir les meilleures informations sur la procédures ?

- ### Le Main
    la main n'est pas une branche que vous devriez utiliser comme template
    cette branche devrais voir tout code disparaître
    pour devenir une branche d’accueil sur le projet

- ### Quelle Branche prendre comme Template ?
    les branches de template prête à "l'usage " (parce que il vous faudra toujours coder ce qui ne s'y trouve pas )
    seront dans la sous-designation T/

- ### Ou fait-on les pull request ?
    ça reste encore à déterminer
    mais les développements se feront dans des branches séparés sous  l'arboresence dev/nom de la branche
    je dois faire des tests de ce qui est possible de ce qui ne l'est pas avec Github et le système des PR
    donc pour le moment les PR peuvent être d'abord crées en pointant vers la branche qui à servit de base pour vos ajouts
    si vous être partit de dev/bare-minimum votre PR doit pointer vers dev/bare-minimum
    cela permettra d'avoir un diff de ce que vous ajoutez ou enlevez du code-source
