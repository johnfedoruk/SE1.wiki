# Birds
Birds are one of the core domain objects in the Animal Inventory Management System. A Bird object corresponds to a real bird in Dr. Debby Kelly's Comparative Cognition lab, and holds the attributes of that bird. The Bird object is generated any time the system is presenting or generating Birds. 

## Bird Code
Code for the Bird domain object can be found [here](https://github.com/johnfedoruk/SE1/blob/itr2/app/src/main/java/domainObjects/Bird.java).

## Bird Attributes: 
* **id**: This is the Primary Key for the bird and is its unique identifier. It corresponds to the ID located on the bird's ankle.
* **name**: Each bird has a unique name.
* **experiment**: The (String) name of the experiment which the bird is currently participating in.
* **birthDate**: Calendar data type. Stores the date the bird was born (or when the bird was captured, if date of birth is not known).
* **deathDate**: Calendar data type. Stores the date the bird died, if applicable.
* **sex**
* **history**: A collection of all of the MedicalHistory events from the bird's past.
* **status**: An indication of whether the bird is currently active in an experiment, or is awaiting placement and is available to participate in a new experiment. 