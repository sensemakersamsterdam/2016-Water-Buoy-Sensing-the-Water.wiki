#Project WaterBuoy

##Background:
Sensemakers is a MeetUp community that exist for over 5 years. More than 4000 people have signed-up and many attended our monthly meetings, but the active group of people that show up regularly is rather small. Most of the meetings have been focused around talks of members, pizza and free beer, sometimes it is “Arduino night” where newcomers have their first Blink experience (the “Hello world” of Internet Of Things). 

##The idea:
To get more structural involvement, the idea was born to do a project together. In such a project, all the necessary stages of development had to be gone through: From idea, requirements gathering, hardware design, software design, casing design, testing, everything. For the first project the Marine Terrain organization had suggested an idea:  To design a water buoy which could indicate whether the water in the nearby harbor would be safe to swim in.

##Brainstorming:
At the first meeting, Casper and Johnathan explained the idea and small groups formed to brainstorm and build funny prototypes. Immediately it became clear that different people thought of very different things: some wanted a floating lab with many sensors, others were more keen on making a very portable device that also could be used on hikes. It became also clear that we had little idea about the many aspects of water quality so more ‘research’ had to be done.
[link to page with photo’s]

##Research:
People started to look for all kind of water sensors, buoy designs and similar projects. Very quickly it turned out that water quality has many aspects and measuring ‘it’ is not a simple job. After some desk research, we invited Joost Stoffels of Waternet, who did a presentation on professional water monitoring. Some aspects of water quality are relative easy to measure, but contaminations like certain chemicals and bacteria require laboratory testing. To many this felt as a disappointment since a simple solution looked far away.
A long list was made of all the aspects that play a role and see what would make sense to focus on next. One idea was to start with a few things (temperature, pH, conductivity, dissolved oxygen and turbidity?) that are relative easier to measure. [link to page with presentation Waternet, other documents and links

##Building a sensor node for temperature
Starting point became a simple sensor node made from an ESP8266 microcontroller and a DS18B20 waterproof temperature sensor. The ESP is a very affordable part (around 5 EUR) that can be programmed with the Arduino IDE and has WiFi communication already built in. The DS18B20 is known to be reliable, easy to read and not expensive (also around 5 EUR).
Martin gave a presentation on measuring methods and more information on both components. People started to build their own nodes.  [Code to be found on …]

##Communicating over MQTT
Since sensor values would have to be sent wireless from the buoy to shore a communication method and a protocol had to be chosen. MQTT was proposed as a very suitable lightweight means of sending data to a ‘messaging broker’ that could pass this data on to all kinds of applications. Typically, sensor data is stored in a file or database and used for visualization or alerting. 
Martin gave a workshop on how to set up a Mosquito server and how to publish / subscribe to ‘topics’. The next step would be to communicate the data of the sensor to the message broker.
[presentation or links to relevant info …]

##Setting up a the ‘back-end’
To make it easier to work on the data processing, Maurice put together a Docker implementation of a MQTT broker and Node-RED. This set-up would make it easier to experiment, without the need for separate servers or services by others. The goal was to get temperature data from the sensor node via MQTT, process it with Node-RED and publish it on Freeboard (so everyone can watch the temperature in a webbrowser). Since few people were familiar with Docker it took quite some time to get it working for the workshop attendees: In the workshop after we finally got the whole chain working. 
[more info and part of presentation and code can be found on…]