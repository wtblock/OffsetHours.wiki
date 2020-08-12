# Welcome to the OffsetHours wiki!
OffsetHours is a Windows command line program used to add hours to the Date Taken metadata of an image file.

Photograph viewing applications like Microsoft Photos organize your photographs by the date the images were generated. In older digital cameras, the date and time needed to be setup manually and if one of your family members used AM instead of PM for example, those photographs appear out of sequence with those of other family members.

## Usage
Executing OffsetHours without any parameters will provide some quick help on the usage of the application:

![Usage information for OffsetHours application](http://www.wtblock.org/images/save/OffsetHoursUsage.jpg)

## Example
The following screen shot represents a test folder where two family members took roughly the same photographs at very different times of the day except for the fact they were together at the time. 

![A set of similar photographs taken together by family members](http://www.wtblock.org/images/save/SortByDateTakenBefore.jpg)

Mark's photographs were taken early in the morning according to the Date Taken, but Mark's photographs were clearly taken during the day. Joe's photographs were taken around noon according to the Date Taken and would indicate Joe's time setting on the camera was correct.

There is no way to know which photographs were taken closest together, so we can only approximate the difference in time. Using a time calculator, the difference between 12:25 PM and 4:11 AM is 8.23 hours.

## Fixing the Date Time

Here is a screen shot after running the command: "OffsetHours .\DisneyWorldMark2*.jpg 8.23"

![Output of OffsetHours .\DisneyWorldMark2*.jpg 8.23](http://www.wtblock.org/images/save/OffsetHoursOutput.jpg)

Because of the wild card "DisneyWorldMark2*.jpg, Joe's photographs are not affected by adding 8.23 hours. If the goal had been to align Joe's photographs to the earlier time of Mark's, then the parameter would have been -8.23 hours to offset to an earlier time.

> **NOTE:** Since the original writing of this wiki, I have written another program called DeltaDateTaken which will calculate the exact difference in Date Taken between two image files which will supply you with the offset in hours needed by OffsetHours: [Welcome to the DeltaDateTaken wiki!](https://github.com/wtblock/DeltaDateTaken/wiki)

Actually none of the original photographs are affected because the changes are made to duplicates in a subfolder called "Corrected":

![The corrected sub-folder after running OffsetHours](http://www.wtblock.org/images/save/SortByDateTakenAfter.jpg)

After reviewing the changes made and assuring yourself they were the changes intended, the files can be copied back over the originals. After doing so here, Mark and Joe's photographs are in the same time frame:

![Result after merging the corrected folder to the original folder](http://www.wtblock.org/images/save/MergingOriginaAndCorrectedlFolders.jpg)

As the usage information displayed earlier indicates, it is possible to recursively modify sub-folders by adding a third parameter of "true" to the command line, but this only works when not using wild cards. In this case, protecting the original files is a priority because a simple mistake in the pathname can modify an entire tree of photographs. My pictures tree contains hundreds of folders containing approximately 30,000 photographs, so I lean towards the cautious when it comes to letting a program make bulk modifications to my images.

***



