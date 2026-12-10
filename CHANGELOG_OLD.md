# Older changes
### 1.22.8 (2026-04-20)
* (BenAhrdt) implements first commands and states of lawn mower

### 1.22.7 (2026-04-16)
* (BenAhrdt) add more device_class entries to assign roles

### 1.22.6 (2026-04-10)
* (BenAhrdt) bugfix cover endposition open

### 1.22.5 (2026-04-10)
* (BenAhrdt) bugfix displaying buttons in dM cards

### 1.22.4 (2026-04-10)
* (BenAhrdt) bugfix lock entity in dM card

### 1.22.3 (2026-04-10)
* (BenAhrdt) add first Test for states of configed devices shown in device Manager cards

### 1.22.2 (2026-04-07)
* (BenAhrdt) remove readOnly flag from jsonEditor

### 1.22.1 (2026-04-02)
* (BenAhrdt) add more roles to toIob devices

### 1.22.0 (2026-04-01)
* (BenAhrdt) new Design in device Manager Cards

### 1.21.31 (2026-04-01)
* (BenAhrdt) Display more Infos and colors in Cards

### 1.21.30 (2026-04-01)
* (BenAhrdt) bugfix warn logging

### 1.21.29 (2026-04-01)
* (BenAhrdt) check native

### 1.21.28 (2026-04-01)
* (BenAhrdt) add enum query to air quality

### 1.21.27 (2026-04-01)
* (BenAhrdt) bugfix airqulity

### 1.21.26 (2026-04-01)
* (BenAhrdt) add airquilty for toIob devices
* (BenAhrdt) add functionality off native card

### 1.21.25 (2026-04-01)
* (BenAhrdt) add prelabel to some roles for card

### 1.21.24 (2026-04-01)
* (BenAhrdt) Merge cardRoles at startup in default
* (BenAhrdt) add some roles to cardRoles
* (BenAhrdt) add some roles to toIob generation

### 1.21.23 (2026-03-31)
* (BenAhrdt) add DeviceObject to every device in dM
* (BenAhrdt) remove moin / max because used in default

### 1.21.22 (2026-03-31)
* (BenAhrdt) bugfix in bridge objectStore
* (BenAhrdt) add sensor.motion to cardRoles

### 1.21.21 (2026-03-30)
* (BenAhrdt) change priority to name => lable => id (in card)

### 1.21.20 (2026-03-30)
* (BenAhrdt) add more role definitions and logic to card roles

### 1.21.19 (2026-03-30)
* (BenAhrdt) add value.power.active to cardRoles and possibility for Name (label? Name? ID)

### 1.21.18 (2026-03-30)
* (BenAhrdt) bugfix display states for bridged devices in dM

### 1.21.17 (2026-03-30)
* (BenAhrdt) change display of sensor.contact in dM card

### 1.21.16 (2026-03-30)
* (BenAhrdt) implements cardRoles state to define displayed Roles in card
* (BenAhrdt) First try of custom Info at dM

### 1.21.15 (2026-03-28)
* (BenAhrdt) implement TTI tenant to download to TTI

### 1.21.14 (2026-03-27)
* (BenAhrdt) change userdata and alias query for bridge

### 1.21.13 (2026-03-23)
* (BenAhrdt) improve displaying devEUI in actual Values

### 1.21.12 (2026-03-19)
* (BenAhrdt) bugfix display devices in case of bridge is not selected

### 1.21.11 (2026-03-15)
* (BenAhrdt) improve nameing of actual values
* (BenAhrdt) imlpement digits to actual values

### 1.21.10 (2026-03-12)
* (BenAhrdt) change Testing and change standard value of lorawan origin to off

### 1.21.9 (2026-03-06)
* (BenAhrdt) persistant Bride DeviceIds

### 1.21.8 (2026-03-04)
* (BenAhrdt) update icons

### 1.21.7 (2026-03-04)
* (BenAhrdt) update logic for icons and link building

### 1.21.6 (2026-03-04)
* (BenAhrdt) change logic for TTN link and change base ip handling
* (BenAhrdt) set more devices at default

### 1.21.5 (2026-03-04)
* (BenAhrdt) implements link to Chirpstack / TTN

### 1.21.4 (2026-03-03)
* (BenAhrdt) update the updateBridge function in objectStore
* (BenAhrdt) improve LoraWAN and ToIob funkction (init / update)

### 1.21.3 (2026-03-02)
* (BenAhrdt) add Link to ToIoB Devices

### 1.21.2 (2026-03-02)
* (BenAhrdt) update icon for device link

### 1.21.1 (2026-03-02)
* (BenAhrdt) bring possibility for editing base ip in devce Manager

### 1.21.0 (2026-03-02)
* (BenAhrdt) update deviceManager (dm-utils) to 3.0.0
* (BenAhrdt) add Links for Bridge devices

### 1.20.57 (2026-03-02)
* (BenAhrdt) bugfix query for null

### 1.20.56 (2026-03-02)
* (BenAhrdt) implement deviceId Handling from bridge

### 1.20.55 (2026-03-02)
* (BenAhrdt) catch publishing value (null) and log warning for this id

### 1.20.54 (2026-02-27)
* (BenAhrdt) update dependencies
* (BenAhrdt) bugfix button press

### 1.20.53 (2026-02-21)
* (BenAhrdt) errorhandling in case of aggregat error with mqtt connection

### 1.20.52 (2026-02-20)
* (BenAhrdt) bugfix show ToIob always in device Manager
* (BenAhrdt) correction of wording in downlink Profil Vicki
* (BenAhrdt) add role button.mode.startMotorcalibration

### 1.20.51 (2026-02-14)
* (BenAhrdt) including of more entites in ToIob functionality (light, climate, hummidifier, lock, cover)

### 1.20.50 (2026-02-10)
* (BenAhrdt) implements light to ToIoB function

### 1.20.49 (2026-02-08)
* (BenAhrdt) improve handling of remove Function fpr Bridge

### 1.20.48 (2026-02-07)
* (BenAhrdt) Faster Device / Channel search

### 1.20.47 (2026-02-06)
* (BenAhrdt) possible to delete toIoB devices

