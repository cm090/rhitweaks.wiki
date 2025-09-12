# Extension settings
These settings will change the look and feel of the RHIT Moodle website.

## Custom colors
### Background color
Set the page background color. Reset button defaults to `#000000`.

### Text color
Set the basic text color (not links, in the main section of the page). Reset button defaults to `#1d2125`.

### Card color
Set the background color of the main section. Reset button defaults to `#eeeeee`.

### Accent color
Set the secondary color to highlight clickable elements and provide visual contrast. Reset button defaults to `#800000`.

### Sidebar color
Set the background color of the left and right sidebars. Reset button defaults to `#000000`.

## Timeline format
Set the time display in the timeline blocks. Possible options are 12-hour (AM/PM) and 24-hour. Defaults to 12-hour.

## Pinned courses
### Display mode
Set the format in which pinned courses are displayed. Possible options are dropdown and in header. Defaults to dropdown.

Dropdown:

![Dropdown](https://github.com/cm090/rhitweaks/assets/22649817/2193fe20-adaf-4c06-8315-6a2a6e5ca226)

In header:

![In header](https://github.com/cm090/rhitweaks/assets/22649817/3f16cade-bb26-4a1a-9c4c-8c38bdbbc5bb)

### Add course
1. Open the **My courses** page
2. Select the 3-dot menu for the course you want to add
3. Click **Pin to navbar**

If a course is already pinned, the menu will instead show **Unpin from navbar**

![image](https://github.com/cm090/rhitweaks/assets/22649817/fb3d1f03-ed12-4187-a7f9-2253a6231628)

### Edit course
1. Select a course in the RHITweaks settings window
2. Use the **Label** textbox to edit the name
3. Click off of the textbox to save your changes
4. Press the delete button to unpin the course

# Additional tweaks

## ModifyURL
Automatically redirects away from potentially unwanted pages or side effects

Features:
* Course enrollment
  * Add `#bypass` to the end of the URL to prevent redirection
* Disable force downloading files
* Clicking RHIT logo redirects to dashboard
* Auto click login button on authentication page

## AddButtons
Show quick resource buttons on dashboard page

## AdvancedSearch
~~Press `Ctrl+K` or use the search button in the header to open the new interface~~

Disabled due to issues with newer versions of Bootstrap and jQuery

Search for:
* Pinned courses
* Page sections for current course
* Quick resources
* Search all of Moodle if you can't find anything