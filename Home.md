Welcome to the Semantic-Parsing-of-picture-descriptions wiki!

<div style="float:right;"><img src="https://user-images.githubusercontent.com/36165516/107762120-cf5e8980-6d2c-11eb-97d8-30ea3c3ea5a5.jpg" alt="Logo" height="180" align="right"></img></div>

# Instructions

## Welcome to SHAPELURN!
In this interactive language learning game, you will teach the computer a language of your choice (see below for restrictions for the current Prototype version).<br>
You will see pictures displaying simple geometric forms of different colours and shapes. Your task is to describe a part of the picture and the computer has to guess which of the objects of the picture you describe. However, at the beginning the computer doesn't know any words of your language (or any language at all). Therefore, you have to teach it your language by providing feedback such that the computer can learn from you. <br>
Your goal for this game is that the computer becomes better and better in guessing the correct answer during the progress of the game. 

## Start
When starting the game (gui_simple.py) you will be asked to enter a name for your session and the programm will then create a new folder with your chosen name in the source code directory. In this folder the result data from your game will be stored.<br>
After the chosing the name for your result folder the basic instructions will be presented to you and you can start the actual game with the first picture. 

## Describe a Picture
You will always see one picture at a time and enter your description in the field below the picture. <br>
Please describe the picture in only one sentence and don't use negation. <br>
In the first level, please describe the picture by referencing only one of the shown objects. <br>
In Level 2 you can start describing more objects at a time but please restrict the sentences to the same short sentence structures. <br>
From Level 3 on you can use increase the length and complexity of yourd description and describe blocks e.g. based on their relation to each other, common shape or common colour, numbers of blocks. The number of shown objects will increase with the levels. <br>
**Note:** How sure the model is about certain rules after the first two levels depends on the specific pictures and descriptions in the first two levels. Therefore, it is possible that longer sentences in level 3 still lead to a long parsing time at the beginning. 

Example sentences for the Prototype:
* *There is a blue rectangle*
* *There is a triangle*
* *There are two green blocks*
* *There is a trianlge over a yellow circle*

Our model is also able to parse conjunction and disjunction on the sentence level. However, descriptions such as those below will lead to longer parsing times in the game:<br>
* *There is a yellow square and there is a blue rectangle*
* *There is a red circle or there are two green forms*

**Note:** the grammar of the prototype is limited to English syntax. Deviating from the English sentence structures will result in errors. The prototype also works with German sentences if you restrict the descriptions to sentences with the same structure as in English, e.g. *Es gibt ein blaues Dreieck* or *Da ist ein Kreis*. 

## Providing Feedback
After klicking Enter the computer will guess which object(s) you described and mark them with a black frame. If the guessed blocks match your description give the computer positive feedback by klicking on the "Yes" button. If it guessed wronlgy, choose the "No" button and the computer will make another guess until making the right one. <br>
In the case that you accidentally entered a sentence that does not describe the picture you can use the SKIP button to go on with a new picture instead. 

**Note:** it is possible that your description matches more blocks then the ones you intended to describe. For example, if your description is *There is a red triangle and a yellow circle* and the picture displays two red triangles and two yellow circles. If the computer then marks all red triangles and all yellow circles you should accept this guess as correct because it matches your description. 

## How to Judge Correctness of Guesses: Examples

Correct guess for *There is a blue circle over a yellow circle*

![a blue circle over a yellow circle](https://user-images.githubusercontent.com/36165516/107777901-b90ff800-6d43-11eb-8580-a4b048fa829d.png)

Correct guess for *There is a blue circle over one yellow circle*

![a blue circle over one yellow circle](https://user-images.githubusercontent.com/36165516/107777902-b9a88e80-6d43-11eb-8c38-c05180de04ba.png)

Correct guess for *There is a blue circle over two yellow circles*

![a blue circle over two yellow circles](https://user-images.githubusercontent.com/36165516/107777903-b9a88e80-6d43-11eb-9cf8-292774a368e5.png)