### 1.20.46 (2026-02-05)
* (BenAhrdt) improve handling of toIob devices

### 1.20.45 (2026-02-04)
* (BenAhrdt) first possibilities to set values in ToIob devices

### 1.20.44 (2026-02-04)
* (BenAhrdt) add possibility to see devices wiche are sendet ToIob

### 1.20.43 (2026-02-03)
* (BenAhrdt) add value.power.active and value.power.reactive ...

### 1.20.42 (2026-02-03)
* (BenAhrdt) adisplay the id name in form (name1, name2, name3)
* (BenAhrdt) add more iconassigns in order to role detection

### 1.20.41 (2026-02-02)
* (BenAhrdt) update device information and icons

### 1.20.40 (2026-02-02)
* (BenAhrdt) update Form Width in Device Details

### 1.20.39 (2026-02-01)
* (BenAhrdt) update DeviceProfile

### 1.20.38 (2026-02-01)
* (BenAhrdt) add min / max to form

### 1.20.37 (2026-02-01)
* (BenAhrdt) show Values (at bridge device) and Downlinks (at lorawan device) in Device Details flexible

### 1.20.36 (2026-01-31)
* (BenAhrdt) add more details to lorawan and bridged devices
* (BenAhrdt) change some logging

### 1.20.35 (2026-01-31)
* (BenAhrdt) display actual device values for foreign devices

### 1.20.34 (2026-01-30)
* (BenAhrdt) starup bridge device with battery value

### 1.20.33 (2026-01-30)
* (BenAhrdt) first step of role detectiopn in bridged devices

### 1.20.32 (2026-01-30)
* (BenAhrdt) change icon for default

### 1.20.31 (2026-01-30)
* (BenAhrdt) Add colors to DeviceInfo and Details to Bridge Devices

### 1.20.30 (2026-01-30)
* (BenAhrdt) Devices sorted alphabetically for Device Manager

### 1.20.29 (2026-01-30)
* (BenAhrdt) bugfix entity type

### 1.20.28 (2026-01-30)
* (BenAhrdt) showing experimental foreign devices

### 1.20.27 (2026-01-29)
* (BenAhrdt) bugfix rolehandling

### 1.20.26 (2026-01-29)
* (BenAhrdt) bring objectstore and deviceManager functions in new structure for future devices

### 1.20.25 (2026-01-28)
* (BenAhrdt) improve number of role detection

### 1.20.24 (2026-01-28)
* (BenAhrdt) change info Form to Detail button

### 1.20.23 (2026-01-28)
* (BenAhrdt) change role display and icons

### 1.20.22 (2026-01-27)
* (BenAhrdt) change preasure quere to pressure

### 1.20.21 (2026-01-27)
* (BenAhrdt) set Details to informations and add icons for weateher station / humidity

### 1.20.20 (2026-01-27)
* (BenAhrdt) icon assign changed

### 1.20.19 (2026-01-27)
* (BenAhrdt) bugfix incon set

### 1.20.18 (2026-01-27)
* (BenAhrdt) bugfix nameing incomingTopic

### 1.20.17 (2026-01-27)
* (BenAhrdt) implement Device details

### 1.20.16 (2026-01-27)
* (BenAhrdt) add informations to device Manager

### 1.20.15 (2026-01-26)
* (BenAhrdt) sort output for informations

### 1.20.14 (2026-01-26)
* (BenAhrdt) insert node

### 1.20.13 (2026-01-26)
* (BenAhrdt) remove nod from crypto

### 1.20.12 (2026-01-26)
* (BenAhrdt) check for update

### 1.20.11 (2026-01-26)
* (BenAhrdt) improve device Manager icons and Buttons

### 1.20.10 (2026-01-26)
* (BenAhrdt) return to root getCnageInfo

### 1.20.9 (2026-01-26)
* (BenAhrdt) experimental for form

### 1.20.8 (2026-01-26)
* (BenAhrdt) changes in objectStore

### 1.20.7 (2026-01-25)
* (BenAhrdt) bugfix correct writing of indicators

### 1.20.6 (2026-01-25)
* (BenAhrdt) updateing assignhandler und modifying indicators and informations

### 1.20.5 (2026-01-25)
* (BenAhrdt) bugfixing updating object Store with not alowed id

### 1.20.4 (2026-01-25)
* (BenAhrdt) experimental to debug in live system

### 1.20.3 (2026-01-25)
* (BenAhrdt) bugfix device Manager

### 1.20.2 (2026-01-25)
* (BenAhrdt) bugfix device Manager and objectStore device checks

### 1.20.1 (2026-01-25)
* (BenAhrdt) bugfix device Manager

### 1.20.0 (2026-01-25)
* (BenAhrdt) add first Steps of device Manager

### 1.19.34 (2026-01-20)
* (BenAhrdt) assign Percent & Liter in assignhandler

### 1.19.33 (2026-01-18)
* (BenAhrdt) sonoff bugfix aparrant_power

### 1.19.32 (2026-01-16)
* (BenAhrdt) bugfix await this.ObjectExists

### 1.19.31 (2026-01-16)
* (BenAhrdt) add try catch for adding filter (strage bug)

### 1.19.30 (2026-01-16)
* (BenAhrdt) add simulation of Position for cover

### 1.19.29 (2026-01-16)
* (BenAhrdt) bugfix tilt min & max

### 1.19.28 (2026-01-16)
* (BenAhrdt) add logging possibility info, debug, warn, error to internal logging

### 1.19.27 (2026-01-15)
* (BenAhrdt) setting internal logging to debug path in bridge and query the json entries

### 1.19.26 (2026-01-15)
* (BenAhrdt) build internal logging

### 1.19.25 (2026-01-14)
* (BenAhrdt) handle promise rejection before publish

### 1.19.24 (2026-01-14)
* (BenAhrdt) assign Filter at startup
* (BenAhrdt) bugfix assign color temperature id in case of no color is configed

### 1.19.23 (2026-01-13)
* (BenAhrdt) more debuglogging in foreignDiscover

### 1.19.22 (2026-01-13)
* (BenAhrdt) change Check getForeigenObjectAsync to foreignObjectExists (chek config objects)

