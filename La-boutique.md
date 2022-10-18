# Principe
La boutique est destinée à vendre des vêtements aux couleurs du club

## Gestion des articles
Accès : admin/Boutique - compte administrateur uniquement.<br><br>
![image](https://user-images.githubusercontent.com/54477272/196023543-dabf279b-957e-4263-b331-b462b02633e7.png)

### Ajouter et modifier un article
![image](https://user-images.githubusercontent.com/54477272/196023654-844480a2-559c-4df8-aa90-4201f09db37e.png)

### Supprimer un article
On fait une suppression logique, afin de conserver les liens avec les commandes.<br><br>
![image](https://user-images.githubusercontent.com/54477272/196023772-f6eb507f-a683-48e5-8cc0-eb6153e95bd1.png)

## Création de commande
Un adhérent connecté, peut depuis la boutique, ajouter des articles avec la quantité et la taille désirée au panier.<br><br>
![image](https://user-images.githubusercontent.com/54477272/196025327-58bd56fc-c2ef-45dc-9ad1-53eb01940582.png)<br><br>
Depuis son panier, il peut modifier la quantité d'un article, ou le supprimer, et valider la commande ou retourner à la boutique.<br><br>
![image](https://user-images.githubusercontent.com/54477272/196026038-41d7efe8-10ce-48c7-8a8a-5dfee2f11175.png)
<br><br>
Si l'adhérent possède un panier avec au moins un article, le bouton pour accéder à son panier est visible dans le menu.<br><br>
![image](https://user-images.githubusercontent.com/54477272/196026692-8c0bb825-7aa6-4347-940f-3f03216fa1f6.png)
<br><br>
L'adhérent peut retrouver l'historique des ses commandes en cours et validées par le menu "mes commandes".<br><br>
![image](https://user-images.githubusercontent.com/54477272/196026576-3b5aac78-4a9f-4297-b240-df250917e125.png)
<br><br>

🛈 **NOTE :** La validation de la commande déclenche un mail au club pour notifier une nouvelle commande.

<br><br>
Après validation, on affiche un détail de la commande des instructions pour transmettre la commande au club, et un bouton pour télécharger le bon de commande.<br><br>
![image](https://user-images.githubusercontent.com/54477272/196026776-4689fd6a-d1a0-4e1b-b844-e481a31eebcf.png)
<br><br>

🛈 **NOTE :** Les instructions afficher sur le détail de la commande et dans le pdf de bon de commande, sont modifiables par admin/paramétrage/paramètres/Messages/Message à afficher en pied de la confirmation de commande .


## Commande en cours
A chaque connexion, l'adhérent qui possède un panier non commandé, aura un rappel pour valider son panier.<br><br>
![image](https://user-images.githubusercontent.com/54477272/196024732-a5cc5fa0-2723-4c93-9e3c-12c1c9a5035a.png)<br><br>
🛈 **NOTE :** Le texte de la pop'up est modifiable par admin/paramètrage/paramètres/Messages/Message du pop'up pour la commande en cours

## Gestion des commandes
Accès : admin/Commandes - compte administrateur uniquement.<br>
La liste des commandes peut être filtrée par le statut.
Actions possibles : visualiser la commande, valider ou clôturer en fonction du statut de la commande, annuler.<br><br>
![image](https://user-images.githubusercontent.com/54477272/196024028-73202f59-37c6-47d0-9f19-1cdc99d1ec71.png)

### Statuts d'une commande
- En cours : l'adhérent a mis des articles dans son panier.
- Commandée : l'adhérent à valider son panier, et va remettre au club le bon de commande avec le règlement.
- Valider : le club est en possession du bon de commande avec le règlement et valide la commande.
- Clôturer : le club à remis les article à l'adhérent.
- Annuler : l’adhérent ou le club a annulé la commande.


