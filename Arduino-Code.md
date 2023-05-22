> All files mentioned in this page can be found in the [`arduino`](../blob/main/arduino) directory. For more information, refer to the [Directory Structure](Directory-Structure) page.

The Arduinos used in `Ech.ino` are intended as an interface between the sensors designated to the tanks and the machine hosting the server (and possibly, the database, though it can be hosted in another machine). As such, two main libraries are defined for this purpose: `comms` and `sensors`. But before diving into their implementation, it is important to take a look at the structure of the `arduino` directory.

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
|    |    |    ├── sensor.cpp
|    |    |    ├── sensor.h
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

This library mainly defines a `Sensor` superclass, that is used as a basic interface for the sensors connected to the board. As such, the processes of operating a sensor is standardized in a way to agilize the addition of new sensor types to the project. For a list of the sensors available, as well as their interfaces, refer to the [sensors]() page. The basic documentation is written below.

### `Sensor`
#### `Sensor()`

**Inputs:** None (specific sensors may have parameters. Refer to [sensors]() page).

**Outputs:** a new `Sensor` object.

Creates a new `Sensor` object. For specific applications, the sensor may have a separate `begin` method for when there are internal structures that need initialization inside the `setup` method.

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s;
```

#### `long readInput()`

**Inputs:** None.

**Outputs:** The reading of the sensor, casted to long integer.

Triggers a measurement in the sensor and returns the reading, casted to a four byte integer if not originally. For other types, check the specific [sensor implementation]().

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s;

void setup()
{
    Serial.begin(9600);
    long measurement = s.readInput();
    Serial.println(measurement);
}
```

#### `sensor_type getSensorType()`

**Inputs:** None.

**Outputs:** The sensor's `sensor_type`.

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s;

void setup()
{
    Serial.begin(9600);
    Serial.println(s.getSensorType());
}
```

#### `void setSensorType(sensor_type _type)`

**Inputs:**
- `_type` (*sensor_type*): The sensor's new `sensor_type`.

**Outputs:** None.

**Example:**
```ino
# include "src/sensors/sensor.h"

Sensor s;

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

Sensor s;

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

Sensor s;

void setup()
{
    Serial.begin(9600);
    s.setInputPin(13);
    Serial.println(s.getInputType());
}
```

### `sensor_type`

An enum with to represent what kind of sensor a `Sensor` object is. As it can be converted to an integer, it facilitates the communication to the server as well. Currently, it supports the following values:

- `WATER = 0`
- `TEMPERATURE = 1`
- `LIGHT = 2`
- `PH = 3`
- `OXYGEN = 4`

## The `comms` library

This library mainly offers a `Comms` superclass, in order to provide higher level interface for any low level linking technology. Its behaviour is better described in the [protocol](./The-Communication-Protocol) page. The interface documentation is as follows:

#### `uint8_t *reverse(uint8_t *buffer, int len)`

**Inputs:**
- `buffer` *(byte address)*: Pointer to the buffer to be reversed.
- `len` *(integer)*: Amount of bytes to be reversed.

**Outputs:** The buffer itself.

A helper function not binded to any class, used to reverse the order of byte buffers **in place** (it does not copy data). It returns the buffer itself, so it can be used as any call to the original pointer would. Useful for converting the native little-endian variables of the ATMega328 microcontroller of Arduino Uno to big-endian, as specified by the `Ech.ino` [communication protocol](./The-Communication-Protocol).

**Example:**
```ino
int measurement = 8;

void setup()
{
    Serial.begin(9600);

    Serial.println(measurement); // Prints '8' (0x0008)
    reverse((uint8_t *) &measurement, sizeof(int));
    Serial.println(measurement); // Prints '2048' (0x0800)
}
```

### `Comms`

#### `Comms(int _tank_id)`

**Inputs:**
- `_tank_id` (*integer*): The tank ID which the board is monitoring.

**Outputs:** A new `Comms()` object.

Creates a new `Comms` object, associating it with the tank ID of the tank being monitored by the Arduino. It does not initalize any internal structures, as this should be done by the `begin` method during `setup`.

**Example:**
```ino
# include "src/comms/comms.h"

Comms c(1);
```

#### `void begin()`

**Inputs:** None.

**Outputs:** None.

Initializes internal structures of the `Comms` object. Should be called inside the `setup` method.

**Example:**
```ino
# include "src/comms/comms.h"

Comms c(1);

void setup()
{
    c.begin();
}
```

#### `byte checkForTrigger()`

**Inputs:** None.

**Outputs:** `1` if there is a signal from the server to trigger measurements in the buffer. `0` otherwise.

Reads from the buffer for a signal to start measuring from the server. Returns `true` or `false` for this state.

**Example:**
```ino
# include "src/comms/comms.h"

Comms c(1);

void setup()
{
    c.begin();
}

void loop()
{
    if (!c.checkForTrigger())
        delay(1000);
}
```

#### `byte checkForDataRequest()`

**Inputs:** None.

**Outputs:** `1` if there is a "data request" signal from the server. `0` otherwise.

Reads from the buffer for a signal to send measurement data to the server. Returns `true` or `false` for this state.

**Example:**
```ino
# include "src/comms/comms.h"

Comms c(1);

void setup()
{
    c.begin();
}

void loop()
{
    if (!c.checkForDataRequest())
        delay(1000);
}
```

#### `void sendData(uint8_t *buffer, int size)`

**Inputs:**
- `buffer` (*byte address*): Buffer containing the data to be transmitted to the server. 
- `size` (*integer*): Size in bytes of the buffer.

**Outputs:** None.

Transmits the contents of the buffer to the server, according to the `Ech.ino` [communication protocol](./The-Communication-Protocol). The buffer must be casted to `uint8_t *`. Remember that the protocol is **big-endian**, so use [`reverse`](#uint8_t-reverseuint8_t-buffer-int-len) beforehand on any relevant data.

**Example:**
```ino
# include "src/comms/comms.h"

Comms c(1);
float measurement = 35.5;

void setup()
{
    c.begin();
    reverse((uint8_t *) &measurement, sizeof(float));
    c.sendData((uint8_t *) &measurement, sizeof(float));
}
```

#### `int getTankID()`

**Inputs:** None.

**Outputs:** the ID of the tank associated with the board.

**Example:**
```ino
# include "src/comms/comms.h"

Comms c(1);

void setup()
{
    Serial.begin(9600);
    c.begin();
    Serial.println(c.getTankID());
}
```

#### `void setTankID(int _tank_id)`

**Inputs:**
- `_tank_id` (*integer*): The tank ID which the board is monitoring.

**Outputs:** None.

**Example:**
```ino
# include "src/comms/comms.h"

Comms c();

void setup()
{
    c.begin();
    c.setTankID(1);

    Serial.begin(9600);
    Serial.println(c.getTankID());
}
```

#### `int *getTankIDAddr()`

**Inputs:** None.

**Outputs:** The address of the tank ID inside the class.

Returns the address of the tank ID inside the class. It is used to be able to easily use this location as a buffer for communications. Shouldn't be used outside of children classes.

**Example:**
```ino
# include "src/comms/comms.h"

Comms c(1);

void setup()
{
    c.begin();
    int *tankIDBuffer = c.getTankIDAddr();
    c.sendData((uint8_t *) tankIDBuffer, sizeof(int));
}
```