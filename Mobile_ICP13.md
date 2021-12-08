# Welcome to ICP 13 Wiki!

## Details of the Group: 
### Mobile ICP 13 :
<br>ICP Group number : 23 
<br>Name : Lakshmi Manjusha Namburi
<br>Email : mnb2v@umsystem.edu

### Partner Details : 
<br>Partner Name : Shravya Sri Kanchi
<br>Partner Email : skff4@umsystem.edu
<br>Partner's Repository : https://github.com/shravyakanchi/Assignment_1/wiki/Mobile_Icp_6

## Given Task :  For this ICP we have been asked to do the following: 
* Create a Medical Assistant Application in the following steps.
1. Use the layout given in the second use case speech to text.
2. As soon as the app opens, it should say hello.
3. Then the user clicks on the mic button to say hello.
4. Once the user said hello, the app should speak, "what is your name?"
5. Then the user clicks on the mic button to say, "My name is"+<your name>
6. Extract the name of the user and then save it as editor level.
7. Also, show the name on the screen 
8. When the user asks the following questions, appropriate answers should be given:
> * I am not feeling well. What should I do? - I can understand. Please tell your symptoms in short.
> * Thank you, my Medical Assistant - Thank you too + <user name>+ Take care.
> * What time is it? - The time is +<current time>
> * What medicines should I take? - I think you have a fever. Please take this medicine.


### Description about the "Medical Assistant"  Task: 
* For this task, I have used the source code given in speech-to-text use case and made the appropriate changes for the "Medical Assistant" Application. It contains all the the functionalities that are given in the task description. The on InIt function displays hello, whenever the app is loaded, whereas the start voice input displays the google Speech-to-text prompt and starts recognizing the voice.

### The below screen shots are the code snippets for Medical Assistant Application:
#### The below are the code snippets for main activity:
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP13/Screenshots/activity_xml.PNG)
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP13/Screenshots/Maincode_1.PNG)
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP13/Screenshots/Maincode_2.PNG)
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP13/Screenshots/Maincode_3.PNG)

#### The below are the code snippets for Manifest file:
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP13/Screenshots/androidmanifest.PNG)

## Description of how the "Medical assistant" Application works:
* Initially the user opens the application and the hello message is displayed.
* Later the User clicks on the tap to speak icon at the bottom and says "Hello" and the application asks for the name of the user.
* Once the user prompts his/her name then the user can specify that he/she is not feeling well then the assistant asks for symptoms and suggests the required.

### Below are the screenshots of the results for the Mobile application: 
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP13/Screenshots/Error.PNG)
![](https://github.com/ManjushaNamburi/ICP1/blob/main/ICP13/Screenshots/Mobiledevice.PNG)
