# The Objective class acts as a holder for an array of Task classes to be used as a sequence.

# Constructor
`public ConfigManager(String asFilePath) throws IOException`
* `String asFilePath`: Absolute file path to the location of your config file

**This class executes file operations and is thus required to throw an IOException in the event of an error. Make sure you have appropriate error handling in your teleop/auton classes when using this**

# Example Instantiation
```java
ConfigManager devices = new ConfigManager("your filepath here....");

// Any class that uses this will need to be marked as "throws IOException", you will need to write a constructor like seen below
public TeleOPClass() throws IOException {
}
```

# Public Methods
## `public String getString(String asKey)`
Fetches a `String` value from the config file
* `String asKey`: The name of the value in the config to search for

## `public double getDouble(String asKey)`
Fetches a Double value from the config file
* `String asKey`: The name of the value in the config to search for

## `public int getInt(String asKey)`
Fetches an integer value from the config file
* `String asKey`: The name of the value in the config to search for

## `public float getFloat(String asKey)`
Fetches a float value from the config file
* `String asKey`: The name of the value in the config to search for

# Private Methods