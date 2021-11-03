# edge-ml: end-to-end embedded machine learning

Welcome to the _edge-ml_ wiki. Here you can find all the information you need to get started with your first project using _edge-ml_ today.

_edge-ml_ helps developers build models faster and more robustly with an open-source toolchain for embedded machine learning. With a few simple steps _edge-ml_ lets you record data, label samples, train models and deploy validated embedded machine learning directly on the edge. _edge-ml_ requires minimal initilization and supports upload in real-time as well as in bulk from the edge. Models are generated using AutoML therefore requiring minimal user configuration. The models are optimized for resource-constrained embedded chips based on hardware-aware neural network training.

If you are using _edge-ml_ and would like to cite it in your research please use:
```
@misc{edge-ml, 
  title={edge-ml.org - End-To-End Embedded Machine Learning}, 
  url={edge-ml.org}, 
  author={Tobias Röddiger and Tobias King and Philipp Lepold and Jennifer Münk 
                          and Shanshan Du and Till Riedel and Michael Beigl}
}
```

## Overview
This wiki page gives you a quick intro into edge-ml.
- **[Before you start](#Before-you-start)**
    - [How is edge-ml organized?](#How-is-edge-ml-organized)
    - [Register](#Register)
- **[Installation Guide](#Installation-Guide)**
    - [Prerequisites](#Prerequisites)
    - [Starting edge-ml](#Starting-edge-ml)
    - [Troubleshooting](#Troubleshooting)
- **[Creating your first edge-ml model](#Creating-your-first-edge-ml-model)**
  - [Create project](#Create-project)
  - [Connect device](#Connect-device)
  - [Record datasets](#Record-datasets)
  - [Add Labels](#Add-Labels)
  - [Train edge-ml model](#Train-edge-ml-model)
  - [Deploy and use](#Deploy-and-use)
- **[How to contribute](#How-to-contribute)**
  - [Submit an issue](#Submit-an-issue-or-feature)
  - [Join the development](#Join-the-development)
- **[Advanced](#Advanced)**
  - [Projects](#Projects)
    - [Settings]()
    - [Adding team members]()
    - [Enable Device API]()
  - [Datasets]()
    - [CSV Upload / Download]()
    - [Arduino, Android, node.js Libraries]()
  - Account
    - [Settings]()
    - [2-Factor-Authentication]()

## Before you start
### How is edge-ml organized?
### Registration

## Installation Guide
### Prerequisites
* docker, nodejs (> v10) and npm must be installed. It is recommended to have nodemon installed as well.
* Windows does not support the nodejs debug options. You must run edge-ml on Windows Subsystem for Linux or WSL 2.
* We discourage the use of Windows. It is supported, but it can be tricky to get everything to work, especially if you use the Windows Subsystem for Linux or WSL 2 alongside with Docker Desktop for Windows.

### Installation
* do `git clone --recurse-submodules https://github.com/edge-ml/edge-ml.git`
* make sure docker (desktop) is running
* cd into the edge-ml folder and compose & start the mongo database with `docker-compose up -d mongo`
* cd into ./authentication and do npm install
* cd into ./backend and do npm install
* cd into ./frontend and do npm install

### Starting edge-ml
(if you don't want automatic server refreshs when you modify the code, you can substitute "nodemon" with "node")

* make sure docker (desktop) is running, do `docker-compose up -d mongo` to start the database
* cd into ./authentication and do nodemon server.js 
* cd into ./backend and do nodemon server.js 
* cd into ./frontend and do npm start (or yarn start)

The order is important, the authentication part and the backend need to run before the frontend is started.
You should now get a message similar to this one: 

`Something is already running on port 3000. Probably:`
  `/path/to/nodejs server.js (pid 8753)`
  `in /path/to/edge-ml/backend`

`Would you like to run the app on another port instead? (Y/n)`

* type Y and hit enter. A browser window should open. If not, open one yourself with URL localhost:3001

Every time you run edge-ml, you need to go through these steps again. You can put these commands in a bash script for convenience.
 
Now you should be good to go. Any change in the source code will automatically refresh the server and frontend when nodemon is used.
If you use Visual Studio Code, debugging React code is easy, click [here](https://code.visualstudio.com/docs/nodejs/reactjs-tutorial#_debugging-react) for a guide.


### Troubleshooting
* Windows does not support the nodejs debug options. You must run edge-ml on Windows Subsystem for Linux or WSL 2.
* if you use Windows Subsystem for Linux or WSL 2 and cannot access localhost:3001, try http://127.0.0.1:3001 instead of localhost, or restart the Subsystem and try again.


## Creating your first edge-ml model
### Create project
### Connect device
Out of the box, edge-ml currently supports connecting to the following Arduinos:
- [Nicla Sense ME]() (directly from your browser over BLE)
- [ESP32]() (over WiFi using the dedicated edge-ml Arduino library)

edge-ml also supports [Android]() and [node.js]().

In this tutorial, we will focus on the Nicla Sense ME which already has sensors pre-installed and requires minimal setup.
Please first install the BLE library from Bosch on your Nicla Sense ME board by following the steps listed [here]().

Then, navigate to the project that you have created earlier on edge-ml. 
Within in your project navigate to the tab "Devices" which will give you the possibility to connect to a new device using Bluetooth Low Energy by clicking the "Scan" button. Once your device is found, select it from the list of devices and click "Connect".
The device then shows up in your list of connected devices with the possibility to enable different sensors and set their respective sampling rates. 
You can now activate the sensors that you would like to record by selecting them from the list shown on your screen.
In this example, we will activate the accelerometer and gyroscope sampling at 50 Hz.

_Please note_: If edge-ml tells you that WebBLE is not available, follow the instructions to activate the experimental feature in your browser. Currently, WebBLE is **only available** on Chrome, Chrome Android, and Microsoft Edge. 
Also, make sure that your computer supports Bluetooth Low Energy.
Otherwise, connecting to the Nicla Sense ME will not be possible. 

### Record dataset
Now that you have connected to your device and configured the sensors according to your requirements, the next step is to record the first dataset.
To do so, click the "Record" button next to your connected device. You will start see data coming in which will be automatically pushed to the edge-ml cloud. Once you click "Stop", edge-ml will redirect you to the dataset you have just recorded. If you want to record another dataset, just go back to your device and click "Record" again.

In this example, we collect two datasets. The first dataset containes multiple repetitions of a 'Shake' gesture. The second dataset contains multiple repetitions of a 'Bump' gesture. We leave small breaks between the gesture repetitions to classify 'No Gesture' later.

### Add labels
Now that you have collected your training data, you have to add labels to it so that they can be processed in the model training generation step later. Please navigate to "Labelings" in the top navigation bar in your project. Then click "+ Add Labeling Set" to add a new set of labels. You can now enter the name of the labeling set (e.g., in our case "Gesture Labels"). Then click on "+ Add Label" to add your desired labels. In our example scenario we are adding the labels based on the data we recorded earlier by adding 'Shake', 'Bump', and 'No Gesture'. The colors for the labels are generate automatically for you and you can easily change them by entering a different color HEX code.

### Train edge-ml model
_Release pending._

### Deploy and use
_Coming soon._


## How to contribute
edge-ml is open-source and we love to see others contribute. Our dedicated team of researchers and developers constantly works on making edge-ml the best end-to-end embedded machine learning framework for everyone.

### Submit an issue or feature
Did you experience a bug? 🐛 Do you have a feature request? Please [join the discussion](https://github.com/edge-ml/edge-ml/discussions) and make yourself heard.

### Join the development


## Advanced
### Projects
#### Settings
#### Adding team members
#### Enable Device API

### Datasets
#### CSV Upload / Download
##### Upload
##### Download

#### Arduino, Android, node.js Libraries
Please follow the readmes of the repositories to learn how to use our Arduino, Android and node.js libraries:
- [Arduino](https://github.com/edge-ml/arduino/blob/master/README.md)
- [Android](https://github.com/edge-ml/android)
- [node.js](https://github.com/edge-ml/node)


### Account
#### Settings
#### 2-Factor-Authentication