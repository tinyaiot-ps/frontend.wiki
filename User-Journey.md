1. **Login** page (`/login`): The user is prompted to log in where they enter their email and password
	- Remark: A `/signup` page is currently not implemented (but the functionality is supported by the backend)
	- The user will be redirected to this page when they are not authenticated
	- Attention! Authentication is checked in `/app/layout.tsx` by checking whether the a token is present. This is a bit unsafe, as it is not checked, whether the token is actually valid. However, the token is checked when making a request to the backend, so no sensitive information is leaked. The only disadvantage is that the user is not directed back to the _Login_ page.
1. **Projects (Overview)** (`/projects`): The user is presented with the projects they are part of, which they can navigate to by clicking on the corresponding button
	- The URL for a specific project is determined by the `cityName` and `projectType` in the following way: `/<cityName>/<projectType`
	- The URL `/projects/<cityName>` itself is not intended and redirects to the _Projects (Overview)_ page
	- `projectType` is one of: `noise`, `trash`
2. **Overview (Trash)** (`/projects/<cityName>/trash`): The user is presented an overview of the trashbin situation
	- Remark: The information displayed currently is mocked (the functionality is also _not_ supported by the backend yet)
3. **Map** (`/projects/<cityName>/trash/map`): Trashbins are shown on a map. When hovering over a trashbin its name, current fill level, battery level, signal strength, and image are shown. When clicking on the trashbin or its popup, one is redirected to the _Trashbins (Detail)_ page
4. **Route Planning** (`/projects/<cityName>/trash/route`) Here, a route for the drivers can be planned. Trashbins are selected for the route by clicking on them. Two modes of presentation are available: Map view (presentation similar to _Map_ page), and Table view (presentation similar to _Trashbins (Overview)_ page). The optimized route can be displayed, exported to Google Maps, and assigned. Assigned bins will not be shown in the _Route Planning_ page anymore (but still in the _Map_ page), and "Assigned" will be set to `true` on the _Trashbins (Overview)_ page. After the driver has emptied the bins (or if there was a mistake), all bins can be manually unassigned.
	- Attention! For the route optimization to be usable in production, we need to host our own OSRM server. The demo server, which is currently in use can only be used for demo purposes.
	- Remark: The automatic detection of when bins were emptied is not yet implemented in the backend.
	- Remark: Assigning to different drivers is supported by the backend, but implemented as a boolean variable in the frontend.
5. **Trashbins (Overview)** (`/projects/<cityName>/trash/trashbins`): Presents up-to-date data of all trashbins. The table can be searched, sorted by any column, and exported to CSV format. Clicking a row of a trashbin redirects to the _Trashbins (Detail)_ page.
6. **Trashbins (Detail)** (`/projects/<cityName>/trash/trashbins/<trashbinIdentifier>`): Presents general data of the trashbin, as well as historic data of its fill and battery level (either via a line chart or a table)
	- Remark: The creation of trashbins via the UI is currently not implemented (but the functionality is supported by the backend)
	- The information of the trashbin can be edited via the `/projects/<cityName>/trash/trashbins/<trashbinIdentifier>/edit` page
7. **Project Settings (Trash)** (`/projects/<cityName>/trash/settings`): Here, all project-related settings can be edited. This includes:
	- Fill (and battery) level thresholds: Determine the color coding throughout the app
	- Coordinates of city center and zoom level: Determine the map displayed on the _Map_ and _Route Planning_ page
	- Coordinates of depot: Start and end of route, planned via the _Route Planning_ page
	- Fill level interval: Over how many hours the fill level change will be computed (not used yet!)
8. **Overview (Noise)** (`/projects/<cityName>/noise`): Line chart showing the dBFS (decibels relative to full scale) recorded by the microphone. When hovering over a point, the confidence of the TinyML model running on the microphone is shown. Points are classified as irregularities (and shown in red), when they are above the custom set threshold and confidence.
9. **Project Settings (Noise)** (`/projects/<cityName>/noise/settings`): Here, all project-related settings can be edited
10. **Account Settings** (`/settings`): Option to log out
	- Remark: Currently no settings are implemented, but one could implement a dark/light theme option, localization (english / german), and the option to reset the password