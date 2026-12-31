# Design

### Main Form

- Presents the application main window.
- Manages the storage and retrieval of main window settings.
- Initiates page setup and print handling.
- Invokes and responds to the Options Dialog (with the chart options UI).
- Invokes About dialog.
- Handles other menu items and controls - view selection, export HTML.
- Contains the Year Chart Host instance which is used to display the chart and for printing the chart.
- Initialises the host class page settings for the session.

### Year Chart Model

- Holds the data underlying the chart - a collection of days generated from the specified date range, and cells for headings, extra rows/columns and empty days (fillers at the top or bottom of the month when aligned to days of the week).
- Each cell has a type and may include a number (date) or text (label).
- The model provides derived values to assist layout - number of months, days, columns, rows, etc.

### Year Chart Host

- Provides a container host for the chart.
- Handles the switch between stretch view and print view.
- For print view, draws the page as a rectangle with shadow, then renders the chart onto the page.
- Handles pan and zoom of the print view.
- Handles mouse events for the hosted area.

### Year Chart Panel

- This component draws the chart in the place provided by the host.
- Has a push pull relationship with the model.  
- Closely tied to the Year Chart Layout.

### Year Chart Layout

- Handles the calculations for the layout.