### 1.19.21 (2026-01-13)
* (BenAhrdt) add color Termperature mode to foreign light config

### 1.19.20 (2026-01-12)
* (BenAhrdt) bugfix virtual ending

### 1.19.19 (2026-01-12)
* (BenAhrdt) change id building of more then one spezial entity (same type) in one device
* (BenAhrdt) add state of cover in type number (limit switch) with common states.

### 1.19.18 (2026-01-11)
* (BenAhrdt) bugfix startwith

### 1.19.17 (2026-01-11)
* (BenAhrdt) Change assign of cover logic command in case of number

### 1.19.16 (2026-01-11)
* (BenAhrdt) bugfix Foreign Cover (getForeignState)

### 1.19.15 (2026-01-11)
* (BenAhrdt) add new bugfixes cover

### 1.19.14 (2026-01-11)
* (BenAhrdt) bugfixes cover

### 1.19.13 (2026-01-11)
* (BenAhrdt) first test with number for cover config

### 1.19.12 (2026-01-05)
* (BenAhrdt) bug with git credentials

### 1.19.11 (2026-01-05)
* (BenAhrdt) add role button to bridge devices

### 1.19.10 (2026-01-05)
* (BenAhrdt) bugfix reading state

### 1.19.9 (2026-01-05)
* (BenAhrdt) bugfix deleteing device

### 1.19.8 (2026-01-05)
* (BenAhrdt) implement Link to device

### 1.19.7 (2026-01-04)
* (BenAhrdt) improve available logic

### 1.19.6 (2026-01-04)
* (BenAhrdt) add available bit

### 1.19.5 (2026-01-04)
* (BenAhrdt) change nameing and handling of device_class (result for roles)

### 1.19.4 (2026-01-04)
* (BenAhrdt) change buildSafeStateId (domain)

### 1.19.3 (2026-01-04)
* (BenAhrdt) add version and domain to automation

### 1.19.2 (2026-01-03)
* (BenAhrdt) bugfix filldownlink

### 1.19.1 (2026-01-03)
* (BenAhrdt) bugfix device and replace debug logs for silly

### 1.19.0 (2026-01-03)
* (BenAhrdt) remove Bridgetype Smarthome
* (BenAhrdt) add firt possibility to generate devices from Bridge to Iob

### 1.18.63 (2026-01-01)
* (BenAhrdt) return to await calls in checkAll (bridge)

### 1.18.62 (2026-01-01)
* (BenAhrdt) Promise the foreign functions in Promise.all

### 1.18.61 (2026-01-01)
* (BenAhrdt) set chunksize to 32

### 1.18.60 (2026-01-01)
* (BenAhrdt) bugfix errorlogging

### 1.18.59 (2026-01-01)
* (BenAhrdt) Chuck checkAllStatesForBridgeWork for better performance

### 1.18.58 (2025-12-31)
* (BenAhrdt) serialize and cache the config messagens

### 1.18.57 (2025-12-31)
* (BenAhrdt) cache Infos in config for more performance

### 1.18.56 (2025-12-30)
* (BenAhrdt) remoove namespace twice remooved
* (BenAhrdt) serialize getConfigStates

### 1.18.55 (2025-12-29)
* (BenAhrdt) bugfix folderinclusion

### 1.18.54 (2025-12-29)
* (BenAhrdt) add '.' to folders in config selection

### 1.18.53 (2025-12-29)
* (BenAhrdt) add possibility to add folders to

### 1.18.52 (2025-12-29)
* (BenAhrdt) add possibility to set Devicesuffix in LoraWAN States

### 1.18.51 (2025-12-20)
* (BenAhrdt) add "Temperatur" to autmatic assign

### 1.18.50 (2025-12-16)
* (BenAhrdt) filter in Debug mode (dev tool)

### 1.18.49 (2025-12-16)
* (BenAhrdt) Read and send always all light attributes

### 1.18.48 (2025-12-16)
* (BenAhrdt) Set the selection to usedNames (application and device)

### 1.18.47 (2025-12-09)
* (BenAhrdt) CustomSend becomes possibility for different order of parameters.
             payloadInHex, port, confirmed, priority, push (push is written as string 'push')

### 1.18.46 (2025-12-06)
* (BenAhrdt) CustomSend has been extended to include the option of direct push.

### 1.18.45 (2025-12-04)
* (BenAhrdt) improve showing Adapter state (yellw / green)

### 1.18.44 (2025-12-02)
* (BenAhrdt) add mixed to possible value types in config

### 1.18.43 (2025-12-02)
* (BenAhrdt) specific filter at objectId selection in config

### 1.18.42 (2025-12-01)
* (BenAhrdt) change gate to garage_door in binary_sensor

### 1.18.41 (2025-12-01)
* (BenAhrdt) change sending the payload in case of light

### 1.18.40 (2025-12-01)
* (BenAhrdt) change hash

### 1.18.39 (2025-11-30)
* (BenAhrdt) build more roles for contactsensors, in case of role. (window, door, gate ...)

### 1.18.38 (2025-11-30)
* (BenAhrdt) add device class to cover in config

### 1.18.37 (2025-11-30)
* (BenAhrdt) add tilt to cover config

### 1.18.36 (2025-11-29)
* (BenAhrdt) fist possibillity to change unlatch on lock entity
* (BenAhrdt) Add version to discovery
* (BenAhrdt) Add via device to discovery

### 1.18.35 (2025-11-28)
* (BenAhrdt) internal code improovment for better reading

### 1.18.34 (2025-11-28)
* (BenAhrdt) translation changed

### 1.18.33 (2025-11-28)
* (BenAhrdt) change state in Lock entity

### 1.18.32 (2025-11-28)
* (BenAhrdt) Changes in cover and add Lock

### 1.18.31 (2025-11-27)
* (BenAhrdt) Bugfix state at light effekts in case of 0

### 1.18.30 (2025-11-27)
* (BenAhrdt) setting dataExchange to 2 entitie (FromIob & ToIob)

### 1.18.29 (2025-11-27)
* (BenAhrdt) set ack = true, before push dataExchange

### 1.18.28 (2025-11-27)
* (BenAhrdt) assign comment 'from bridge' to state, if the value is set by bridge

