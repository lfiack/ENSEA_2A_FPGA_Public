## How to get a licence for Nios V
1. Aller sur [le site](https://licensing.intel.com/psg/s/) d'Intel pour créer votre licence 
![licence_intel_website](figures/licence_intel_website.png)

2. Créer un compte sur le site d'Intel avec le mail de l'école.

3. Une fois le compte créé, attendre quelques minutes que vous soyez bien enregistré dans le système de gestion de licence d'Intel, vous devriez recevoir un mail à cet effet.
![licence_mail_selfservice](figures/licence_mail_selfservice.png)

4. Se connecter, on est censé tomber sur cette page : 
    * Aller dans "Sign up for Evaluation or No-Cost Licenses"
    * Choisir la bonne licence de Nios ```Nios V/m Microcontroller FPGA IP```
    ![licence_nios_choice](figures/licence_nios_choice.png)

    * Dans la nouvelle page, choisir "create computer" et créer le nouvel ordinateur : 
        * pour le Primary Computer ID, il faut mettre celui renseigné dans ```Quartus > Tools > License Setup``` (adresse MAC du PC), il est trouvable tout en bas de la page de la rubrique ```Local system info```
    ![licence_create_computer](figures/licence_create_computer.png)

    * Valider la demande, vous recevrez le fichier de licence par mail
    ![licence_mail](figures/licence_mail.png)

5. Télécharger la licence sur l'ordinateur puis l'importer dans Quartus.  
![licence_quartus_licence](figures/licence_quartus_licence.png)

6. Redémarrer Quartus
7. Vous pouvez à présent programmer la carte avec votre Nios V