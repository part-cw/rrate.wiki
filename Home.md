# Application: [RRate](../blob/master)
See our [research website](https://bcchr.ca/dhil/our-research/past-projects/respiratory-rate-counter-rrate-app) for more information about this project, including links to download the app, our publications, information on the algorithm used, and the study data.

RRate - an app for measuring and confirming respiratory rate. 

## Accessing the REDCap Settings
This version of RRate ensures data security by keeping the REDCap settings password-protected. If you are using RRate as part of an ongoing research project, please contact the Institute for Global Health at part.cw@gmail.com to gain access to the password. 

## Uploading data to REDCap
You will need a REDCap project with an instrument with exactly the following text fields:

| Field | Description |
|-------|-------------|
| `rrate_rate` | The recorded respiratory rate, rounded to the nearest integer. The rrate_rate field can have validation integer. |
| `rrate_time` | The time at which the data was uploaded to REDCap. The rrate_time field can have validation Datetime w/ seconds (Y-M-D H:M:S) |
| `rrate_taps` | A list of tap times separated by semicolons. The first value is the date and time of the first tap; the remaining values are the seconds elapsed since the first tap. This field should be a Notes field. |

Remember that if your project is longitudinal, you will need to designate the instrument for the event you wish to record in `Project Settings > Define your events and designate instruments for them > Designate Instruments for My Events`.

### REDCap settings

You will find all REDCap settings in the configuration settings, which can be accessed using an admin password via the general settings. In the configuration settings, there is an option to save data to upload to REDCap. Checking the top checkbox will reveal a form that needs to be filled out. Below are descriptions of the required fields.

<img width="437" height="524" alt="Screenshot 2025-07-11 at 3 31 59 PM" src="https://github.com/user-attachments/assets/159bd1ec-07b7-410f-8f63-b74e41fcbe7f" />

| Field | Description |
|-------|-------------|
| URL   | The path to your REDCap application API with slashes. For instance, if your REDCap application frontend can be found at https://rc.bcchr.ca/redcap/, then the URL is likely to be at `https://rc.bcchr.ca/redcap/api/`.|
| API Token | The token that can be found on the API page under Applications in the project sidebar. It is a string of 32 alphanumeric characters. If you do not see "API" listed in the sidebar, you do not have User Rights to use it. If you do see API listed, you may still need to request for a token on the API page. |
| Longitudinal project? | If your REDCap project is longitudinal, as set in `Project Setup > Main project settings > Use longitudinal data collection with defined events?`, please check this checkbox. |
| Event | The event for which you wish to record data. The instrument containing the three `rrate` fields must be configured for this event. This textbox is required only for longitudinal projects. Event names can be viewed at `Project Setup > Define your events and designate instruments for them > Define My Events`, and often follow the format `example_event_name_1_arm_1` (if the event is named "Example Event Name" and has one arm). |
| Repeatable events? | If the event for which you are recording is repeatable, please check this checkbox so that all data will be recorded to separate instances of this event. Repeatable events or instances can be turned on at 'Project Setup > Enable optional modules and customizations > Repeatable instruments and events'.
| Repeatable instruments? | If the instrument containing the three `rrate` fields is repeatable in the event for which you are recording, please check this checkbox so that all data will be recorded to separate instances of the instrument in the event. |
| Instrument | The instrument containing the three `rrate` fields. Because field names are unique across a project, there is no need to provide the name of the instrument; however, if your instrument is repeatable, the name is required to find the next available instance index. This textbox is therefore required only when repeatable instruments has been checked. The instrument names can be viewed at `Project Setup > Design your data collection instruments > Online Designer` and follow the format `example_instrument_name` (if the instrument is named "Example Instrument Name"). |
| Upload all on save? | If checked, you will be able to upload individual records after taking a measurement when pressing save (see below for screenshots). Otherwise, once you have saved some data, a red Upload button will appear in the general settings, and can be pressed to upload the data and erase it from local memory once the upload succeeds. |

<img width="271" height="400" alt="Screenshot 2025-07-11 at 3 52 53 PM" src="https://github.com/user-attachments/assets/14699603-9b40-4533-9ad9-73509e1bc203" /> 
<img width="271" height="400" alt="Screenshot 2025-07-11 at 3 55 01 PM" src="https://github.com/user-attachments/assets/c7d44d85-bdad-4435-8be7-85c68e228a5b" />
<img width="542" height="207" alt="Screenshot 2025-07-14 at 3 51 45 PM" src="https://github.com/user-attachments/assets/cb3c2282-96a5-4b08-9d76-4e8d808714af" />

<br> <br>
For example, with the following settings, if I want to upload to Evaluation 1, I will need to provide the event name `evaluation_1_arm_1` and check the repeatable events box; if I want to upload to Evaluation 2 or 3, I will need to provide the event name, check the repeatable instruments box, and provide the instrument name `rrate_test`. Of course, it is not possible to check the repeatable instruments and events checkboxes simultaneously. 

<img width="806" height="145" alt="Screenshot 2025-07-11 at 3 57 19 PM" src="https://github.com/user-attachments/assets/72441870-0ea3-4807-bb50-457f17dcb02c" />

### Saving data for REDCap

If you have checked the upload to REDCap box, after you have taken a respiratory rate measurement and pressed the yes button, you will be taken to the REDCap save page. Here, enter a numerical record number (i.e. study ID, patient number, etc.) and press the Save button to save your data to disk. If you have checked the upload on save option in the settings, you will have the option to upload your data to REDCap. 

<img width="271" height="400" alt="Screenshot 2025-07-11 at 3 52 53 PM" src="https://github.com/user-attachments/assets/14699603-9b40-4533-9ad9-73509e1bc203" /> 

### Uploading data to REDCap

When you press the Upload button, the screen will display a response displaying the status of the upload. If the upload was successful, you will see the message in the first screenshot below; if the upload had failed, the message in the second screenshot will appear, in addition to a specific description of the error in the console; if there are no saved measurements in the local device storage, then the message in the third screenshot will appear. There are many reasons why an upload may have failed; make sure that your fields are all correct and properly formatted (no trailing spaces, URL begins with a leading forward slash, correct name of the repeatable instrument, etc.), and that you have checked the appropriate checkboxes in terms of being a longitudinal or repeatable project.

Note that if you don't check repeatable events or instruments when your event or instrument is repeatable, it will upload only the latest data for each record number to the very first instance and overwrite it, and if you check repeatable events or instruments when it is not repeatable, the upload will fail.

<img width="520" height="225" alt="Screenshot 2025-07-14 at 3 53 16 PM" src="https://github.com/user-attachments/assets/9b0e4de1-606f-40e6-af0a-925b8e84079d" /><br>
<img width="520" height="225" alt="Screenshot 2025-07-14 at 3 54 37 PM" src="https://github.com/user-attachments/assets/bbd71ac6-bc94-4f75-ba02-f74bd1c1af13" /> <br>
<img width="520" height="225" alt="Screenshot 2025-07-14 at 3 53 53 PM" src="https://github.com/user-attachments/assets/97d73f77-52ed-411e-a07b-fc677b1afc9c" />

## SMART on FHIR Integration 
This version of RRate seeks to comply with the SMART on FHIR standards that currently define best practices in medical data exchange. This ensures that data from RRate is interoperable with different platforms. When sending data to an external app, RRate will log the measured respiratory rate as a Respiratory Rate Vital Signs Observation. This is a [published FHIR profile](https://www.hl7.org/fhir/resprate.html) with designated parameters. 

