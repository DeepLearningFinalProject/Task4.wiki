##The  purpose  of  this  question  is  to  learn  about  text  generation.  Use New  York  Times Comments and Headlinesto train a text generation language model which can be used to generate News Headlines.
## a.Pass a sample headline or word to the model and predict the generated headline.

## Code:
## Importing the packages:
![](https://user-images.githubusercontent.com/66696754/88884324-f673c480-d1fb-11ea-9f66-f99c78b08cea.png)
## From the tensor flow import set_seed.
![](https://user-images.githubusercontent.com/66696754/88884327-f83d8800-d1fb-11ea-89fc-46da473659c4.png)
## Loading the dataset.
![](https://user-images.githubusercontent.com/66696754/88884328-f83d8800-d1fb-11ea-8897-ad4865af0180.png)
## Dataset preparation & cleaning-Removal of punctuations and lower casing all the words.
![](https://user-images.githubusercontent.com/66696754/88884330-f83d8800-d1fb-11ea-802c-10176de96cbf.png)
## Generating Sequence of N-gram Tokens and tokenizing the data. Converting the data to sequence of tokens.
![](https://user-images.githubusercontent.com/66696754/88884332-f8d61e80-d1fb-11ea-9f17-3524e01f2e93.png)
## Padding the Sequences and obtain Variables: Predictors and Target and creating the model.
![](https://user-images.githubusercontent.com/66696754/88884333-f8d61e80-d1fb-11ea-95b3-b59e09eb6780.png)
## Printing the model summary.
![](https://user-images.githubusercontent.com/66696754/88884334-f8d61e80-d1fb-11ea-936a-4e2672555079.png)
## Fitting the model.
![](https://user-images.githubusercontent.com/66696754/88884336-f96eb500-d1fb-11ea-98e2-87fc32ae8567.png)
## Generating and printing the text.
![](https://user-images.githubusercontent.com/66696754/88884337-f96eb500-d1fb-11ea-8fda-fbaec0c99464.png)