### 1.18.27 (2025-11-27)
* (BenAhrdt) wright incomming dataexchange with ack = true

### 1.18.26 (2025-11-27)
* (BenAhrdt) remove more logging for testing

### 1.18.25 (2025-11-27)
* (BenAhrdt) remove logging for testing

### 1.18.24 (2025-11-27)
* (BenAhrdt) add dataExchange between Adapter and Bridge-Partner (Complex JSON possible)

### 1.18.23 (2025-11-26)
* (BenAhrdt) Notify Adapter Version to Bridge with connection

### 1.18.22 (2025-11-26)
* (BenAhrdt) Bugfix message to brige with discovered device

### 1.18.21 (2025-11-26)
* (BenAhrdt) Bugfix reading value for light in puslish

### 1.18.20 (2025-11-26)
* (BenAhrdt) Dont write discovery multiple in internal object (in case of reconnect bridge)

### 1.18.19 (2025-11-26)
* (BenAhrdt) possibility to publish one id in spezial and normal entity

### 1.18.18 (2025-11-25)
* (BenAhrdt) Bugfix limit sitch topic to state_topic

### 1.18.17 (2025-11-25)
* (BenAhrdt) Bugfix limit switch closed

### 1.18.16 (2025-11-25)
* (BenAhrdt) change cover states into lower case

### 1.18.15 (2025-11-25)
* (BenAhrdt) add '#' to normalized String

### 1.18.14 (2025-11-25)
* (BenAhrdt) add Cover to special devices

### 1.18.13 (2025-11-23)
* (BenAhrdt) Bugfix: wrong subscribtion of fx ids

### 1.18.12 (2025-11-23)
* (BenAhrdt) Bugfix fx in case of number

### 1.18.11 (2025-11-23)
* (BenAhrdt) Bugfix fx for published ids

### 1.18.10 (2025-11-23)
* (BenAhrdt) Effects for Lights in common.states

### 1.18.9 (2025-11-23)
* (BenAhrdt) Automactic Scale of light brightness in case of common.max in state

### 1.18.8 (2025-11-23)
* (BenAhrdt) Bugfix: no notification in case of no bridge is used

### 1.18.7 (2025-11-22)
* (BenAhrdt) Add light to possible special devices

### 1.18.6 (2025-11-21)
* (BenAhrdt) set role color to entity_category config

### 1.18.5 (2025-11-21)
* (BenAhrdt) add mixed to type text for color values

### 1.18.4 (2025-11-08)
* (BenAhrdt) Change unique id for lorawan internal standard states
* (BenAhrdt) Change sequence of dicovery and check downlinks at startup

### 1.18.3 (2025-11-06)
* (BenAhrdt) Add possibility to switch the LoraWAN communication off (origin)

### 1.18.2 (2025-11-04)
* (BenAhrdt) Change Topicformat from device_state to device/state

### 1.18.1 (2025-11-03)
* (BenAhrdt) Add Bridge Type Smarthome
* (BenAhrdt) Bugfix subscribed Topics
* (BenAhrdt) Bugfix on case of objectid starts with '.'

### 1.18.0 (2025-10-19)
* (BenAhrdt) New NPM Auorisation

### 1.17.19 (2025-10-07)
* (BenAhrdt) improve Bridge Handling

### 1.17.18 (2025-10-06)
* (BenAhrdt) push NextSend

### 1.17.17 (2025-10-04)
* (BenAhrdt) serialize appending Data on NextSend
* (BenAhrdt) update assignhandler (SensorTemperature)

### 1.17.16 (2025-09-25)
* (BenAhrdt) bring state_off topic to humidifier

### 1.17.15 (2025-09-25)
* (BenAhrdt) notifi new discover in case of oldDiscoveredDevices
* (BenAhrdt) bugfix debug logging

### 1.17.14 (2025-09-24)
* (BenAhrdt) add humidifier to foreign States

### 1.17.13 (2025-09-24)
* (BenAhrdt) Bugfix discover new devices

### 1.17.12 (2025-09-24)
* (BenAhrdt) Virtual Mode in default selected for Climate Entities
* (BenAhrdt) improve hidden attribute for climate entitie in LoRaWAN
* (BenAhrdt) change discovery delete {} => ''

### 1.17.11 (2025-09-23)
* (BenAhrdt) dont fillDownlinks in case of not implemented messagetype
* (BenAhrdt) type of json ids changed to string

### 1.17.10 (2025-09-23)
* (BenAhrdt) Update topics und qnique ids

### 1.17.9 (2025-09-20)
* (BenAhrdt) setdefault defiveidentifier for lorawan bridge function to used Device Id

### 1.17.8 (2025-09-20)
* (BenAhrdt) normalize [] () & {} into _

### 1.17.7 (2025-09-19)
* (BenAhrdt) Virtal Mode for Foreign climate entities available

### 1.17.6 (2025-09-19)
* (BenAhrdt) Check foreign state id in climate improved

### 1.17.5 (2025-09-19)
* (BenAhrdt) Improve quere for foreign states in discover foreign climate

### 1.17.4 (2025-09-19)
* (BenAhrdt) More debuglogging for Foreign Climate error

### 1.17.3 (2025-09-19)
* (BenAhrdt) Bugfix calling Foreign climate ids

### 1.17.2 (2025-09-19)
* (BenAhrdt) Bugfix nameing of foreign states

### 1.17.1 (2025-09-19)
* (BenAhrdt) Bugfix xs in jsonconfig

### 1.17.0 (2025-09-19)
* (BenAhrdt) Add Climate Entity configuration to foreign states

### 1.16.12 (2025-09-18)
* (BenAhrdt) delete devices in bridge (discover empty) after changing the device_identifier

### 1.16.11 (2025-09-18)
* (BenAhrdt) dont use bridge enum within namespace of adapter
* (BenAhrdt) Improve Namebuilding of foreign states to bridge

### 1.16.10 (2025-09-18)
* (BenAhrdt) bugfix change query of Bridgeurl to LoRaWAN url

### 1.16.9 (2025-09-18)
* (BenAhrdt) bring connectiontest to bridge config
* (BenAhrdt) Bugfixing deaktivate LNS connection search in case of empty url
* (BenAhrdt) Bugfixing defaultvalues for json states.

