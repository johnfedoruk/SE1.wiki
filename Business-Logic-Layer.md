This layer holds all the business logic for the project   

### Current State     

Right now it mostly holds classes that extend android activities but we may want to change that so it only holds logic or utilities used by multiple classes.

### App Functionalities
Here is a list of the currently permissible actions for the Animal Inventory Management System:
* [Add Birds](https://github.com/johnfedoruk/SE1/wiki/Birds#activities-pertaining-to-birds)
* [Add Experiments](https://github.com/johnfedoruk/SE1/wiki/Experiments#activities-pertaining-to-experiments)
* Add [Medical History Event](https://github.com/johnfedoruk/SE1/wiki/Medical-History) for a bird
* [Search Birds](https://github.com/johnfedoruk/SE1/wiki/Birds#activities-pertaining-to-birds)
* [Search Experiments](https://github.com/johnfedoruk/SE1/wiki/Experiments#activities-pertaining-to-experiments)
* [View Birds](https://github.com/johnfedoruk/SE1/wiki/Birds#activities-pertaining-to-birds)
* [View Experiments](https://github.com/johnfedoruk/SE1/wiki/Experiments#activities-pertaining-to-experiments)
* [Edit Birds](https://github.com/johnfedoruk/SE1/wiki/Birds#activities-pertaining-to-birds)
* [Edit Experiments](https://github.com/johnfedoruk/SE1/wiki/Experiments#activities-pertaining-to-experiments)

### When Adding Functionality

Keep reusability in mind and if something is going to be needed by another class it should probably be broken off into its own utility.