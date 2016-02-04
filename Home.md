# Function

The BarcodeScannerAddon is an addon for the [MyHealthAssistant](https://github.com/myHealthAssistant-tudarmstadt/myHealthHub). At the first startup the app requires the user to enter a ID and a survey run time in days. As soon as the ID was entered the app provides to different functions to collect data. 

## 1. Drinks

The users can record what kind of beverages they consume. This contains the following data:
* Beverage (chose from list)
* ID
* Date
* Time
* Coordinates(optional)
* Barcode(optional)
* Amount(for specific drinks)

## 2. Survey

The app will seven times daily send an notification to fill out a survey for the amount of days entered at the runtime. The survey contains the following data:
* ID
* Date
* Time
* Survey Number
* Questionnaire(6)
* Question
* Answer

This data is send to the MyHealthHub app from [MyHealthAssistant](https://github.com/myHealthAssistant-tudarmstadt/myHealthHub). The App itself does not storage anything except of the ID and the runtime
