Welcome to the generaNarrative wiki!


L'idée est de faire une série animée entièrement en IA.
Partir sur un concept entre Spongebob sur youtube, mélangé au système d'agents dans un village (https://betterprogramming.pub/implement-generative-agent-with-local-llm-guidance-and-langchain-full-features-fa57655f3de1) pour faire une vraie évolution dans le temps.

Les graphismes seraient fait en mode anime, possiblement en se basant sur du contenu et des controlnet pour avoir qqch de consistant et qui peut montrer plein de scènes sans avoir trop de bug de génération.

Il faudra plusieurs parties:

Générateur d'histoire:
On créer une structure pour les différents éléments comme des personnages qui ont des caractéristiques (sexe, travail, ...) et ils peuvent évoluer via des appels API fait par GPT. Il faudrait mieux y réfléchir, mais on pourrait faire:

Lieus / scenes : nom, description, personnages (et leur rôle comme habitant, travailleur, etc),  images, scenes 3d, APIs, ... 
Ca définit les templates de lieu a utiliser pour les graphismes de la scene, ce qui se passera dans la scene et les personnages qui en font partie. GPT se charge, avec la scène sélectionnée (soit par IA soit pas du statique?), de générer un scénario de scene intéressant et utilisant les élément a disposition (et qui sont à jour).
Il peut y avoir des changement, comme qqun qui se fait virer et trouve un job dans un autre batiment, voir même des gens qui ont un enfant, ...

Personnages : nom, images (bases sur lesquels se baser via controlnet), voix, description, API (pour changement de job et autres)



Au fil du temps, je pourrais ajouter des scenes, APIs et autres ou même contrôler l'histoire en ajoutant du contenu spécifique (conseiller une scene à faire en recommandant ça lorsqu'on génère une scène d'un lieu, personnage ou autre) et créer des personnages par ex. 


On pourrait même avoir un site ou on pourrait voter des nouveaux personnages ou autre, ou même se baser sur le subreddit pour ça.

Ultimement, on pourrait même avoir un GPT qui regarde automatiquement le subreddittout les X jours et regarde les top posts pour tenter de changer l'histoire, créer des personnages, faire se passer les ship, etc. Les weebs adoreraient.



Générateur d'images: