This project seeks to augment the Search and Rescue (SAR) community with integrating low-cost autonomous systems into the incident response system. This is achieved by developing software tools and hardware to integrate existing and future small Uncrewed Aircraft Systems (sUAS) into SAR mission planning applications.

One commonly used application is [CalTopo](https://caltopo.com/about/) (formerly SARTopo). This tool is currently being utilized by the [Huntsville Cave Rescue Unit (HCRU)](https://www.hcru.org), among other first responders. HCRU is a member of the [Alabama Association of Rescue Squads (AARS)](https://alars.org) which has already taken strides to incorporate UAS into search operations.


![](https://training.caltopo.com/user/pages/firstresponse/02.basics/01.sarobj/display01a.png)

CalTopo is an interactive web, desktop, and mobile application that contains powerful Geographic Information System (GIS) data and an extensive collection of interactive SAR tools. One important feature is its ability to update resources' location in real time using its [Live Tracking](https://training.caltopo.com/all_users/team-accounts/team-tracking) function. This allows both the [Incident Command Post (ICP)](https://www.fema.gov/emergency-managers/nims) and all users to see resource locations and live tracks if active.

## Problem Statement
Some limitations of CalTopo have been identified as operations in backcountry environments compound layers of difficulty. These barriers must be overcome to more efficiently and safely incorporate UAS into SAR operations that use this tool.

### Connectivity/Communication
Live Tracking is an extremely valuable feature for SAR operations, however it assumes that all agents have an internet connection. The ability of mobile resources to broadcast their location back to the CalTopo IC map is completely dependent on a reliable LTE network with sufficient bandwidth to send location updates.

Additionally, mobile UHF/VHF radios have very limited range once ground radios encounter obstruction from terrain and/or signals are attenuated by foliage. Beyond short range line-of-sight, these mobile radios are largely useless on their own without a repeater.

### UAS flight data integration
Most UAS (whether open-source, commercial, or industrial grade) possess robust flight planning tools and command-and-control systems. The protocols and accessibility of UAS position information and flight plans can vary widely, and none are natively supported by CalTopo. Realtime overlays of UAS or their flight paths cannot natively be displayed. Currently UAS operations must be handled manually through direct communication between Remote Pilots and the IC (or airboss, if available).

### Airspace management
CalTopo currently features an aircraft overlay that pulls aircraft state data from online databases such as [FlightAware](https://www.flightaware.com/). This is supplied by a network of [ADS-B](https://en.m.wikipedia.org/wiki/Automatic_Dependent_Surveillance%E2%80%93Broadcast) receivers, but access to the data relies entirely on an internet connection. 

SAR operations often utilize manned aircraft (such as helicopters) to provide aerial surveillance and sometimes radio communications. These aircraft can be costly to operate and ingress/egress times can delay operations. UAS are also often used for surveillance, almost exclusively by manually flying. There is not currently a reliable means of using manned aircraft and UAS safely within the same airspace. If they are used simultaneously, they must be deconflicted manually using altitude offsets and direct coordination between crew members.

As mentioned previously, CalTopo does not have a methodology for incorporating UAS air traffic, even from its own team. The FAA currently requires most UAS in national airspace to broadcast their location in a similar manor to ADS-B using a system called [RemoteID](https://www.faa.gov/uas/getting_started/remote_id) but it has not yet been incorporated into CalTopo.

## The Solution
pyx-SAR seeks to address these limitations by exploring a few different development pathways. Each pathway seeks to develop low-cost solutions to the identified issues. There is a fair amount of overlap which can hopefully be combined to become a versatile "Drone as First Responder" (DFR) model.

**Connectivity**
* Determine if UAV's can carry LTE/WiFi extenders capable of providing WAN or LAN connectivity between IC and mobile ground units
* Determine if UAV's can carry a UHF/VHF repeater capable of propagating voice signals on pre-existing frequency channels
* Explore the functionality of CalTopo offline maps and LAN map workflow

**UAS Integration**
* Design an open-source platform optimized for modular payloads, autonomous backcountry flight operations, and potentially surveillance
* Develop software and/or a workflow to integrate existing commercial UAS (e.g. DJI, Autel, etc.) into CalTopo to allow live position and/or flight plan display

**Airpace Management**
* Determine if a UAV could carry a mobile ADS-B receiver and send hyperlocal air traffic data to IC using CalTopo
* Determine if RemoteID is a feasible method of detecting UAS and sending UAS traffic information to IC using CalTopo

### Why is it called pyx-SAR?
The name pyx-SAR is a sort of portmanteau, combining a mashup of "Python" (the language I started with) and "Pixhawk" (a ubiquitous open-source flight controller system) plus "SAR", a common acronym for Search and Rescue.

### Concept of Operation - Example Scenario
A missing person's Last Known Position (LKP) is in an area of steep terrain. The IC creates a [CalTopo map](https://training.caltopo.com/all_users/share/permissions) and denotes the LKP, along with a search area. The IC deploys a hasty search team to investigate the LKP and that team broadcasts their location using Live Tracking. Since communication is spotty across the terrain, a UAV is launched from the ICP and autonomously loiters above the terrain. The UAV then provides broadband internet and/or UHF radio communication to the search team. IC monitors the UAS with the air traffic overlay and may retask the UAV to move along with the search team until the victim is found. 


