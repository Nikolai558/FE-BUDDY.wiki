# **MANUAL _(work in progress)_**
## ABOUT
**FE-BUDDY**

_"A Virtual Air Traffic Control Facility Engineer’s Emotional Support Program"_

FE-Buddy (FEB) assists Virtual ARTCC Facility Engineers with with tasks such as converting:

* FAA National Airspace System Resource (NASR) Data to formats that may be used by Virtual RADAR Clients on the VATSIM network for free up to 28 days prior to an AIRAC effective date.
* FAA FOIA RADAR Video Map .DAT files into .SCT2 files.
* .SCT2 files into .DXF files, and vice versa.
* .SCT2 files into KML (GoogleEarth) files.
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

## 03MAY2022 [URGENT]
* Test Urgent Flag

## 02MAY2022 [IMPORTANT]
* Test Important Flag

## 01MAY2022
* We have a News page!