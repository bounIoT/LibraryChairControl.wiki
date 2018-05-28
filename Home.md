
# Description of the project

### Problem

Students can not easily find an available chair or table in the library especially in the final weeks.Although the libraries includes many useful books, sources and papers, the libraries is used by students to studying, researching, and spending time alone.However, the capacity of the library may not be sufficient for these kinds of activities.
As a result, the libraries is not used in an efficient way.

### Solution

Using two LDR sensors -which are connected to Arduino Uno- one is for environment and the other is for seat, sending the data to cloud(Thingspeak) via ESP8266 Wi-Fi module and collecting data from the cloud via an Android application that determines a threshold for availability of the seat according to the value comes from the environment and shows whether the seat is available or not. Also, administration can decide a specific time (1,3,5,10 min etc.) to give permission to student for breaks. When students in a break, seat is in a "pending" state. When break time is finished, it becomes "available".

# Team Members

### Ahmet Ozan Tatlısu
I am senior computer engineering student at Bogazici University, I am going to start working as full stack developper at TechSign and will graduate in December hopefully :) I have knowledge about almost all popular programming languages like Java, Python, C/C++ , Android and JavaScript.
* E-mail : ahmetozan789@gmail.com / ozan.tatlisu@boun.edu.tr
* [Linkedin](https://www.linkedin.com/in/ahmet-ozan-tatlısu-635773139/)  

### Zeki Tel

* Hello everyone, I'm Zeki TEL. I am studying Computer Engineering at Boğaziçi University.
 I am interested in Football, Basketball and other team sports. Also, I like playing computer games.
 I have worked on Python, Java, C/C++, and MATLAB
* E-mail : zeki.tel34@gmail.com / zeki.tel @boun.edu.tr
* [Linkedin](https://www.linkedin.com/in/zeki-tel-bb4325b7/)
* [Facebook](https://www.facebook.com/sfsdfasf)


### Mustafa Şişik

# Repository Structure 
### Please put the codes under the following folders. 
* Node: Code for embedded processing and connectivity
* Cloud: Code for cloud
* UI: Code for user interface(s)
* Figures
   * Screenshot(s) of UI 
   * Hardware Images used in project
   * Any necessary figure that makes your project clear
* Others: Please specify

## Please write all necessary comments on your codes. If you have used an open source code, please give the link only with special thanks to the code owner.

### Hardware setup
[[https://github.com/bounIoT/LibraryChairControl/blob/master/Figures/HardwareSetup.jpg|alt=octocat]]

Components and boards that you use. Specify board-component connections by writing pin-to-pin connections. Experienced students may prefer drawing schematics.

### Flow of data 
Draw flow of data in your **implementation**. At each node, specify the name of the code that processes the input data and produces the output. Note that the code name, input data name, output name must be consistent with the names at the Code part.

### Development Environment
In this part, describe your development environment. Mainly,
* Development Operating System such as ubuntu 16.04.1
* Development tools(nodeJs, react, node-RED etc., mongoDB) with exact version such as node-RED v0.17
* System Configurations for each file existing in Repository
