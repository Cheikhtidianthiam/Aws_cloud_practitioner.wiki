Création du groupe cible et de l'équilibreur de charge
1.	Dans la console EC2, accédez aux groupes cibles, présents dans le panneau de gauche sous Équilibrage de charge.
2.	Cliquez sur le bouton Créer un groupe cible.
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/82242b25-dda6-48ac-9e65-cd0688bbebd7)

3.	Pour l'étape 1 : spécifier les détails du groupe
•	Sous Configurations de base,
•	Choisissez un groupe cible : Choisir des instances
•	Nom du groupe cible : saisissez  MyTargetGroup
•	Conservez tous les paramètres par défaut.
•	Faites défiler jusqu'à la fin de la page et cliquez sur le bouton Suivant.
4.	Pour l'étape 2, enregistrer les cibles
•	Sélectionnez les deux instances et cliquez sur le bouton Inclure comme en attente ci-dessous.
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/dfe3c486-b404-498d-89d9-86276c1c97d3)

•	Les instances seront présentes dans la partie Review Targets, avec un état de santé en attente.
•	Cliquez sur le bouton Créer un groupe cible.
 
       5.  Le groupe cible est maintenant créé.
     6. Dans la console EC2, accédez à Équilibreurs de charge dans le panneau de gauche.
     7. Cliquez sur le bouton Créer un équilibreur de charge en haut à gauche pour créer un nouvel équilibreur de charge pour nos serveurs Web.
     8. Sélectionnez le type d'équilibreur de charge : sous l'équilibreur de charge d'application, cliquez sur le bouton Créer.
     9. Pour créer un équilibreur de charge d'application, configurez l'équilibreur de charge comme ci-dessous
•	Pour la section Configuration de base,
•	Nom : Entrez  MyLoadBalancer
•	Schéma : Sélectionnez l'accès Internet
•	Type d'adresse IP : Choisissez IPv4
•	Pour la section Cartographie du réseau :
•	VPC : sélectionner par défaut
•	Mappages : Sélectionnez toutes les zones de disponibilité présentes
•	Pour la section Groupes de sécurité,
•	Sélectionnez le  groupe de sécurité MyEC2Server_SG dans la liste déroulante et supprimez le groupe de sécurité par défaut.
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/376d779d-4e62-41b0-bd35-b8cc5cb8db1e)

 
•	Pour la section Écouteurs et routage,
•	L'écouteur est déjà présent avec le protocole HTTP et le port 80.
•	Sélectionnez le groupe cible MyTargetGroup  pour l’option Action par défaut transférée vers.
 
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/118175c2-ee77-489e-95e4-5bee2ea2ebb3)

    10. Conservez les balises par défaut et cliquez sur le bouton Créer un équilibreur de charge. 
    11. Vous avez créé avec succès l'équilibreur de charge d'application. Cliquez sur le bouton Afficher les équilibreurs de charge.
    12. Attendez 2 à 3 minutes pour que l'équilibreur de charge devienne actif.
Tâche 6 : Test de l'Elastic Load Balancer
1.	Cliquez sur Groupes cibles dans la section du menu de gauche.
2.	Sélectionnez MyTargetGroup et accédez à l'onglet Cibles ci-dessous.
3.	Attendez que la colonne d'état des instances passe à saine (cela signifie que les deux serveurs Web ont réussi le contrôle de santé ELB)
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/db296465-f6a4-47d4-b8d2-03ee57e4f77d)

4.	Ensuite, accédez aux équilibreurs de charge et notez que l'état de l'ELB est actif. 
5.	Copiez le nom DNS de l'ELB et saisissez l'adresse dans le navigateur.
•	Exemple DNS : MyLoadBalancer-913911171.us-east-1.elb.amazonaws.com
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/5ff53217-86da-499c-87b2-e3ffed370543)

    6. Vous devriez voir le contenu de la page index.html du serveur Web 1 ou du serveur Web 2.
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/c4ceafa3-5772-43d2-ae9f-a4f5bfbbdeae)

    7. Actualisez maintenant la page plusieurs fois. Vous remarquerez que les pages d'index changent à chaque actualisation.
•	Remarque : L'ELB divise également le trafic entrant vers les deux serveurs selon une méthode Round Robin.
 
    8. Pour tester, si ELB fonctionne correctement, 
•	Dans le menu de gauche, faites défiler vers le haut et revenez à la page Instances.
•	Sélectionnez MyEC2Server1, cliquez sur Instance State et cliquez sur Stop instance pour arrêter l'instance EC2.
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/95ec3f47-1e66-42a7-a290-7b8f241838ab)

 
•	Une fois MyEC2Server1  arrêté, accédez à Groupes cibles. Sélectionnez le MyTargetGroup, cliquez sur les cibles.
•	Il dira que l'instance arrêtée MyEC2Server1  n'est pas utilisée.
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/2c98bae3-e493-412b-8fd9-40bc7c45f68d)

 
•	Actualisez l'URL du nom de domaine ELB dans le navigateur et notez que la page Web HTML reste visible. L'ELB restitue uniquement la page HTML à partir de l'  instance MyEC2Server2.
 
![image](https://github.com/Cheikhtidianthiam/Aws_cloud_practitioner/assets/88273623/3769d7f9-2e35-4346-90ad-311bdeed855e)

 