### 1.16.8 (2025-09-17)
* (BenAhrdt) Bring enum selection in config

### 1.16.7 (2025-09-17)
* (BenAhrdt) Bugfix deleting discovered devices
* (BenAhrdt) build in devug logging to find bug in devicename

### 1.16.6 (2025-09-17)
* (BenAhrdt) Change detection of new Discovery from LoRaWAN devices

### 1.16.5 (2025-09-17)
* (BenAhrdt) Bugfix in notifications to Bridge (new device dicovered) => namespace not set

### 1.16.4 (2025-09-17)
* (BenAhrdt) Bridge import foreign states till Adapter is running
* (BenAhrdt) Bridge delete foreign states till Adapter is running

### 1.16.3 (2025-09-16)
* (BenAhrdt) nameing of foreign Devices in Bridge

### 1.16.2 (2025-09-16)
* (BenAhrdt) bugfix namespace also by calling work from directoryhandler

### 1.16.1 (2025-09-16)
* (BenAhrdt) bugfix namespace also by notifications

### 1.16.0 (2025-09-16)
* (BenAhrdt) possibility to insert foreign states to bridge by using enum.functions.bridge

### 1.15.8 (2025-09-16)
* (BenAhrdt) remove await from some callings

### 1.15.7 (2025-09-15)
* (BenAhrdt) solve publishing intern

### 1.15.6 (2025-09-15)
* (BenAhrdt) improve handling of state device in case of subfolders

### 1.15.5 (2025-09-15)
* (BenAhrdt) Bugfix logging removed

### 1.15.4 (2025-09-15)
* (BenAhrdt) Bugfix send state topics retain
* (BenAhrdt) Bugfix with stateending

### 1.15.3 (2025-09-15)
* (BenAhrdt) dont translate the selected state in bridge config

### 1.15.2 (2025-09-15)
* (BenAhrdt) change wording of notifications
* (BenAhrdt) import diagnostic and config fpr entity_type
* (BenAhrdt) change extSernsorTemperature in ExtSernsorTemperature

### 1.15.1 (2025-09-14)
* (BenAhrdt) Send Trigger retain = false

### 1.15.0 (2025-09-14)
* (BenAhrdt) Bring notification for Bridge in Admin
* (BenAhrdt) Notify different trigger to Bridge

### 1.14.9 (2025-09-13)
* (BenAhrdt) notifi new device discovered till Adapter running

### 1.14.8 (2025-09-13)
* (BenAhrdt) Add general, offline and online Notifications to the discovered devices
* (BenAhrdt) Add general Notifications to device called namespace of the Adapter

### 1.14.7 (2025-09-12)
* (BenAhrdt) Add Folders for Target Temperature in Heating Events
* (BenAhrdt) correct unit handling & Max valueCount in Tab

### 1.14.6 (2025-09-12)
* (BenAhrdt) more logging in debug mode

### 1.14.5 (2025-09-12)
* (BenAhrdt) Safe last 10 publish and subscribed values

### 1.14.4 (2025-09-11)
* (BenAhrdt) Return the virtual mode

### 1.14.3 (2025-09-11)
* (BenAhrdt) Change Nameing of Virtual ID for virtual_mode

### 1.14.2 (2025-09-11)
* (BenAhrdt) Bugfix Climate current_temperature topic

### 1.14.1 (2025-09-11)
* (BenAhrdt) Bugfix unique_id of climate entities

### 1.14.0 (2025-09-11)
* (BenAhrdt) normalize topics (without space, dot ....)
* (BenAhrdt) change topics into set and state topic

### 1.13.14 (2025-09-10)
* (BenAhrdt) Add assign more device_class and state_class in case of unit

### 1.13.13 (2025-09-09)
* (BenAhrdt) Bugfix unit of measurement

### 1.13.12 (2025-09-09)
* (BenAhrdt) Improve Statehandling and improve Key Length-handling

### 1.13.11 (2025-09-09)
* (BenAhrdt) Bugfix selction of States and state_class

### 1.13.10 (2025-09-09)
* (BenAhrdt) Change Timeformat in Info states and improov logging in case of Statechange
* (BenAhrdt) Add possibility to activate / deactivate cron for cyclic discovery

### 1.13.9 (2025-09-07)
* (BenAhrdt) Add time to State Information and improov translations.

### 1.13.8 (2025-09-07)
* (BenAhrdt) Add Tabfunctionality to Adapter (info to some states)

### 1.13.7 (2025-09-07)
* (BenAhrdt) More Informations in Tab
* (BenAhrdt) Additionals States for published ids & subscribed topics

### 1.13.6 (2025-09-06)
* (BenAhrdt) Bugfix handling in fillDownlink

### 1.13.5 (2025-09-06)
* (BenAhrdt) Show discovery topic(s) & messag(es) ind array
* (BenAhrdt) Add Tab to see Discovered, Published and Subscribed Ids.
* (BenAhrdt) Add Posibility to discover climate Entity
* (BenAhrdt) Retaining Discovery

### 1.13.4 (2025-09-04)
* (BenAhrdt) Bugfixing crc in Vicki Profile => ChildLock

### 1.13.3 (2025-09-04)
* (BenAhrdt) Add images to the new States

### 1.13.2 (2025-09-04)
* (BenAhrdt) Dont check connection to Bridge if not selected
* (BenAhrdt) Add the State discovered Ids

### 1.13.1 (2025-09-04)
* (BenAhrdt) More Debuglogging
* (BenAhrdt) General Nameing in the functions
* (BenAhrdt) Performance update fpr rediscover on cron.

### 1.13.0 (2025-09-03)
* (BenAhrdt) Build fist Version of own Bridge MQTT Client

### 1.12.1 (2025-09-01)
* (BenAhrdt) remove Bug with folder / state handling

### 1.12.0 (2025-09-01)
* (BenAhrdt) Custom Table for Config HA Bridge

### 1.11.10 (2025-08-31)
* (BenAhrdt) insert logging to object change

### 1.11.9 (2025-08-31)
* (BenAhrdt) build Custom Config for HA Bridge

