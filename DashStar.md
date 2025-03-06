# Introduction
DashStar is a testbed UAS platform intended to prove out a concept as a loitering LoRa node.

[Mestastic](https://meshtastic.org/docs/introduction/) is an open-source communication protocol leveraging Long-Range (LoRa) radio technology. It is a well-supported project intended to enable off-grid communication over long-distance mesh networks. There are a variety of DIY and commercial radio products available for a variety of static and mobile implementations. The ability to configure and operate nodes directly using bluetooth from the iOS or Android mobile apps makes the barrier to entry extremely low.

Meshtastic hardware boasts a wide range of customizability, including native support for ATAK and CalTopo--a central capability of pyx-SAR.

## Concept of Operations
The concept for this platform is for an operator to rapidly deploy a man-portable long-endurance fixed-wing aircraft equipped with a Meshtastic radio. The aircraft can be flown from a GCS running complimentary pyx-SAR tools. Below is a description of a hypothetical search and rescue scenario.

1. Callout is issued for a missing person in a wooded, hilly area
2. Operator is deployed, hiking to ICP located in a clearing on a forest service road. The GCS and aircraft are carried on the individual's back.
3. IC initializes a local CalTopo map server
4. Operator connects GCS and ground "anchor" node to provide situational awareness to IC and forward all node data to the map server
5. Operator pre-programs a basic, high-altitude circular orbit within VLOS of IC and toward the direction of initial search
6. Operator hand launches aircraft and climbs over canopy and inserts UAV into autonomous orbit
7. Search team members begin hasty search carrying mobile Meshtastic nodes (e.g. T-1000e)
8. GCS receives realtime updates of UAS position as well as search crew and overlays them onto the map
9. Text messages can be relayed back and forth from IC and search team members using the Meshtastic mobile app
10. Search team members can text subject's location or any other waypoints back to IC
11. Operator can move UAS to different locations as needed for maintaining connectivity, allowing IC to maintain situational awareness

## Current Configuration
The initial iteration of this concept (dubbed DashStar after the EDM hit song) is a small flying-wing configuration. The intention was to see how small of a package the system could fit in.

Airframe
- Sonic Modell "Baby AR Wing Pro"

Avionics
- Holybro Pixhawk 6C Mini
- uBlox M9N GNSS

C2
- mR24-30 mLRS 2.4GHz receiver
- mR24-30-TX transmitter module onboard EdgeTX Taranis QX7

RF Payload
- Wisblock RAK19003 base board with RAK4631 core (915MHz)


