_This page is a content-driven mockup of what the Sondehub recovery reporting page should include. Styling and layout is very much up for discussion. This follows on from the issue here: https://github.com/projecthorus/sondehub-infra/issues/33_

# You found a Radiosonde!
Radiosondes are meteorological instruments used to sample the upper atmosphere, providing data that supports atmospheric weather models, and hence weather predictions. They are launched all around the world at regular (often 12 hourly) intervals, and land in all sorts of places!

This page allows you to report the recovery (or failed recovery) of a radiosonde, which assists:
* Other Radiosonde hunters, so they know not to go looking for a radiosonde that has already been recovered.
* Weather bureaus, so they know the spread of radiosonde landings from a particular launch site.

_NOTES: When the page is loaded, only Step 1 is visible below. As the user performs actions, further steps are revealed, prompting the user to supply more data._

## Step 1 - What kind of Radiosonde?
Click on the radiosonde type that best matches what you have found:



RS41 | DFM17 | LMS6 | M20
-----|-------|------|----
RS92 | DFM09 | iMet-4 | M10
iMS-100 | MRZ | iMet-54 | Other


_NOTES: The above table should actually be a grid of images, one of each radiosonde. Hover-over brings up a popup showing the full Radiosonde Manufacturer / Type (e.g. Vaisala RS41)_

_User clicks on radiosonde type. The image style is changed to indicate selection. Step 2 section is then made visible._

## Step 2 - Serial Number Entry

Enter the Serial Number of the radiosonde here:

(Entry box goes here)

('Lookup' Button).

_NOTES: Depending on the selection made above, an info section should appear here providing details on where to find the serial number on the selected radiosonde type. This will be an image with some supporting text. When the user presses the Lookup button, the serial number is validated first using a regex and the user is notified if it doesn't match the expected serial format. If that passes, the serial number is looked up in the SondeHub database (Using the `https://api.v2.sondehub.org/sonde/<serial>` API). Steps 3 and 4 become visible._

## Step 3 - Location
_NOTES: This section consists of a small map showing the last observed position of the radiosonde (or null island if no info is available). To the right of the map are entry boxes for latitude and longitude. The user can either drag the sonde landing icon around to mark the actual landing position, or enter the lat/lon in directly. It should also have a 'Use my location' option, to use the users device location._


## Step 4 - Recovery Details
Please provide any additional details about the recovery:
* Was the recovery successful? YES / NO
* Did the radiosonde have any extra payloads attached to it? YES / NO
  * Please provide details of the extra payloads: (Free-text field - optional)
* Your Name / Callsign: (Free-text field - mandatory)
* Contact E-Mail: (Free-text field - optional)
* Any other recovery notes: (Free-text field - optional)

(Re-Captcha?)

(Submit button)

_NOTES: The recovery report is submitted using the /recovered SondeHub API. This will return information such as if the sonde has already been marked recovered, which will need to be displayed somehow._