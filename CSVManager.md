# The CSVManager class can handle loading data from CSV files (spreadsheets) to be used for things like Objectives

# Constructor
`public CSVManager()`

# Example Instantiation
```java
CSVManager csv = new CSVManager();
```

# Public Methods
## `public Task[] toTasks(String filePath, boolean hasHeader)`
Loads a csv file and returns an array of Tasks. The CSV file needs to be ON the robot control hub, not inside the android project or else it cannot be loaded
* `String filePath`: The absolute file path of the CSV file to load data from
* `Boolean hasHeader`: This needs to be `true` if the CSV file has a header (top row that has non-data values)

# Private Methods
## `private double[] parseDoubleArray(String str)`
Takes a string and splits it into double elements using " " as the regex
* `String str`: The data to parse as a double