### 1.11.8 (2025-08-30)
* (BenAhrdt) log adapterObjects at start

### 1.11.7 (2025-08-30)
* (BenAhrdt) more improov logging in case of deviceinformation at startup (debug)

### 1.11.6 (2025-08-30)
* (BenAhrdt) improov logging in case of deviceinformation at startup (debug)

### 1.11.5 (2025-08-29)
* (BenAhrdt) update Assignhandler
* (BenAhrdt) update Core dependencies

### 1.11.4 (2025-08-23)
* (BenAhrdt) set Custom Send payload to upper case

### 1.11.3 (2025-08-17)
* (BenAhrdt) replace german specific chars like ä => ae

### 1.11.2 (2025-08-17)
* (BenAhrdt) swap hidden logic

### 1.11.1 (2025-08-17)
* (BenAhrdt) add more hidden attributes to HA Bridge

### 1.11.0 (2025-08-17)
* (BenAhrdt) change dependencies
* (BenAhrdt) Add LoRaWAN 2 Home Assistant Bridge

### 1.10.22 (2025-07-27)
* (BenAhrdt) config notification and / or logging in case of connection state to LNS

### 1.10.21 (2025-07-27)
* (BenAhrdt) add extSersorTemperature unit "°C"

### 1.10.20 (2025-07-23)
* (BenAhrdt) backflip handling limits

### 1.10.19 (2025-07-23)
* (BenAhrdt) improove handling of limits for downlinks

### 1.10.18 (2025-07-23)
* (BenAhrdt) add role to valve openess in vicki

### 1.10.17 (2025-06-16)
* (BenAhrdt) bugfix profile for dnt-lw-etrv

### 1.10.16 (2025-06-16)
* (BenAhrdt) add profile for dnt-lw-etrv

### 1.10.15 (2025-06-16)
* (BenAhrdt) add some roles and Units

### 1.10.14 (2025-06-10)
* (BenAhrdt) bugfix jsonconfig schema
* (BenAhrdt) add some roles for uplink states

### 1.10.13 (2025-06-01)
* (BenAhrdt) update dependencie for mqtt in 5.13.0

### 1.10.12 (2025-05-30)
* (BenAhrdt) update Testing to 24.x

### 1.10.11 (2025-05-25)
* (BenAhrdt) Round to convert only integers to HEX
* (BenAhrdt) add roles for uplinks from dnt-lw-etrv

### 1.10.10 (2025-05-18)
* (BenAhrdt) update assignhandler

### 1.10.9 (2025-05-17)
* (BenAhrdt) correct lower case for targetTemperatureFloat
* (BenAhrdt) remove role switch in case of send with uplink and collect

### 1.10.8 (2025-05-17)
* (BenAhrdt) add some states for Mode

### 1.10.7 (2025-05-17)
* (BenAhrdt) add some roles

### 1.10.6 (2025-05-16)
* (BenAhrdt) change State Opened to role sensor.window for zigbee / matter stndard

### 1.10.5 (2025-05-15)
* (BenAhrdt) add role for Low Battery
* (BenAhrdt) add role value.battery to state BatteryPercent

### 1.10.4 (2025-05-15)
* (BenAhrdt) set new roles and bugfix role in downlink.control at startup

### 1.10.3 (2025-05-07)
* (BenAhrdt) set logging for custom send from warning to debug

### 1.10.2 (2025-05-04)
* (BenAhrdt) update dependencie to node >= 20
* (BenAhrdt) improove timestamp in deviceInformation, if its not present in message (eg. manualy send via TTN)

### 1.10.1 (2025-04-17)
* (BenAhrdt) Improove Custom Send

### 1.10.0 (2025-04-17)
* (BenAhrdt) Add CustomSend to Control folder
* (BenAhrdt) update Profile for 16ASPM

### 1.9.0 (2025-04-15)
* (BenAhrdt) Change default fpr push and replace

### 1.8.2 (2025-04-15)
* (BenAhrdt) Defaultvalues for push und replace (TTN)

### 1.8.1 (2025-04-06)
* (BenAhrdt) chaned format time in device info

### 1.8.0 (2025-04-06)
* (BenAhrdt) update dependencies and time / timestamp in deviceinfos

### 1.7.1 (2025-04-06)
* (BenAhrdt) change timewriting in deviceinfos at chirpstack

### 1.7.0 (2025-02-18)
* (BenAhrdt) add Volt to assignhandler with unit "V"
* (BenAhrdt) update dependency for admin and js-controller
* (BenAhrdt) update release script dependecie to 3.8

### 1.6.6 (2025-01-27)
* (BenAhrdt) start with known profiles

### 1.6.5 (2025-01-26)
* (BenAhrdt) export and import downlinkconmfigs with filemanager

### 1.6.4 (2025-01-21)
* (BenAhrdt) Set decoded Structure in deviceInfos (with Merge)

### 1.6.3 (2025-01-20)
* (BenAhrdt) Names of states changed (Downlink Raw)
* (BenAhrdt) Change setObjectNotExistsAsync to extendObjectAsync for Raw Data

### 1.6.2 (2025-01-15)
* (BenAhrdt) Bugfix creation of deviceinfo

### 1.6.1 (2025-01-10)
* (BenAhrdt) correction of role for state ExtenalTemperatur

### 1.6.0 (2024-12-05)
* (BenAhrdt) update eslint

### 1.5.7 (2024-11-26)
* (BenAhrdt) change header responsive

### 1.5.6 (2024-11-26)
* (BenAhrdt) add folder "uplink.remaining.version_ids" to writecommands

### 1.5.5 (2024-11-23)
* (BenAhrdt) add CRC-8

### 1.5.4 (2024-11-15)
* (BenAhrdt) add roles and fix responsive issues

### 1.5.3 (2024-10-30)
* (BenAhrdt) add roles

### 1.5.2 (2024-10-28)
* (BenAhrdt) add new standard types / add new Roles / update core to 3.2.2

### 1.5.1 (2024-10-17)
* (BenAhrdt) remove some wrong loggings

### 1.5.0 (2024-10-17)
* (BenAhrdt) add some notifications for devices back online

