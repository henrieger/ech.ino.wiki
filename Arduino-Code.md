> All files mentioned in this page can be found in the [`arduino`](../blob/main/arduino) directory. For more information, refer to the [Directory Structure](Directory-Structure) page.

The Arduinos used in `Ech.ino` are intended as an interface between the sensors designated to the tanks and the machine host to the server (and possibly, the database, though it can be hosted in another machine). As such, two main interfaces are defined for this purpose: a `comms` library and a `sensors` library. But before diving into their implementation, it is important to take a look at the directory structure of the `arduino` directory.

The code for the Arduinos is separated in two categories: the libraries and the project specific directories. The libraries, as per standard for an Arduino project, are located in the `src` folder. The other directories are simply isolated projects. However, as technically `src` should be *inside* the project, but all share the same libraries, each project has a symbolic link to the root `src` directory.

In turn, the `src` directory is divided in two directories: `comms`, which defines interfaces for communication with the server, and `sensors`, which provide a high level and standardized interface for getting information from the sensors. Each contain a series of `.h` and `.cpp` files, which provide interface and implementation for the code used in the libraries, respectively. Both have a special `.h` and `.cpp` file with the exact same name of the directory, which define the "mother" classes used in them.

Below, you can see a representation of the `arduino` directory tree.

```
├── arduino
|    ├── src
|    |    ├── comms
|    |    |    ├── comms.cpp
|    |    |    ├── comms.h
|    |    |    ├── other .cpp and .h files
|    |    ├── sensors
|    |    |    ├── sensors.cpp
|    |    |    ├── sensors.h
|    |    |    ├── other .cpp and .h files
|    ├── tank1
|    |    ├── src ──> ../src
|    |    ├── tank1.ino
|    ├── tank2
|    |    ├── src ──> ../src
|    |    ├── tank2.ino
|    ├── ...
```

## The `sensors` library

This library mainly defines a `Sensor` superclass, that is used as a basic interface for the sensors connected to the board. As such, the processes of operating a sensor is standardized in a way to agilize the addition of new sensor types to the project. For a list of the sensors available, as well as their interfaces, refer to the [sensors]() page. The basic documentation is below

### `Sensor`
#### `Sensor()`

**Inputs:** None (specific sensors may have parameters. Refer to [sensors]() page).

**Outputs:** a new `Sensor` object. For specific applications, the sensor may have a separate `begin` method for when there are internal structures that need initialization inside the `setup` method.

Creates a new `Sensor` object.

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s();
```

#### `int readInput()`

**Inputs:** None.

**Outputs:** The reading of the sensor, casted to integer.

Triggers a measurement in the sensor and returns the reading, casted to integer if not originally. For other types, check the specific [sensor implementation]().

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s();

void setup()
{
    Serial.begin(9600);
    int measurement = s.readInput();
    Serial.println(measurement);
}
```

#### `sensor_type getSensorType()`

**Inputs:** None.

**Outputs:** The sensor's `sensor_type`.

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s();

void setup()
{
    Serial.begin(9600);
    Serial.println(s.getSensorType());
}
```

#### void setSensorType(sensor_type _type)

**Inputs:**
- `_type` (*sensor_type*): The sensor's new `sensor_type`.

**Outputs:** None.

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s();

void setup()
{
    Serial.begin(9600);
    s.setSensorType(TEMPERATURE);
    Serial.println(s.getSensorType());
}
```

#### `int getInputPin()`

**Inputs:** None.

**Outputs:** The sensor input pin. On the Arduino UNO (or similar), can vary from `0` to `13` (digital pins) or `A0` to `A6` (analog pins).

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s();

void setup()
{
    Serial.begin(9600);
    Serial.println(s.getInputType());
}
```

#### `void setInputPin(int _inputPin)`

**Inputs:**
- `_inputPin` (*integer*): The sensor input pin.

**Outputs:** None.

> **NOTE:** Depending on the kind of sensor you are using, it might need specifically an analog or PWM port. Make sure you know what these mean and where to find these on your board (check the Arduino official guide on the [`analogWrite`](https://www.arduino.cc/reference/en/language/functions/analog-io/analogwrite/) function). Also, read the documentation of the specific libraries used with your sensor.

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s();

void setup()
{
    Serial.begin(9600);
    s.setInputPin(13);
    Serial.println(s.getInputType());
}
```

### `sensor_type`

An enum with to represent what kind of sensor a `Sensor` object is. Currently, it has the following values:

- `WATER`
- `WATER`
- `WATER`
- `WATER`

## The `comms` library

