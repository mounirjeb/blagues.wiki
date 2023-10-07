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