This project seeks to augment the Search and Rescue (SAR) community with integrating low-cost autonomous systems into the incident response system. This is achieved by developing software tools to integrate Pixhawk-based robotic systems into SAR mapping programs.

One commonly used application is [CalTopo](https://caltopo.com/about/) (formerly SARTopo). This tool is currently being utilized by the [Huntsville Cave Rescue Unit (HCRU)](https://www.hcru.org), among other first responders. 


![](https://training.caltopo.com/user/pages/firstresponse/02.basics/01.sarobj/display01a.png)

CalTopo is an interactive web, desktop, and mobile application that contains powerful GIS data and an extensive collection of interactive SAR tools. One important feature is its ability to update resources' location in real time using its [Live Tracking](https://training.caltopo.com/all_users/team-accounts/team-tracking) function. This allows both the [Incident Command Post (ICP)](https://www.fema.gov/emergency-managers/nims) and all users to see resource locations and live tracks if active.

## Phase 1
The first phase of this project leverages CalTopo's Live Tracking feature to broadcast the location of small Unmanned Aircraft Systems (sUAS) that operate using [Arducopter](https://ardupilot.org/copter/) and/or [PX4](https://docs.px4.io/main/en/) flight controllers. This will support a variety of custom SAR platforms such as visible/thermal camera UAS, package delivery UAS, radio repeater UAS, and possibly even ground-based vehicles. These remotely operated and/or autonomous systems would appear on CalTopo so the IC can appropriately task robotic assets and ground teams can monitor their location.

### Concept of Operation - Example Scenario
A missing person's Last Known Position (LKP) is in an area of steep terrain. The IC creates a [CalTopo map](https://training.caltopo.com/all_users/share/permissions) and denotes the LKP, along with a search area. The IC deploys a hasty search team to investigate the LKP and that team broadcasts their location using Live Tracking. Since communication is spotty across the terrain, a UAV is launched from the ICP and autonomously loiters above the terrain. The UAV then provides broadband internet or UHF radio communication to the search team. IC monitors [air traffic](https://training.caltopo.com/all_users/overlays/overlay-desc#aircraft) and may retask the UAV to move along with the search team until the victim is found. 

## Phase 2
DJI support?

