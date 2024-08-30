This section gives a brief overview of all subpages that were implemented, what they were used for, and what can still be improved. The figure gives an overview of how the user navigates and which subpages exist.

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/00_FrontendStructure.png" height="150px"/>

## 1. **Login** page (`/login`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/01_LoginPage.png" height="400px"/>

The user is prompted to log in by providing their email and password. The user will be redirected to this page when they are not authenticated.
Remark: A `/signup` page is currently not implemented (but the functionality is supported by the backend).
Attention: Authentication is checked in `/app/layout.tsx` by checking whether the a token is present. This is a bit unsafe, as it is not checked, whether the token is actually valid. However, the token is checked when making a request to the backend, so no sensitive information is leaked. The only disadvantage is that the user is not directed back to the *Login* page.

## 2. **Projects (Overview)** (`/projects`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/02_ProjectsOverview.png" height="400px"/>

The user is presented with the projects they are part of, which they can navigate to by clicking on the corresponding button. The URL for a specific project is determined by the `cityName` and `projectType` in the following way: `/<cityName>/<projectType>`. The URL `/projects/<cityName>` itself is not intended and redirects to the *Projects (Overview)* page. The attribute `projectType` is one of `trash` and `noise`.

## 3. **Overview (Trash)** (`/projects/<cityName>/trash`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/03_OverviewTrash.png" height="400px"/>

The user is presented an overview of the trashbin situation. Remark: The information displayed currently is mocked (the functionality is also *not* supported by the backend yet).

## 4. **Map** (`/projects/<cityName>/trash/map`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/04_Map.png" height="400px"/>

All trashbins which are part of the project are shown on a map. When hovering over a trashbin its name, current fill level, battery level, signal strength, and image are shown. When clicking on the trashbin or its popup, one is redirected to the *Trashbins (Detail)* page.

## 5. **Route Planning** (`/projects/<cityName>/trash/route`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/05_RoutePlanning_Map.png" height="400px"/>

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/05_RoutePlanning_Table.png" height="400px"/>

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/05_RoutePlanning_Export.png" height="400px"/>

A route for the drivers can be planned. Trashbins are selected for the route by clicking on them. Two modes of presentation are available: Map view (presentation similar to *Map* page), and Table view (presentation similar to *Trashbins (Overview)* page). The optimized route can be displayed, exported to Google Maps, and assigned. Assigned bins will not be shown in the *Route Planning* page anymore (but still in the *Map* page), and "Assigned" will be set to `true` on the *Trashbins (Overview)* page. After the driver has emptied the bins (or if there was a mistake), all bins can be unassigned manually.
Attention: For the route optimization to be usable in production, we need to host our own OSRM server. The demo server, which is currently in use, can only be used for demo purposes. Remark: The automatic detection of when bins were emptied is not yet implemented in the backend. Remark: Assigning to different drivers is supported by the backend, but implemented as a boolean variable in the frontend.

## 6. **Trashbins (Overview)** (`/projects/<cityName>/trash/trashbins`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/06_TrashbinsOverview_Sorted.png" height="400px"/>

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/06_TrashbinsOverview_Filtered.png" height="400px"/>

Presents up-to-date data of all trashbins including name, location, fill level, battery level, and signal strength. The table can be searched, sorted by any column, and exported to CSV format. Clicking a row of a trashbin redirects to the *Trashbins (Detail)* page.

## 7. **Trashbins (Detail)** (`/projects/<cityName>/trash/trashbins/<trashbinIdentifier>`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/07_TrashbinsDetail.png" height="400px"/>

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/07_TrashbinsEdit.png" height="400px"/>

Presents general data of the trashbin, as well as historic data of its fill and battery level (either via a line chart or a table). Remark: The creation of trashbins via the UI is currently not implemented (but the functionality is supported by the backend). The information of the trashbin can be edited via the `/projects/<cityName>/trash/trashbins/<trashbinIdentifier>/edit` page.

## 8. **Project Settings (Trash)** (`/projects/<cityName>/trash/settings`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/08_ProjectSettingsTrash.png" height="400px"/>

Here, all project-related settings can be edited. This includes: (1) fill (and battery) level thresholds, which determine the color coding throughout the app, (2) coordinates of city center and zoom level, which determine how the map is displayed on the *Map* and *Route Planning* page, (3) coordinates of depot, which represent the start and end of the route that can be planned via the *Route Planning* page, (4) fill level interval, over how many hours the fill level change will be computed (not used yet).

## 9. **Overview (Noise)** (`/projects/<cityName>/noise`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/09_OverviewNoise.png" height="400px"/>

Line chart showing the dBFS (decibels relative to full scale) recorded by the microphone. When hovering over a point, the confidence of the TinyML model running on the microphone is shown. Points are classified as irregularities (and shown in red), when they are above the custom set threshold and confidence.

## 10. **Project Settings (Noise)** (`/projects/<cityName>/noise/settings`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/10_ProjectSettingsNoise.png" height="400px"/>

Here, all project-related settings can be edited, including the active time interval (not used yet), noiseThreshold and confidenceThreshold.

## 11. **Account Settings** (`/settings`)

<img src="https://github.com/tinyaiot-ps/frontend/blob/main/wiki/11_AccountSettings.png" height="400px"/>

This page provides the option to log out. Remark: Currently no account settings are implemented, but one could implement a dark/light theme option, localization (english / german), and the option to reset the password.