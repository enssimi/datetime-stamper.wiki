# Overview
This script allows the user to select a photo and add a date/time stamp to it. The script uses the Python Imaging Library (PIL) to manipulate the image, the piexif library to read the EXIF metadata from the photo, and tkinter for the graphical user interface.

## Usage
To use the script, run it using a Python interpreter. A tkinter window will open with a "Select Photo" button, a group of radio buttons to select the position for the date/time stamp, and a label to display error messages and success messages.

* Click the "Select Photo" button to select a photo from your computer.
* Choose the position for the date/time stamp by selecting one of the radio buttons.
* Click the "Add Timestamp" button to add the date/time stamp to the selected photo.
* If the script encounters an error, an error message will be displayed in the error label. If the script is successful, a success message will be displayed in the success label.

## Dependencies
This script requires the following libraries:

* `piexif`
* `PIL (Python Imaging Library)`
* `tkinter`


## Code Structure

* The script imports the necessary libraries: os, piexif, datetime, PIL, and tkinter.
* The add_timestamp function is defined. This function performs the following steps:
> * Prompts the user to select a photo using the filedialog.askopenfilename method.
> * Reads the EXIF metadata from the photo using the piexif.load method.
> * Extracts the date and time information from the EXIF metadata.
> * Converts the date and time information to a datetime object.
> * Formats the date and time information as a string.
> * Opens the photo using the PIL Image.open method.
> * Creates a drawing object for the photo using the PIL ImageDraw.Draw method.
> * Gets the width and height of the photo and the width and height of the date/time stamp text.
> * Specifies the position for the date/time stamp based on the user's radio button selection.
> * Draws the date/time stamp on the photo using the draw.text method.
> * Saves the modified photo using the photo.save method.
> * Updates the success label with a success message.
* A tkinter window is created.
* A "Select Photo" button is created that calls the add_timestamp function when clicked.
* A group of radio buttons is created to select the position for the date/time stamp.
* Error and success labels are created to display error messages and success messages.


## Limitations

* The script only works with JPEG images that have valid EXIF metadata.
* The script overwrites the original photo with the modified photo. It does not create a new file with the timestamp added.