### 1.4.2 (2024-09-27)
* (BenAhrdt) add informations about delete an custom entry in config

### 1.4.1 (2024-09-25)
* (BenAhrdt) remove timestamp from role date (ttn timestamp im µs)

### 1.4.0 (2024-08-30)
* (BenAhrdt) function to assign properties

### 1.3.1 (2024-07-30)
* (BenAhrdt) implements example image

### 1.3.0 (2024-07-29)
* (BenAhrdt) Add "Custom"-Configuration

### 1.2.3 (2024-06-26)
* (BenAhrdt) Bugfix offlinenotification (calculation of diffenerce)

### 1.2.2 (2024-06-25)
* (BenAhrdt) Bugfix inf generate Deviceinfo at startup for chirpstack

### 1.2.1 (2024-06-24)
* (BenAhrdt) improof building of offlinenotification >= 25 hours

### 1.2.0 (2024-05-28)
* (BenAhrdt) change deviceInformations (keep old values in structure)

### 1.1.1 (2024-05-15)
* (BenAhrdt) mqtt dependencies updated for better keepalive

### 1.1.0 (2024-05-12)
* (BenAhrdt) implement keepalive in config

### 1.0.9 (2024-05-11)
* (BenAhrdt) remove debug warn logging

### 1.0.8 (2024-05-11)
* (BenAhrdt) set keepalive value to 0 => deactivate automatic reconnection

### 1.0.7 (2024-05-10)
* (BenAhrdt) setObjectAsynch bug after offline solved

### 1.0.6 (2024-05-10)
* (BenAhrdt) icons changed
* (BenAhrdt) device offline notofication placed in messagehandler.js

### 1.0.5 (2024-05-10)
* (BenAhrdt) device offline location changed

### 1.0.4 (2024-05-10)
* (BenAhrdt) changed icon and offline time

### 1.0.3 (2024-05-10)
* (BenAhrdt) notifications for connection and disconnection LNS added
* (BenAhrdt) notifiction for device offline added

### 1.0.2 (2024-03-27)
* (BenAhrdt) change some comments and logging

### 1.0.1 (2024-03-25)
* (BenAhrdt) support 2's complement

### 1.0.0 (2024-03-21)
* (BenAhrdt) implement wifi icons

### 0.6.6 (2024-03-11)
* (BenAhrdt) update Vicki device-config

### 0.6.5 (2024-03-08)
* (BenAhrdt) setObject changed into setObjectAsync

### 0.6.4 (2024-03-07)
* (BenAhrdt) Change writing of deviceinformations at Ttn

### 0.6.3 (2024-03-05)
* (BenAhrdt) def of deviceinformations changed

### 0.6.2 (2024-03-05)
* (BenAhrdt) seperate dp for deviceinformations

### 0.6.1 (2024-03-02)
* (BenAhrdt) better concept to write values and change setObjectNotExists to extendObject

### 0.6.0 (2024-03-02)
* (BenAhrdt) change concept of assigning roles, values and writecommands

### 0.5.5 (2024-03-01)
* (BenAhrdt) first step of handling with date

### 0.5.4 (2024-03-01)
* (BenAhrdt) implement ther approvedFolder conzept for writecommands from message

### 0.5.3 (2024-02-29)
* (BenAhrdt) change folder for writetriggers

### 0.5.2 (2024-02-29)
* (BenAhrdt) make writetrigger more flexible

### 0.5.1 (2024-02-29)
* (BenAhrdt) detecting of triggerwords changed

### 0.5.0 (2024-02-28)
* (BenAhrdt) trigger for devicetype implemented

### 0.4.1 (2024-02-26)
* (BenAhrdt) implement new deviceprofiles

### 0.4.0 (2024-02-26)
* (BenAhrdt) searchallgorythm improoved, defaultvalues changed, remove query for "all"

### 0.3.10 (2024-02-25)
* (BenAhrdt) change logging again if a device joined the network

### 0.3.9 (2024-02-25)
* (BenAhrdt) change logging if a device joined the network

### 0.3.8 (2024-02-23)
* (BenAhrdt) write def into state in case of type changes

### 0.3.7 (2024-02-22)
* (BenAhrdt) improove forbidden chars and implements join raw

### 0.3.6 (2024-02-21)
* (BenAhrdt) set attributs if undefined

### 0.3.5 (2024-02-21)
* (BenAhrdt) set tier to 2 and improove standard devices

### 0.3.4 (2024-02-20)
* (BenAhrdt) put some debug and silly logging to code

### 0.3.3 (2024-02-19)
* (BenAhrdt) set infos into native

### 0.3.2 (2024-02-16)
* (BenAhrdt) wording recieved => received in messageing

### 0.3.1 (2024-02-15)
* (BenAhrdt) rebuild with better messageing

### 0.3.0 (2024-02-15)
* (BenAhrdt) define user friendly Blockly Blocks with result

### 0.2.1 (2024-02-13)
* (BenAhrdt) check types of messaging values and implements more blockly blocks

### 0.2.0 (2024-02-12)
* (BenAhrdt) more functionality in messageing

### 0.1.13 (2024-02-12)
* (BenAhrdt) building of directory changed and message implemented

### 0.1.12 (2024-02-09)
* (BenAhrdt) default value crc config bug fixed

### 0.1.11 (2024-02-09)
* (BenAhrdt) min / max values for downlink-configs (number)

### 0.1.10 (2024-02-08)
* (BenAhrdt) default of crc changed

### 0.1.9 (2024-02-07)
* (BenAhrdt) crc calculation improoved

### 0.1.8 (2024-02-07)
* (BenAhrdt) implement crc calculation

### 0.1.7 (2024-02-06)
* (BenAhrdt) change filter on statechange

### 0.1.6 (2024-02-05)
* (BenAhrdt) implments byte swap

### 0.1.5 (2024-02-02)
* (BenAhrdt) remove units and insert roles

### 0.1.4 (2024-02-01)
* (BenAhrdt) change input of length and validate hex inputs

### 0.1.3 (2024-02-01)
* (BenAhrdt) change internal Base devices

### 0.1.2 (2024-01-31)
* (BenAhrdt) concept of config changed

