# **MANUAL _(work in progress)_**
## ABOUT
**FE-BUDDY**

_"A Virtual Air Traffic Control Facility Engineer’s Emotional Support Program"_

FE-Buddy (FEB) assists Virtual ARTCC Facility Engineers with with tasks such as converting:

* FAA National Airspace System Resource (NASR) Data to formats that may be used by Virtual RADAR Clients on the VATSIM network for free up to 28 days prior to an AIRAC effective date.
* FAA FOIA RADAR Video Map .DAT files into .SCT2 files.
* .SCT2 files into .DXF files, and vice versa.
* .SCT2 files into .KML (GoogleEarth) files.
* 3-Letter Identifiers/Telephony Data from the FAA 7340.2 HTML document into helpful alias commands.
* d-TPP Metafile data into a list of publication changes per ARTCC, along with creating other helpful resources.

## GET AIRAC DATA

FEB will download, parse, and format FAA AIRACA data for FE's to use in their monthly updates.
### NASR DATA

In order to create the appropriate radar client facility files, the program will retrieve the following .txt files from the FAA NASR Page, parse, and export it:
* Airports and Other Landing Facilities (APT)
* ARTCC Boundary Descriptions (ARB)
* ATS Non-Regulatory Airways (ATS)
* Navigation Aids (NAV)
* Regulatory Airways (AWY)
* Standard Terminal Arrival / Standard Instrument Departure (Complete Set) (STARDP)
* Weather Reporting Locations (WXL)
* Now utilizes a [different source](https://w1.weather.gov/xml/current_obs/index.xml) than NASR  that is more directly aligned with VATSIM needs.

### OUTPUT FILES
![image](https://user-images.githubusercontent.com/63331106/182260349-2b7b46c6-e27c-4168-a61f-dbc509a801be.png)

#### FE-BUDDY_LOG.txt

This file may serve useful to the developers in the case of program issues. Please send this file with your bug report.
![image](https://user-images.githubusercontent.com/63331106/182260700-ebb93ffc-f6d6-4f73-b4ff-cbb6e972fbb3.png)


#### ALIASES
![image](https://user-images.githubusercontent.com/63331106/182260789-caab5b9f-d9ae-4109-8996-e1df6f0b3ecd.png)

##### AWY_ALIAS.txt
![image](https://user-images.githubusercontent.com/63331106/182260896-03ad4359-71df-44d3-9e89-8bc0dbd4d4fa.png)

##### IAP_Fixes_Alias.txt
![image](https://user-images.githubusercontent.com/63331106/182261847-d8cd5852-488a-41e3-b7fa-5a9b494ec0e2.png)


#### In-Scope Reference (ISR)
The vZLC ARTCC In-Scope Reference (ISR) system was based off of a system that PilotEdge uses that was further expanded by Kyle Sanders in 2016.  
The goal behind ISR is allowing a controller to get as much data as possible about any particular aspect of the airspace without having to leave the “Scope” to get the data.  
The ISR utilizes the common Virtual RADAR Client Alias technology to send a predefined “message” to position that doesn’t exist such as “FAA_ISR” and the message sent would be seen in the senders comms panel for reference.

##### ISR_APT.txt
![image](https://user-images.githubusercontent.com/63331106/182262109-3da41714-d408-4057-8f47-2892c57eb94d.png)
![image](https://user-images.githubusercontent.com/63331106/182262137-2d93bdc8-500d-41ff-b484-880f55b412c3.png)

##### ISR_NAVAID.txt
![image](https://user-images.githubusercontent.com/63331106/182262184-271b885d-e9a2-4e1b-a271-16acde69f632.png)
![image](https://user-images.githubusercontent.com/63331106/182262202-63f87149-26f0-41aa-b65a-a2b4cf08f01b.png)











## CREDITS
* Nikolas Boling - Primary Developer/Programmer
* Kyle Sanders - Concept Design; Original Author
* John Lewis - Icon/Logo Design
* Chris James - Program Name
* Cian Ormond - dotNET 6 Conversion Assistance
* Caelan Sayler - dotNET 6 Conversion Assistance / Clowd.Squirrel Development
* Ian Drake - FAA FOIA RVM Conversion source code reference




***

# **NEWS**
## 25JUL2022
* Feature in development: Convert your .KML (GoogleEarth) back to .SCT2

## 16JUL2022
* New releases and support will pause no later than 10AUG2022 for a few months, as the primary developer (Nikolas Boling) will be attending the FAA Academy to pursue his career as an Air Traffic Controller. We wish him the best of luck!
  * Please continue to file bug reports and feature requests, as Nikolas intends to pick development back up as soon as he can after settling into his facility.

## 03MAY2022 [URGENT] -test
* Test Urgent Flag

## 02MAY2022 [IMPORTANT] -test
* Test Important Flag

## 01MAY2022
* We have a News page!