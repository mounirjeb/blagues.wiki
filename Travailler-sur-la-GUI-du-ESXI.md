3. Travailler sur la GUI du ESXI 

-Allez sur un navigateur et tapez un des deux URLs affichés sur l’écran de votre VM ESXI
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/4332472c-6acd-41dc-b33d-c64ba6acb293">
</details>

-indiquez `root`  comme nom d’utilisateur, ainsi que le mot de passe que vous avez défini lors de l’installation de ESXI, puis appuyez sur `connexion` :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/c0646ab9-0469-446a-920d-8994473356da">
</details>

-Ajouter une banque de données: 
     -appuyez sur `stockage` puis `nouvelle banque de données`
      <details>
      <summary>❓</summary>
      <br>
      <img src="https://github.com/mounirjeb/blagues/assets/114408499/d9a87104-718d-462d-a784-a5502dffc247">
      </details>
      -Créer une banque de données > suivant
       <details>
      <summary>❓</summary>
      <br>
      <img src="https://github.com/mounirjeb/blagues/assets/114408499/7665f175-8107-49c0-b879-ecd39d45956a">
      </details>
-donnez un nom à la banque de données (ex : BdD_ESXI_50GB) + suivant
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/60fd3c09-b4b1-4cd7-b867-b1dbd73f8a21">
</details>

-laissez les choix proposés (Utiliser tout l’espace disque et VMFS6) + suivant :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/9b9b09c5-41b9-4354-b4b5-e08444b65faf">
</details>

-Vous voyer le récapitulatif de votre configuration, appuyez sur `terminer`  et puis sur `oui`
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/20de93cf-97f3-4b55-b0b9-007a58e1cbd5">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/86e4fd6c-0ae2-4a6e-86b8-c5715875f4fe">
</details>
-3.allez ajouter l’ISO de centOS dans la banque de données :

-3.1 `stockage` > nom de la banque de données > `créer un répertoire` > donner un nom (ex : ISO) > `créer un répertoire` :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/35ac7409-8657-45e6-9ba8-d5ec6867b68c">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/864d284d-d9ef-4af6-8bd5-63cbfb936484">
</details>

-3.2 le dossier a bien été créé, cliquez sur ISO puis sur `télécharger` et indiquez l’emplacement de l’ISO téléchargé au début de ce tuto : 
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/6196c7c6-dc7c-4f38-881a-a538be481cbb">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/0fd1dd58-fba5-4a35-a67f-2fc5672e3228">
</details>
3.3 -	La manipulation est fait avec succès :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/1dac18ba-00a6-4420-aeda-3262ba1ae032">
</details>
4.-créer les machines virtuelles :

-cliquez sur `Créer/enregistrer une VM `
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/4aac3111-aa11-427c-9f5c-0d1e52a0d7ed">
</details>

-appuyez sur `Créer une machine virtuelle`  + suivant :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/dc90f64d-1455-482a-abc4-99c44334ce85">
</details>

-choisissez un nom à votre VM ex: centos7_client +  `Linux ` + (`CentOS 7(64bits)`) + `suivant` :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/43e4b396-fd6b-45a1-ab0a-e4393d357f60">
</details>

-sélectionnez la banque de données créée auparavant + suivant :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/5373f5fe-e8a6-4746-83c2-ec15282411da">
</details>

-Indiquez les configurations de la VM souhaitées ( ex :  1800Mo de RAM , 16Go de ROM)  et Choisissez dans `provisionnement du disque`  l’option ` A provisionnement dynamique`  :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/7a450e26-14dc-4abe-b714-afc6d6207b12">
</details>

-Dans  `lecteur de CD/DVD 1`  choisissez  `Fichier ISO banque de données`  puis  `parcourir`  pour indiquer l’emplacement de l’ISO téléchargé au début:
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/237d7075-15a2-4c60-9c24-46fe2264b8ac">
</details>

-  `ISO`  +   `CentOS-7-x86_64-Minimal-2009 (1).iso` +   `SELECTIONNER` 
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/1bb59c3a-2f5d-423d-b552-0c35f7128d07">
</details>

-Vous voyez maintenant le résumé des configurations choisies, si tout est correct cliquez sur  `Terminer` :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/f22df9f0-d922-4edd-abd9-51449f268244">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/5aff1cf4-c785-4c0a-8c60-63446afc5fdf">
</details>

**-faites la même chose pour créer la machine qui jouera le rôle de « serveur » et l’autre qui jouera le rôle du « routeur », les étapes seront les mêmes : la seule chose qui va changer c’est le nom de la VM( ex « centos7_serveur » et « centos7_routeur ».**

5.-configuration de la machine virtuelle :

5.1 - choisissez votre langue + « Poursuivre » +  « Démarrer l’installation
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/0ede54c4-a0ed-45de-8ffb-b414238e4d13">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/d3aa9efc-426c-40ca-baa2-618e32577451">

</details>

5.2 -Définissez si vous voulez un utilisateur et un mot de passe: 
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/5b38a253-8689-4064-8a38-2c4064c0a9b6">
</details>

5.3 définissez un mot de passe pour l’utilisateur « root » :
Ajoutez capture ici.

**-Faites la même chose pour la machine « serveur » et la machine « routeur ».**

6.création des ports groups
   -  `mise en réseau`  >  `Ajouter un groupe de ports`  :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/73e41032-8df9-4045-be41-86e08d01c962">
</details>

-Donnez un nom à ce port group (ex : port-group-10) , un ID du VLAN(ex :10) et  vswitch-0 comme commutateur virtuel ) + « Ajouter ».
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/ef5d82c7-9797-4865-abd7-0eb3a487f53f">
</details>

**-Faites la même chose pour le deuxième port group ( le nom va changer : ex : port-group-10 et l’ID du VLAN aussi (ex : 20)).**
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/1440c481-5126-4cf3-a63f-c855ee8b87a2">
</details>

-changez les paramètres pour que la machine serveur soit sur le « port-group-20 » et que la machine « client » soit sur le « port-group-10 » :
-machines virtuelles > centos7_client > modifier :
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/210ff8b8-ecf6-4f65-9dfe-1cc98e734206">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/328f8441-7695-4fe4-9cc9-46417676bea6">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/77e0ce12-8ad1-42c6-848d-bcb82c24ec7c">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/63f6953a-3540-4c6f-bf03-65bfeaebde67">
</details>

-ajouter sur la machine routeur un adaptateur réseau : (machines virtuelles > centos7_routeur> modifier  > ajouter un adaptateur réseau >  + associer l’adaptateur réseau 1 au port-group-10 et l’adaptateur réseau2 au port-group-20 >enregistrer
<details>
<summary>❓</summary>
<br>
<img src="https://github.com/mounirjeb/blagues/assets/114408499/8cf9afc6-db93-41db-b900-00a1544d9370">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/3ff867dc-90a9-4772-aaea-661b6ce8ed87">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/20cd6eb3-8b8e-4e75-8d1a-128bc5280271">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/8ef86b20-1bdf-4ea2-862e-c908ffdf5c58">
<img src="https://github.com/mounirjeb/blagues/assets/114408499/93d41d63-99e7-49bd-a01e-e0b33f55919b">

</details>




