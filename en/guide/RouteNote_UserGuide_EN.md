---
layout: default
title: User Guide
---

# RouteNote User Guide

## Table of Contents

1. [Introduction](#1-introduction)
2. [Main Screen](#2-main-screen)
3. [Recording a Route](#3-recording-a-route)
4. [Adding Notes (Pins)](#4-adding-notes-pins)
5. [Route List](#5-route-list)
6. [Route Overview and Details](#6-route-overview-and-details)
7. [Editing Notes](#7-editing-notes)
8. [Attaching Photos](#8-attaching-photos)
9. [Manual Route Creation](#9-manual-route-creation)
10. [Area Creation](#10-area-creation)
11. [Administrative Boundaries](#11-administrative-boundaries)
12. [Merging Routes](#12-merging-routes)
13. [Splitting a Route](#13-splitting-a-route)
14. [Search and Filters](#14-search-and-filters)
15. [Color Filters](#15-color-filters)
16. [Arrival Notifications](#16-arrival-notifications)
17. [Exporting Data](#17-exporting-data)
18. [Importing Data](#18-importing-data)
19. [Statistics](#19-statistics)
20. [Settings](#20-settings)
21. [RouteNote Plus Features](#21-routenote-plus-features)
22. [Troubleshooting](#22-troubleshooting)

---

## 1. Introduction

RouteNote is a GPS-based tracking and note management app. You can record your movement in real time while leaving color-coded pins, notes, and photos at any location on the map. After recording, you can review each route in detail with graphs of altitude, speed, and location accuracy. Use it for managing client visits, recording trips and hikes, checking delivery routes, and more.

---

## 2. Main Screen

When you launch the app, a full-screen map powered by Apple Maps is displayed. On iPhone you can also use the app in landscape orientation (you can turn this on or off with “Landscape” in [Settings](#20-settings)). In landscape, the log panel is displayed on the left side of the screen.

### Interface Components

**Top area**
- **User Tracking Button** -- Keeps the map centered on your current location. Each tap cycles through “No Tracking → Follow → Follow with Heading”.
- **Compass** -- Appears when the map is rotated. Tap it to reset the map to north-up.
- **2D Button** -- Appears when the map is tilted in 3D. Tap it to return to a flat 2D view.
- **Map Type Button** -- Switches between Standard, Satellite, and Hybrid. Satellite and Hybrid are Plus features.
- **Info (i) Button** -- Opens the Settings screen.

**Bottom toolbar**
- **Routes** -- Opens the list of saved routes.
- **Tracking** -- Starts GPS route recording.
- **Finish** -- Saves and ends the route being recorded.
- **New note** -- Adds a pin at your current location or at a position you choose (available only while recording).
- **New route** -- Creates a route manually, merges routes, or splits a route.

### While Recording

While recording, “Recording track [title]” is displayed at the top of the screen. Tap it to check the distance traveled so far.

### Log Panel

The pins (notes) of the route shown on the map are listed in the panel at the bottom of the screen (on the left in landscape). Tap the title of the panel to display this menu:

- **Move** -- Switches to another route shown on the map.
- **Overview** -- Opens the overview screen of the route ([Route Overview and Details](#6-route-overview-and-details)).
- **Details** -- Opens the details screen of the route (Plus).

---

## 3. Recording a Route

### Starting a Recording

1. Tap **“Tracking”** on the bottom toolbar.
2. A dialog asks for the route title. Enter a title and tap “OK”.
3. GPS recording begins. Depending on your settings, a pin is added automatically at the starting point.
4. Your path is drawn on the map in real time as a blue line.

### While Recording

- The distance traveled is displayed in real time (meters or miles).
- You can add note pins (see below).
- Recording continues even when the app is in the background.

### What Is Recorded

A new location is recorded each time you move a certain distance from the previously recorded location. You can change this distance with “Recording distance” in [Settings](#20-settings).

Along with the coordinates, each location stores the time, altitude, speed, direction of travel, and location accuracy. These are used for the graphs on the [details screen](#details-screen-plus).

### Stopping a Recording

1. Tap **“Finish”**.
2. A confirmation dialog appears. Tap “Save and stop” to save the route and end the recording (“Save only” saves it and keeps recording; “Stop only” ends without saving).
3. Depending on your settings, a pin is added automatically at the arrival point.
4. After saving, you are asked whether to display the recorded route on the map.

### Temporary Save

Long-press the stop button to save the data recorded so far without ending the recording. The temporary data is discarded when you stop normally.

---

## 4. Adding Notes (Pins)

Tap **“New note”** during recording to display the following menu.

### Note Types

**Text notes**
- **“Note (Photo)”** -- Creates a note at your current location with text, photos, and a color.
- **“Free location”** -- A crosshair is shown on the map so you can place a note anywhere. Scroll the map to align the crosshair with the position you want, then tap “Add here”. To use this, turn on “Specify drop position of memo” in Settings > Route recording (Plus).

**Color pins (quick add)**
Quickly add a color pin at your current location without entering any text.

| Color | Free | Plus |
|---|:---:|:---:|
| Green | ✓ | ✓ |
| Yellow | ✓ | ✓ |
| Red | ✓ | ✓ |
| Blue | ✓ | ✓ |
| Orange | ✓ | ✓ |
| Purple | ✓ | ✓ |
| Cyan | - | ✓ |
| Brown | - | ✓ |
| Magenta | - | ✓ |

You can give each color a custom label in Settings (for example, “Visited” or “Revisit”).

---

## 5. Route List

Tap **“Routes”** on the bottom toolbar to display the list of saved routes.

### Sections

The list is divided into three sections.

| Section | Content |
|---|---|
| Tracks | Routes actually traveled and recorded with GPS |
| Planned routes | Routes created manually |
| Planned areas | Areas (polygons) created manually |

### Display Modes

Use the file button at the top left to switch the display mode.

- **All** -- Shows all routes (three sections)
- **Bookmarks** -- Shows only bookmarked routes
- **History** -- Shows recently viewed routes
- **Filter (routes/areas)** -- Narrows the list by conditions you specify
- **Filter (pins)** -- Narrows the list by pin text or address (Plus)

### Sorting

The following sort orders are available from the file button.
- Date descending (newest first, default)
- Date ascending (oldest first)
- Title descending
- Title ascending

### What Each Row Shows

- Title (“No title” if not set)
- Date and time, and the address of the starting point
- A bookmark mark (if bookmarked)
- A check mark when selected (red: active display, default color: passive display)

### Swipe Actions

**Swipe left (right to left)**
- **Delete** -- Permanently deletes the route (its photos and notifications are also deleted).
- **Duplicate** -- Duplicates all data of the route, including notes and photos.

**Swipe right (left to right)**
- **Bookmark** -- Adds the route to or removes it from the bookmarks.

### Other Operations

- **Import...** -- Imports route data from a file (Plus).
- Tap a route to display its line and note pins on the map.
- Tap the info button (i) at the right end of a route to display a menu with **“Overview”** and **“Details”**.

---

## 6. Route Overview and Details

You can open the **“Overview”** and **“Details”** of a route from the info button (i) in the route list, or from the title of the log panel on the main screen.

| Screen | Content | Version |
|---|---|:---:|
| Overview | View and edit the title, dates, addresses, distance, and comment; reorder notes; export | Free / Plus |
| Details | Check altitude, speed, and location accuracy at each recorded location in graphs; delete a range | Plus |

### Overview Screen

| Item | Content |
|---|---|
| Title | The route title (editable) |
| Start time | Date and time when recording started |
| End time | Date and time when recording ended |
| Start address | Address of the starting point (can be reloaded or edited) |
| End address | Address of the arrival point (can be reloaded or edited) |
| Duration | Time elapsed from start to end |
| Distance | Distance traveled (meters or miles) |
| Comment | A comment on the route |

**Map display**
- The route is displayed on the map as a polyline.
- An area is displayed as a filled polygon.
- Each note pin is displayed as a color marker.

**Operations**
- **Edit** -- Change the title.
- **Comment** -- Add or edit a comment on the route.
- **Sort notes** -- Drag to change the display order of the notes.
- **Export** -- Send the route data in RNOTE / JSON / GPX / text format.

### Details Screen (Plus)

The map fills the screen, and the graph shows how things changed at each recorded location. The graph is displayed at the bottom of the screen in portrait, and on the left side in landscape.

> **Notes**
> - “Details” is not available for planned routes and planned areas (the menu item is disabled).
> - “Details” is not available for routes that have no time information recorded. This applies to routes recorded before version 3.8.1 and routes imported from files in an old format.
> - If you have not purchased Plus, a purchase screen is displayed when you open “Details”.

**Reading the graph**

- The horizontal axis is the time elapsed since the recording started.
- A fixed line (the center line) is at the center of the graph. The position it points to is shown on the map as a **highlight**. The arrow in the highlight shows the direction of travel at that position.
- The date and time are displayed above the center line, and the time elapsed since the start is displayed below it.
- Each tap on the title at the top left switches the type of graph.

| Graph | Content |
|---|---|
| Altitude | Changes in elevation (line graph). Unit: m / ft |
| Speed | Changes in speed (bar graph). Unit: km/h / mph |
| Accuracy | Size of the location error (bar graph). Smaller values are more accurate |

Units follow “Distance unit” in Settings.

While “Accuracy” is displayed, the range of the location error is shown around the highlight as a light blue circle.

**Graph operations**

| Operation | Action |
|---|---|
| Drag | Moves the graph left and right to move the highlight |
| Pinch | Zooms the graph in and out around the center line |
| Double-tap | Resets the zoom so that the whole route fits |
| ◀ / ▶ | Moves to the previous / next recorded location (press and hold to keep moving) |

**Markers in the graph**

- Light gray band -- A stretch where the value shown in the current graph could not be obtained (for example, no altitude or no speed).
- Gray highlight -- You are in a stretch where recorded locations are far apart. This position is an estimate interpolated from the locations before and after it.

**Menu (“…” at the top right of the graph)**

- **Follow** -- When on, the map moves to the highlight every time the highlight moves (the zoom level and direction of the map do not change).
- **Delete range** -- Deletes part of the route (see below).

### Deleting Part of a Route (Delete range)

You can remove unwanted parts later, such as a detour or a stretch with a poor GPS signal.

1. Choose **“Delete range”** from the “…” menu at the top right of the graph.
2. Move the graph so that the center line is at the **start** of the range to delete, then tap **“Set”**.
3. Next, move the center line to the **end** of the range and tap **“Set”**. The selected range is shown in red on the graph and on the map.
4. Tap **“Done”** and confirm the deletion in the dialog. To choose the range again, tap “Set” once more.
5. If there are pins in the range, choose whether to **“Delete pins too”** or **“Keep pins”**.

**Notes**

- The route before and after the deleted range is connected directly. This cannot be undone.
- While you select a range, pins inside the range are enlarged and pins outside are dimmed. Whether a pin is in the range is decided by the time it was added (pins added after recording are not treated as inside the range).
- If you choose “Delete pins too”, the photos, text, and arrival notifications of those pins are also deleted.
- A route that is being recorded cannot be edited.
- The route needs at least 3 recorded locations, and you must select a range that leaves at least 2 locations.
- If the start or end point changes, the address is fetched again.

---

## 7. Editing Notes

Tap a note pin on the map, then tap the info button on the callout to open the note edit screen.

### Editable Items

- **Text** -- Edit the body of the note.
- **Color** -- Choose from 9 colors (6 in the free version).
- **Address** -- Reload the automatically obtained address, or edit it manually with Plus.
- **Photos** -- Attach photos from the camera or photo library (up to 4; the second and later photos require Plus).

### Other Operations

- **Delete** -- Deletes the note.
- **Arrival notification** -- Set a notification to be received when you approach the location of the note.
- **Share** -- Share the note in the following ways:
  - Open in the Maps app
  - Navigate in the Maps app (walking)
  - Share the text and photos with other apps

---

## 8. Attaching Photos

You can attach photos to each note.

### Adding Photos

Tap the image area on the note edit screen to display the following choices.

1. **Photo Library** -- Choose from photos saved on your device.
2. **Camera** -- Take a photo on the spot (pinch to zoom with Plus).

### Managing Photos

- You can attach up to **4 photos** (the second and later photos are a Plus feature).
- Tap a photo to view it full screen, and pinch to zoom.
- You can **share** or **delete** a photo from the full-screen view.
- In Settings, you can limit the photo size to “640x480” to save storage space.
- In Settings, turn on “Save it in the photo library” to also save photos you take to the Camera Roll.

---

## 9. Manual Route Creation

Besides recording with GPS, you can create a route by hand on the map.

### Steps

1. Tap **“New route” → “New route”** on the bottom toolbar.
2. The route creation screen opens.
3. Tap **“Route”**.
4. Scroll the map to align the next point with the center of the screen.
5. Add the point with one of the following buttons.
   - **“Search route”** -- Searches for a route along actual roads from the previous point and draws it.
   - **“Straight line”** -- Draws a straight line from the previous point.

### Choosing the Mode of Transport

Use the segmented control at the top to switch the mode of transport.
- **Walk** -- Searches for walking routes
- **Car** -- Searches for driving routes

### Adding Notes

You can add note pins (green, yellow, and red) while creating a route.

### Saving

Tap “Save” and enter a title to save the route as a “Route plan”.

### Referencing Existing Routes

While creating a route, you can display an existing route on the map for reference (passive display).

---

## 10. Area Creation

You can create a polygon (area) on the map to manage a specific region.

### Steps

1. Tap **“Area”** on the route creation screen.
2. Place 3 or more points with “Search route” or “Straight line”.
3. Tap **“Complete”** to connect the last point to the first and finish the polygon.
4. Enter a title and save.

Areas are saved as “Area plans” and can be used for counting pins in the statistics feature.

---

## 11. Administrative Boundaries

You can use OpenStreetMap data to automatically obtain the boundaries of administrative regions and create areas.

### How to Use

1. Tap **“Region”** on the route creation screen.
2. Center the map near the region you want.
3. Choose from the following 6 levels.

| Level | Range | Plus required |
|---|---|:---:|
| Region | Wide-area region | Free |
| Prefecture / State | Boundary of a prefecture or state | Plus |
| County | Boundary of a county | Plus |
| Municipality | Boundary of a city, town, or village | Plus |
| Ward | Boundary of a ward or district | Plus |
| Neighborhood | Boundary at the neighborhood level | Plus |

4. If multiple polygons are returned (for example, when there are outlying islands), switch between them with the previous / next buttons.
5. Tap “Save” to save the displayed area.

> **Note**: Search data is (c) OpenStreetMap contributors.

---

## 12. Merging Routes

You can combine multiple routes into one (Plus).

### Steps

1. Tap **“New route” → “Merge routes”** on the bottom toolbar.
2. Select two or more routes to merge.
3. The selected routes are previewed on the map in different colors.
4. Tap **“Merge”** to combine the tracks and notes of all the routes into one.
5. Enter a title and save.

The merged route keeps all the notes and photos of the original routes.

---

## 13. Splitting a Route

You can split one route into two at a point you choose (Plus).

### Steps

1. Tap **“New route” → “Split route”** on the bottom toolbar.
2. Select the route you want to split.
3. A crosshair appears on the map. Scroll the map to align the crosshair with the point where you want to split.
4. Tap **“Split”**, then answer **“Split the route at this point?”** to split the route into two.

The split routes are saved in the route list with “(1)” and “(2)” added to the title of the original route. The original route is kept as it is. Each note and photo goes to one of the two routes, depending on whether the recorded location closest to the note comes before or after the split point.

### Examples

- **Deleting part of a route** -- Split the route twice, before and after the part you want to remove, and delete the unwanted route (also delete the original route if you no longer need it).
- **Joining the rest again** -- Combine the remaining routes into one with [Merging Routes](#12-merging-routes).

If you only want to delete part of a route, you can also use [“Delete range” on the details screen](#deleting-part-of-a-route-delete-range).

---

## 14. Search and Filters

### Route Search

Select the filter mode on the route list screen to narrow routes by the following conditions.

- **Title** -- Text contained in the route title
- **Comment** -- Text contained in the route comment
- **Start address** -- Text contained in the address of the starting point
- **End address** -- Text contained in the address of the arrival point

You can save multiple search conditions (up to 5). Conditions are combined with OR (matching any of them), and the fields within one condition are evaluated with AND (matching all of them).

### Pin Search (Plus)

In the pin search mode, you can narrow routes by the content of their notes (pins).

- **Pin text** -- Text contained in the note
- **Pin address** -- Text contained in the address of the note

---

## 15. Color Filters

On the note list panel on the map, you can show or hide notes by color.

### How to Use

1. Tap the menu button on the note list panel on the map.
2. Select **“Color filter”**.
3. Turn each color on or off to choose which notes are displayed.
4. Use **“Show pin colors” / “Hide pin colors”** to switch all colors at once.

When a filter is active, an asterisk (*) is shown on the log title.

### Text Filter (Plus)

Select **“Text filter”** from the menu of the note list panel to filter notes by their text.

---

## 16. Arrival Notifications

You can receive a notification when you approach the location of a specific note.

### How to Set

1. Tap the **bell icon** on the note edit screen.
2. When the notification is turned on, a monitoring region with a radius of 100 m is set around the location of the note.
3. When your device enters the region, a notification arrives with a custom sound.

### Limitations

- Up to **20 locations** can be monitored at the same time.
- You can check and manage the registered notifications in Settings → “Pending arrival notifications”.

---

## 17. Exporting Data

You can export route data in four formats.

### Export Formats

| Format | Extension | Content | Plus required |
|---|---|---|:---:|
| RNOTE | `.rnote` | Compressed format (JSON + photos in a ZIP) | Plus |
| JSON | `.json` | Route, note, and photo data in JSON | Free |
| GPX | `.gpx` | GPS exchange format (compatible with other apps) | Free |
| Text | `.txt` | Route information and notes as plain text | Free |

RNOTE and JSON also include the time, altitude, speed, direction of travel, and location accuracy of each location. A route sent to another device can also show the graphs on the [details screen](#details-screen-plus). Data sent from RouteNote versions before 3.8.1 does not contain this information.

### Steps

1. Choose a format from **Settings → Data transfer**.
2. Tap the route to export.
3. If photos are included in JSON format, you can choose the image quality (high, medium, or low).
4. The share sheet appears, and you can send the data by AirDrop, email, messages, and so on.

You can also export an individual route from the [overview screen](#overview-screen).

---

## 18. Importing Data

You can import route data from other devices and other apps.

### Supported Formats

| Format | Extension | Description |
|---|---|---|
| JSON | `.json` | RouteNote JSON format |
| RNOTE | `.rnote` | RouteNote compressed format |
| GPX | `.gpx` | General-purpose GPS exchange format |

### How to Import

1. **From the Files app** -- Open a file in RouteNote from another app.
2. **Route list → Import...** -- Select a file on your device and import it.
3. **AirDrop** -- Receive it from another device with AirDrop.

Imported routes are saved with the title “Copy of: [original title]” or “Imported from [file name]”.

GPX files created by apps other than RouteNote can also be imported.

---

## 19. Statistics

### Area Statistics

Counts the pins in the selected areas by color.

1. Open **Settings → Area statistics**.
2. Check the areas you want to count.
3. “Pins in the area / all pins” is displayed for each color.

This can be used for delivery planning and sales strategy analysis.

### Route Statistics (Plus)

Counts the pins on the selected routes by color.

1. Open **Settings → Route statistics**.
2. Check the routes you want to count.
3. The number of pins is displayed for each color.

---

## 20. Settings

Open the Settings screen with the **Info (i) button** at the top left of the main screen.

### Route recording

| Item | Description |
|---|---|
| Color label settings | Set the default label name of each color pin |
| Departure pin | Automatically add a pin when recording starts (on/off) |
| Arrival pin | Automatically add a pin when recording ends (on/off) |
| Specify drop position of memo | Allows adding notes at any position with a crosshair (Plus) |
| Use location filter | Do not record old or inaccurate locations (on/off) |
| Recording distance | How far you must move from the previous location before the next one is recorded (None / 2 m / 5 m / 10 m / 20 m) |

**Recording distance**

- The default is 2 m. The shorter the distance, the more finely the route is recorded, even when you move slowly.
- “None” records about once per second. Points are also recorded while you stand still, so the track may scatter due to GPS drift.
- A change takes effect immediately, even during recording.

**Use location filter**

When on, locations that are 10 seconds old or more, and inaccurate locations (an error of more than 100 m), are not recorded. The default is off. When off, those locations are also recorded.

### Photo

| Item | Description |
|---|---|
| Photo size | Resolution of photos you take (640x480 or original) |
| Save it in the photo library | Also save photos you take to the Camera Roll (on/off) |

### Map

| Item | Description |
|---|---|
| Allow 3D map | Turn off the 3D tilt of the map (Plus) |
| Zoom in when changing pages | Zoom in when switching pages of the note list (Plus) |

### Routes

| Item | Description |
|---|---|
| Clear bookmarks | Remove all bookmarks |
| Clear history | Remove all viewing history |
| Maximum number of saves | Number of history entries to keep (free: 3, Plus: up to 10) |
| Clear all search conditions | Remove all saved search conditions |

### Landscape (iPhone only)

| Item | Description |
|---|---|
| Landscape | Switch to the landscape layout when the screen is rotated (on/off) |

### General

| Item | Description |
|---|---|
| Distance unit | Meters / miles |
| Show hints | Show hints when the app starts (on/off) |
| Support | Send an email / review / share this app |
| User Guide | Display this guide |
| Terms of Use | Display the terms of use |
| License | License information for OpenStreetMap |

### Data transfer

Export route data (RNOTE / JSON / GPX / text).

### Information

| Item | Description |
|---|---|
| Pending arrival notifications | Check and manage the registered arrival notifications |
| Area statistics | Count the pins in areas by color |
| Route statistics | Count the pins on routes by color (Plus) |

### Other routeNotes

Shows information about the other version of the app (the iPad version on iPhone, the iPhone version on iPad).

---

## 21. RouteNote Plus Features

A monthly subscription (1 month or 3 months) unlocks all of the following features. A one-week free trial is available the first time.

| # | Feature | Description |
|---|---|---|
| 1 | Remove ads | Hides all ads |
| 2 | Satellite map | Choose Satellite and Hybrid maps |
| 3 | Camera zoom | Zoom in and out when taking photos |
| 4 | Loading routes from a folder | Import routes from a folder on your device |
| 5 | Compressed transfer of route data | Compressed export in RNOTE format |
| 6 | 9 color pins | Expands pin colors from 6 to 9 |
| 7 | Specify pin addition position during recording | Place a pin at any position with a crosshair while recording |
| 8 | Saving multiple photos | Attach up to 4 photos to one note |
| 9 | Map 2D fixed selection | Turn the 3D tilt on or off |
| 10 | Text search in note list | Filter the note list by text |
| 11 | Editing a note address | Edit the address of a note by hand |
| 12 | Making areas for cities, states, etc. | Create areas from administrative boundaries |
| 13 | Merge routes | Combine multiple routes |
| 14 | Split route | Split one route at a point you choose |
| 15 | Route statistics | Count pins on routes by color |
| 16 | Increase log history and bookmarks size | Larger history (up to 10) and bookmarks (up to 20) |
| 17 | Filter by pin | Search routes by pin text and address |
| 18 | Select all logs | Select all logs at once |
| 19 | Altitude and speed display | On the details screen: graphs of altitude, speed, and accuracy, and deleting a range |

---

## 22. Troubleshooting

### Location cannot be obtained

- In the Settings app, go to Privacy & Security > Location Services and check that RouteNote is set to “Always”.
- “Always” is required to record in the background.

### Gaps in the recording

- Try a shorter “Recording distance” in Settings (“None” records about once per second).
- Try turning off “Use location filter”.
- In places where GPS signals are hard to reach, such as tunnels and inside buildings, the recorded locations may be far apart.

### The details screen does not open, or no graph is displayed

- The details screen is a Plus feature.
- It is not available for planned routes and planned areas.
- It is not available for routes recorded before version 3.8.1, or imported from files in an old format, because they have no time information.

### Sent or received data does not appear

- When the data is large (especially with many photos), the transfer may stop partway.
- Try the compressed transfer or GPX (with GPX, photos must be transferred separately).

---

*This user guide is based on RouteNote version 3.11.*
