## NeurallNet
A project from NIU math 445 to implement and apply a Neural Network on a Dataset.
Implemented a simple neural network to apply on a email database to see if a given email is spam or not spam based on word frequencies and Capitalization patterns.
Also applied a Random Forest classification model to compare accuracy between the models. 
Dataset:\
Hopkins, M., Reeber, E., Forman, G., & Suermondt, J. (1999). Spambase [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C53G6X.

### Results
Neural Network produced a ~94% accuracy, and Random Forest Produced ~95% accuracy.\

By partitioning the dataset further with a validation set help me tweak the model to fix any fitting problems. From the results, I believe Random Forest performed better since it was a more simple model that work better with the continuous features from the dataset. Additionally, it is noted that the dataset itself did not require any cleaning, and if the neural network was given HTML embedded of the email or more information, if could have perform more similarly to the Random Forest model. 