### 0.1.1 (2024-01-30)
* (BenAhrdt) reduceing calling changeInfo > create expersettings to send downlinks with uplink

### 0.1.0 (2024-01-26)
* (BenAhrdt) removing downlink/configuration path and first tests of send downlink with uplink

### 0.0.18 (2024-01-25)
* (BenAhrdt) remove wrong warn logging

### 0.0.17 (2024-01-25)
* (BenAhrdt) changed Handling of standard configurations

### 0.0.16 (2024-01-22)
* (BenAhrdt) romeve reacheble object directory / improoved object === NULL

### 0.0.15 (2024-01-21)
* (BenAhrdt) bugfix chirpstack directory at downlink queued

### 0.0.14 (2024-01-21)
* (BenAhrdt) bugfix chirpstack directory

### 0.0.13 (2024-01-21)
* (BenAhrdt) change device id selecting in chirpstack out of directory (for downlink queued)

### 0.0.12 (2024-01-21)
* (BenAhrdt) change flow of downlink

### 0.0.11 (2024-01-20)
* (BenAhrdt) toSend und lastSend added to folders

### 0.0.10 (2024-01-19)
* (BenAhrdt) changes in length calculation

### 0.0.9 (2024-01-19)
* (BenAhrdt) first version for beta

### 0.0.8 (2024-01-18)
* (BenAhrdt) first implementation of chirpstack

### 0.0.7 (2024-01-17)
* (BenAhrdt) hex to Upper case, more units for decoded payload values

### 0.0.6 (2024-01-16)
* (BenAhrdt) insert whole translation for config and move some functions

### 0.0.5 (2024-01-15)
* (BenAhrdt) delete not configed states at startup

### 0.0.4 (2024-01-15)
* (BenAhrdt) implements buttons and standard downlink control ind json (push / replace)

### 0.0.3 (2024-01-14)
* (BenAhrdt) first config for downlinks inputed

### 0.0.2 (2024-01-12)
* (BenAhrdt) initial release
## 1.22.38 (2026-10-13)
- (BenAhrdt) Ignore adapter-internal and generated virtual bridge IDs when reporting missing foreign objects.

## 1.22.37 (2026-10-13)
- (BenAhrdt) Keep bridge configurations when referenced foreign objects are deleted and report missing IDs with device and attribute context.

## 1.22.36 (2026-10-12)
- (BenAhrdt) Add the Home Assistant `json_attributes_topic` discovery attribute for states with the ioBroker role `json`.

## 1.22.35 (2026-09-23)
- (codex) Update adapter-core and test dependencies to the current recommended versions.

## 1.22.34 (2026-09-23)
- (BenAhrdt) Process Bridge entity availability on discovery and normal messages and keep existing state types for incompatible values.

## 1.22.33 (2026-08-19)
- (BenAhrdt) Add Home Assistant wind direction and angle measurement classification

## 1.22.32 (2026-08-19)
- (BenAhrdt) Align Home Assistant sensor device classes, state classes, and units with the current specification

## 1.22.31 (2026-07-09)
- (BenAhrdt) Add selection of ToIob source id

## 1.22.30 (2026-07-07)
- (BenAhrdt) Add PIR Mini device Profile
- (BenAhrdt) Add possibillity to ad states to downlink numbers

## 1.22.29 (2026-07-06)
- (BenAhrdt) Add some roles and units to assignhandler

## 1.22.28 (2026-07-05)
- (BenAhrdt) Add DewPointTemperature to assignhandler

## 1.22.27 (2026-07-04)
- (BenAhrdt) Bugfix warning for wrong id
- (BenAhrdt) Add Profile to downloadconfig

## 1.22.26 (2026-07-04)
- (BenAhrdt) Add ststes into Lock entity for ToIob devices

## 1.22.25 (2026-06-25)
- (BenAhrdt) Change Assignhandler for case intensive Check
- (BenAhrdt) Add subAssign for a part of name

## 1.22.24 (2026-06-24)
- (BenAhrdt) Add Absolute Humidity to device_class

## 1.22.23 (2026-06-17)
- (BenAhrdt) setTimeout changed into this.adapter.SetTimeout

## 1.22.22 (2026-06-16)
- (BenAhrdt) Remove writing of the last 10 values at receive and public message

## 1.22.21 (2026-06-16)
- (BenAhrdt) Changed setTimeout to this.adapter.setTimeout

## 1.22.20 (2026-06-16)
- (BenAhrdt) Write publishIds and subscribedTopics delayed

## 1.22.19 (2026-06-16)
- (BenAhrdt) Test durch fehlerhaften git commit

## 1.22.18 (2026-06-16)
- (BenAhrdt) Testversion, ohne info. schreiben

## 1.22.17 (2026-06-07)
- (BenAhrdt) Fixed writing valid zero values from bridged Home Assistant entities to ioBroker states.

## 1.22.16 (2026-06-06)
- (BenAhrdt) Bugfix COver in ToIob

## 1.22.15 (2026-06-05)
- (BenAhrdt) Add roles for some new devices

## 1.22.14 (2026-06-03)
- (BenAhrdt) ToIob suports hs mode for color (light)
- (BenAhrdt) issues from depandabot

## 1.22.13 (2026-05-25)
- (BenAhrdt) Changes in io-package.
- (BenAhrdt) Changes in package.json

## 1.22.12 (2026-05-09)
- (copilot) Adapter requires node.js >= 22 now
* (BenAhrdt) Default Bridge all downlink.control and uplink.decoded to bridge

## 1.22.11 (2026-04-20)
* (BenAhrdt) correct default value for pause (worx)

## 1.22.10 (2026-04-20)
* (BenAhrdt) implements button in card

[Older changelogs can be found there](CHANGELOG_OLD.md)## DISCLAIMER
The rights of the trademarks and company names,
remain with their owners and have no relation to this adapter.
The fairuse policy must continue to be adhered to by the operator of the adapter.
If this repository is forked, it must be cited as the source.

LoRa® is a registered trademark or service
mark of Semtech Corporation or its affilantes.

LoRaWAN® is a licensed mark.

## 1.22.9 (2026-04-20)
* (BenAhrdt) error resolve git push