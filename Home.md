Here are some notes of the project


## Assumption
Text classification can be complicated when multi-class multi-label situation happens, so this project assume all lables are mutually exclusive, which means one text input only has one label.

## Text Preprocess
Besides HTML decoding, following text cleaning steps are perfromed
* converting all letters to lower case
* removing remove punctuation and bad characters
* removing stopwords

For document-term matrix, one to three grams are inlcuded. 

## Model Selection
Since performance is not the most important goal in the project, the model with the highest accuracy in the local test is chosen. In my test, Logistic Regression outperforms Multinomial Naive Bayes and Linear Support Vector Machine.

## Evaluation Method 
F1 score and Average Accuracy are used for evaluation  

## Thoughts
I had fun learning Flask and building the simple solution for the project!  

 