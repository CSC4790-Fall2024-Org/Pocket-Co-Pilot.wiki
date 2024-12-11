# Pocket Co-Pilot Senior Project Report

## 1. Final Artifact Links

### 1.1 Final Abstract with Project Title and Team Member Names
[Project Abstract](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/abstract/Project%20Abstract%20Pocket%20Co-Pilot.pdf)

### 1.2 Final Poster
[Poster](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/poster/Pocket_CoPilot_FinalDraft.zip)

### 1.3 Lightning Talk
[Presentation](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/lightning-talk/Pocket%20Co-pilot%20Presentation%20(2).pptx)

### 1.4 Project Management
[Project Board](https://github.com/orgs/CSC4790-Fall2024-Org/projects/9)

### 1.5 Final Demo Video
[Demo Video](https://villanova-my.sharepoint.com/personal/koberm01_villanova_edu/_layouts/15/onedrive.aspx?e=5%3Ade948758f72e47ac9adf024532ee1508&sharingv2=true&fromShare=true&at=9&CT=1733945352234&OR=OWA%2DNT%2DMail&CID=57f2b237%2D4c96%2D3f4e%2D6e90%2D5bb3028de0f2&id=%2Fpersonal%2Fkoberm01%5Fvillanova%5Fedu%2FDocuments%2F2024%20Senior%20Projects%2F8%2DPocketCoPilot&FolderCTID=0x012000B70BE31F53831540A470AE4DBB616FA0&view=0)

## 2. Requirements

### 2.1 Key User Stories

| User Story | Status |
|-----------|--------|
| As a solo pilot, I need to receive accurate flight information so that I can make decisions about my flight | Met (Shallow trench) |
| As a solo pilot, I should be able to ask for information by speaking to the application so that I can focus on flying the plane and not typing | Met (Shallow trench) |
| As a pilot looking to land, I should be able to receive information such as runway length about a specified runway so that I can assess if this is somewhere I can land | Met |
| As a pilot with limited resources, I should be able to receive weather information about a specified airport so that I can make flight decisions based on weather | Met |
| As a pilot diverting to an unknown airport, I should be able to receive weather and traffic frequencies so I can send and receive communications regarding critical flight information | Met |
| As a pilot in an unknown area, I should be able to receive the field elevation of the airport so that I know what altitude to fly my pattern | Met |
| As a pilot, I should be able to identify the closest airport so that I can land in the case of an emergency | Deferred |
| As a novice pilot, I should be able to select a past command to improve efficiency so that I can focus on flying | Removed |
| As a user, I should be able to give my consent before the application uses my location data | Met |
| As a developer, I should be able to see the requests that come in from the users to assess the validity of data and look for ways to improve queries so that the application better suits its users | Met |
| As an Air Traffic Controller, I want pilots not to enter my airspace without the proper procedure so that I can control the airspace without rogue pilots | Removed |

### 2.2 Requirements Analysis
[Wireframe](https://github.com/CSC4790-Fall2024-Org/Pocket-Co-Pilot/wiki/Wireframe)

## 3. Scope Adjustments

Our initial scope planned to encompass talk-to-text, weather info, airport info, and closest airport. We initially also wished to build our own algorithm with a single API point. However, this became pretty daunting and we needed to simplify the query by establishing a speech framework for our user. This then required us to leverage multiple APIs depending on the request. This took a good amount of time and we were not able to implement the closest airport functionality but everything else was implemented.

## 4. Risks
[Risks and Mitigation](https://github.com/CSC4790-Fall2024-Org/Pocket-Co-Pilot/wiki/Risks-and-Mitigation)

## 5. Design

### 5.1 Design Narrative

The core of our application is the expo client, ngrok tunnel, and express server. These control the calls to the many APIs that were used. The expo client uses expo-av in order to record a raw audio file. This audio file is then tunneled using ngrok to the express server which gives it to Google Cloud API. This API transforms the raw audio file to a transcription which is then sent back to the server. The server routes the transcribed speech back to the expo client as well as parsing the string and determining which API it should be sent to. For the UNICOM, the server routes it to the Aviation API. For AWOS, airport length, and airport elevation, the server routes it to OpenAI. For the weather information, it is routed to the National Weather Service API. The response is then sent back to the expo client and it employs expo-speech to speak the response to the user.

### 5.2 Design Diagram(s)
[Design Diagram](https://github.com/CSC4790-Fall2024-Org/Pocket-Co-Pilot/wiki/Design-Diagram)

## 6. Implementation

### 6.1 Development Environment
[Tech Stack](https://github.com/CSC4790-Fall2024-Org/Pocket-Co-Pilot/wiki/Tech-Stack)

### 6.2 Implementation Challenges
We experienced several issues during implementation. We are heavily reliant on Expo Go which works on a Push model that only supports the most current version. During one of our sprints in release 3, Expo Go updated which broke our entire application. This required us to completely remake and reinitialize the application. There was also an issue with communication between our Expo Go client and our Express server. This required us to employ ngrok which tunneled to our local Express server. There was an issue discovering the exact audio type that was recorded on the local device. This was mitigated through extensive testing and outputting of the audio file recorded.

### 6.3 Code Samples
![image](https://github.com/user-attachments/assets/38fee7ba-3a66-49b7-8c6f-eabe08f2d71e)

This is the connection to the ngrok server.

![image](https://github.com/user-attachments/assets/ab42d25a-f9f6-4d67-925b-6cbc917784b5)

This determines the exact audio type in relation to the local device’s OS.


### 6.4 User Interface
![image](https://github.com/user-attachments/assets/85269c7d-59a3-4667-96fd-a2ae6867774d)
![image](https://github.com/user-attachments/assets/1ce73177-f572-4676-acb9-ee079f3d7405)
![IMG_4249](https://github.com/user-attachments/assets/bd130357-db7c-4057-987e-eefb31a3bc1c)



## 7. Testing

### 7.1 Test Scenarios
[Test Scenarios](https://github.com/CSC4790-Fall2024-Org/Pocket-Co-Pilot/wiki/Test-Scenarios)

### 7.2 Alpha Test Results
[Alpha Testers and Feedback](https://github.com/CSC4790-Fall2024-Org/Pocket-Co-Pilot/wiki/Alpha-Testers-and-Feedback)

### 7.3 Known Issues
[Known Defects](https://github.com/CSC4790-Fall2024-Org/Pocket-Co-Pilot/wiki/Known-defects)

## 8. Future Plans for the Project

I plan to continue the project and add more functionality to the application. Then I plan to release it to market as an app for Apple and Android. I would not permit future Senior project students to continue the project.

## 9. Project Retrospective

### 9.1 Reflection

Our project was able to accomplish the goal that it had set out to do. We effectively broke down the problem which made the sprints very manageable. Our first release was focused on getting the speech-to-text working which was the core of our application. It was also something that contained the most risk in terms of working. Completing this early in our iteration allowed us to exponentially increase the progress we made in the following releases because we had completed the hardest part first. The AI model APIs could be altered to see if they yield better results and the interpretation of the user's request could be improved to encompass a larger breadth of requests. We will carry forward the lesson of the ability to mitigate issues and stay determined to complete our intended task.

### 9.2 Curriculum

Platform-based computing and software engineering were very helpful for our senior project. Platform-based computing really helped with Expo Go and React applications. Software engineering helped with the project management aspect of our senior project. I would like to see a more in-depth Linux course as this is essential to industry and it is an area that is not really covered.

### 9.3 Advice

Time management is essential. It is extremely important to space out the project and not save it all for the last minute. Software is incredibly iterative and it takes time to work through serious problems that will definitely occur. These problems also sometimes take outside knowledge such as professors and TAs. Their knowledge is invaluable.