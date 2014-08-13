# Introduction
In addition to overlap between images, sometimes the scans are skewed such that specific horizontal and vertical shifts need to be applied to each successive image. 

# Launching the GUI
All code is contained in the +shift package (which is located inside the +dentist package)

Navigate in matlab to the directory with image data. Initialize the configuration file:

```
>> dentist.initialize(Nrows, Ncolumns);
```
Where Nrows and Ncolumns are the number of rows and columns making up the tiling image.

Then specify the order in which the images were taken (for example, left-to-right, then top-to-bottom, with or without snaking), using the layout selector GUI:

```
>> dentist.setLayout();
```
Now launch the Shift GUI
```
>> dentist.shift.launchShiftGUI()
```
# Interface Controls
**Bottom Panel**

* **Next/Previous/Random** Allows you to navigate through the scans images

* **Analyze** Opens up the current stitched image in a new window for closer analysis

* **Borders** Displays white borders around each individual image

* **Contrast** Toggle button which brightens the image

* **row-col** Text field displaying scan location of upper-left image

* **Drop-down Menu** Select between different channels

**Right Panel**

* **Bring To Front** Bring the currently selected images to the front. If multiple images are selected, all of these will be brought to front with the order between the selected being maintained.

* **Process Tiles** Runs the Process-Tiles script (See Below)

* **Exit** Exit from the GUI

# Selecting Tiles
Select tiles by clicking on them. To multiple select, hold down control. To unselect during multiselect, keep control down and click on the tile again.

# Moving Tiles
**Controls:** Use the arrow keys to shift selected tiles. Images are shifted by 5 pixels at a time unless the CTRL button is being held down, in which case images are moved 1 pixel at a time.

**Restrictions:** ShiftGUI is used to determine a vertical and horizontal shift. The horizontal shift is determined by the shift applied to the top-right tile. The vertical shift is determined by the shift applied to the bottom-left tile. For this reason, the top-left tile is a reference tile and cannot be moved. The top-right and bottom-left tiles cannot be moved without the bottom-right tile. If you try to move the bottom-right tile, both the bottom-left and top-right will be selected.

# Processing Tiles
Tiles are processed once the *Process Tiles* button is selected. A new folder is created in the current directory titled *ModifiedImages#* where # is a number making the folder name unique. Inside this folder is a ScanInfo.txt files which provides the dimensions, orientation, and channels. The layout orientation is always in the following format:
```
1 2 3
4 5 6
7 8 9
```