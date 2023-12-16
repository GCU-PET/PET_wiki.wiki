Welcome to the PET wiki!

# Instroduction
PET stands for Pet Emotion Tracking,  
a service that uses a camera to assess the emotional state of a user's pets and provides information about it to the user.

# Motivation 
In recent years, with the increase in single-person households in Korea, pet adoptions have also been on the rise.     
And there is a growing interest in the emotions and well-being of companion animals.   
   
<img src="https://github.com/GCU-PET/PET_wiki/assets/127282538/d7836bd6-b811-4bcd-b290-1b33c85b827a.png" width="40%" height="40%">
<img src="https://github.com/GCU-PET/PET_wiki/assets/127282538/81444066-c74e-4f52-92d4-f9e213800f7a.png" width="40%" height="40%">
   
However, among the general population, there are not many individuals who can accurately understand the behavior and psychology of companion animals.   
As a result, people often install home cameras to check on their pets' well-being when they are not at home.    
However, simply installing a home camera does not necessarily lead to a quick recognition of any issues with the pet.   
    
Our team have decided to focus on analyzing the behavior of companion animals.    
We aim to develop a system that analyzes abnormal behaviors or emotions in pets and provides this information to pet owners through a mobile app.

   
# Overall Structure
The overall structure is as follows :    
The camera transmits video information to the server, where the footage is analyzed to initially detect the presence of the companion animal.      
Subsequently, the system classifies the observed behavior, compares it with previously analyzed data, and transmits the categorized status to the user through a mobile application.    
In case of abnormal behavior, the system sends a notification to alert the user.
   
Our team use 어쩌구 저쩌구 

## YOLOv8 & Flask


## Server

## Android APP
