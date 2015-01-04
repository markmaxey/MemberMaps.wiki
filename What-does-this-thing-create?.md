MemberMaps creates an Excel workbook and comma separated value (CSV) files that can be loaded by Excel or given to [Google Maps Engine](https://developers.google.com/maps-engine/) for use in creating a map.  When run, MembersMap will create a folder called _Output_.

# User Data
Each time MembersMap runs, a new folder will be created inside the _Output_ folder whose name is a timestamp of when the run occurred.  So, for example, if you ran the program on January 1, 2015 at 6:04 p.m. and 7 seconds, then the name of the folder will be "2015-01-02 18.04.07".  Both the Excel workbook and the CSV data files will be in this timestamp directory.

## Excel Workbook
An Excel workbook/spreadsheet named _Members.xlsx_ is created with several tabs in them.

### Members
The "Members" tab contains all the member information provided as input enhanced with map information such as:
* Latitude and longitude of the address
* Commute distance and times between the address
* * The central location (e.g., the church)
* * The shortest commute to certain roles (e.g., "Where is the nearest small group?")

This tab is also written out to a CSV file named _Members.csv_.  This is the primary data file that should be loaded into Google Maps Engine as a vector table.  It serves as the primary source of data for the Google map.

### Statistics
In statistics, a frequency distribution is a table that displays the frequency of various outcomes in a sample.  Each entry in the table contains the frequency or count of the occurrences of values within a particular group or interval, and in this way, the table summarizes the distribution of values in the sample.  A histogram is a graphical representation of a frequency distribution.

The spreadsheet has 8 tabs containing frequency distribution of various views of the membership:
* **City** - How many people live in which cities?
* **Zip Code** - How many people live in which zip codes?
* **Number in Household** - How many addresses have a certain number of people living there?
* **Age** - How many people by age?
* **School Grade** - How many people by school grade?
* **Role** - How many people fulfill a certain role?  Roles include small group leaders, ministers, staff, etc.
* **Commute Distance in Miles** - How many people live within a certain distance of the central location (e.g., church)?
* **Commute Time in Minutes** - How many people live within a certain commute time of the central location (e.g., church)?

Each of these tabs have 3 columns:
* **Category** - The "bin" name of the frequency distribution, e.g., a zip code.
* **Number of Members** - The number of members that meet the given category, e.g., the number of people that live in the zip code.
* **Percentage of Members** - The percentage of members that meet the given category, e.g., the number of people that live in the zip code.


## CSV Data Files
For each of the 8 statistics tabs described above, a folder will be created with the same name.  Inside each folder is a set of CSV files containing all the membership information for every member that met a certain category.  For example, a folder called "Zip Code" is created containing a CSV file for each zip code.  Each of these files contains all the membership information for everyone in a given zip code.

# Internal Files
In the _Output_ directory, two files are created for internal purposes and should not be modified or deleted unless you know what your doing:
* **Geodedic.csv** contains latitude and longitude information for addresses
* **DistanceDataCache.csv** contains commute distance and duration information between two addresses

Finally, a log file is created called _MembersMap.log_.