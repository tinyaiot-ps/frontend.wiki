# `localStorage`
- Used to store data on the client side
- `authToken`: Sent in the `Authorization` field of the `header` in requests to the API
	- Set upon login, afterwards needed for every single query
- `projectId`: Stores the ID of the current project for further requests
- `cityName`: Used to construct the correct URL
- `projectType`: Used for conditional rendering
- `email`: Used to display email in Settings page. Better to fetch it from the backend

# Fetching Data from Backend
- All requests are made in a `useEffect` hook, which does not depend on any other state and is executed when the component mounts
- When fetching any data, the `authToken` has to be included in the request
- Data successfully fetched from the backend is stored in the component's state (via `useState`)
- The handling of responses indicating that an error occurred in the request should be improved 

# Conditional Rendering of Components
- Some components take longer when loading, e.g., because data has to be fetched from the backend. While this still takes time, the rest of the page (showing data which has already been loaded) can already be displayed. As a placeholder, the `LoadingComponent` is rendered, while the data is not fetched.
- Checking whether the data has been loaded can be done by having a `loading` state, which is initially `true` and set to `false` when the request to the backend succeeded. The loading component is then rendered via: `if (loading) return <LoadingComponent />`
- Another way is to check whether another state, which should be updated by the request, is still `null`/`undefined` and conditionally render depending on that. An example can be found in the file for rendering the _Map_ page (`/app/projects/[city]/trash/map/page.tsx`), where the rendering of the _Map_ component depends on the existence of `centerCoordinates`, `initialZoom`, `fillThresholds`, and `batteryThresholds`, which are set after querying the values from the backend.

# Tooltips
- Tooltips contain additional information which appears when hovering over a specific area
- They are implemented via giving the CSS class `info-tooltip` to the element which the user can hover over, and the class `info-tooltip-text` to the element which should be shown on hover
- For graphics, the class `chart-tooltip` is used, which is styled a bit differently

# Graphics
- The `LineChart` and `NoiseChart` commponent are structured very similarly
	- They define a D3 chart, which is rendered as an SVG element
	- The yAxis is "detached" so that it is visible regardless of the scroll of the graphic
	- The graphic is scrolled to the right (newest data), when it is mounted
	- Dynamic loading of data is not supported, we always fetch the whole history
- The `Heatmap` component is implemented as a React component which was inspired by https://www.react-graph-gallery.com/heatmap
	- `HeatmapFillLevel` and `HeatmapBatteryLevel` are only used for generating different mock data, so they will be obsolete, when the real data is fetched from the backend