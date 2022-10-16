# Principe
La boutique est destinée à vendre des vêtements aux couleurs du club

## Gestion des articles
Accès : admin/Boutique - compte administrateur uniquement.<br>
![image](https://user-images.githubusercontent.com/54477272/196023543-dabf279b-957e-4263-b331-b462b02633e7.png)

### Ajouter et modifier un article
![image](https://user-images.githubusercontent.com/54477272/196023654-844480a2-559c-4df8-aa90-4201f09db37e.png)

### Supprimer un article
On fait une suppression logique, afin de conserver les liens avec les commandes.<br>
![image](https://user-images.githubusercontent.com/54477272/196023772-f6eb507f-a683-48e5-8cc0-eb6153e95bd1.png)

## Création de commande
Un adhérent connecté, peut depuis la boutique, ajouter des articles avec la quantité et la taille désirée au panier.<br>
![image](https://user-images.githubusercontent.com/54477272/196025327-58bd56fc-c2ef-45dc-9ad1-53eb01940582.png)



## Commande en cours
A chaque connexion, l'adhérent qui possède un panier non commandé, aura un rappel pour valider son panier.
![image](https://user-images.githubusercontent.com/54477272/196024732-a5cc5fa0-2723-4c93-9e3c-12c1c9a5035a.png)
**Note** Le texte de la pop'up est modifiable par admin/paramètrage/paramètres/pop'up/Message du pop'up pour la commande en cours

## Gestion des commandes
Accès : admin/Commandes - compte administrateur uniquement.<br>
La liste des commandes peut être filtrée par le statut.
Actions possibles : visualiser la commande, valider ou clôturer en fonction du statut de la commande, annuler.
![image](https://user-images.githubusercontent.com/54477272/196024028-73202f59-37c6-47d0-9f19-1cdc99d1ec71.png)

### Statuts d'une commande
- En cours : l'adhérent a mis des articles dans son panier.
- Commandée : l'adhérent à valider son panier, et va remettre au club le bon de commande avec le règlement.
- Valider : le club est en possession du bon de commande avec le règlement et valide la commande.
- Clôturer : le club à remis les article à l'adhérent.
- Annuler : l’adhérent ou le club a annulé la commande.


