GEM-STEP consists of a suite of tools running on multiple devices. Running GEM-STEP requires setting up each of these systems.

* The main simulation runs on a **server**. The screen of the server is usually projected to a large screen at the front of the room.
  * The server can load and run any number of simulations saved in **projects**
* Agents in the simulation can be controlled by external **inputs**, including:
  * [pozyx](https://www.pozyx.io/) ultrawide band location technology
  * [OpenPTrack](http://openptrack.org/) people tracking technology
  * A Character Controller web application running on another computer, tablet, or phone
* The simulation can be programmed in GEMSCRIPT directly on the server, or via a web application running on another computer.

---

## I. Server

Setting up the server involves installing the developer tools, loading the repository, and defining various local settings.

### A. First Time Installation

If you have not installed the development tools required to run the project, you'll have to do this once.

1. Set up the development environment by [Installing Development Tools](Developer/Install-Development-Tools)
2. Set up the tracking systems
   1. (Optional: Set up [Pozyx Tracking](Tracking/Pozyx-Enterprise-Setup))
   1. (Optional: Set up [PTrack Tracking](Tracking/BenPTrack))
3. Set up local environment
   1. Read the [Settings Overview](Developer/Settings-Overview)
   2. [Set up Local Settings](Developer/Setup-Local-Settings)
   3. [Set up Local Assets](/Developer/Setup-Local-Assets)
   4. Set up/calibrate locale -- tracking boundaries for specific pozyx/ptrack installation locations
4. (Optional: Set up [webcam](https://gitlab.com/stepsys/gem-step/gsgo/-/merge_requests/276 "Feature: WebCam"))

### B. Daily Operation

After the development tools have been set up and initialized, you can start up the simulation daily with these instructions.

1. [Daily Startup](Developer/Daily) -- A more detailed description of the daily operations.

Quick Reference:
```
npm run bootstrap  # only for first run or package rebuild
npm run build      # only for server-side rebuild
npm run gem        # daily startup
```

## II. Curriculum Development

GEM-STEP projects are designed for students to manipulate.  To support that, you'll want to:

1. Set up example [projects](Developer/Project-Files-Overview) for students to explore and modify.
2. Set up basic [project templates](Developer/Project-Files-Overview#project-templates) that students can use to create their own projects.


## III. Client Machines

GEM-STEP is designed to support many people interacting with the simulation simultaneously.  In addition to the people and object tracking offered by Pozyx and PTrack, you can use almost any device on the local network that has a modern browser to interact with the system.  Chrome is the recommended browser.

* A desktop computer
* A laptop computer
* A tablet (Android or iOS)
* A smart phone (Android or iOS)
* A ChromeBook

Generally all you need to do is open a browser and point it at the IP address the server is broadcasting from (it is listed on the Main window).

There are three different applications that you can start:

1. A **Character Controller** application that can be used to control one of the characters during a simulation run.
2. A **Script Editor** application to edit one of the GEMSCRIPT that is defining one of the character types.
3. A **Viewer** application that can display another simulation screen (e.g. if you want to add a secondary projection on another wall or floor)
