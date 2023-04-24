> All files mentioned in this page can be found in the [`server`](../blob/main/server) directory. For more information, refer to the [Directory Structure](Directory-Structure) page.

The intent of the server in `Ech.ino` is to be the connection point between the multiple Arduinos and the database where the information shoud be storaged. As such, it has two main "modules", though they are not divided like this in the source-code: the communicating part that uses a small custom protocol, and a database management part. But before we look into these modules, let's take a look at how the main file, `server.py`, is structured.

```python
from environment import *
from database import Table
from sqlite import SQLite
from serialcomms import Serial
from arduino import Arduino
from datetime import datetime

def main():
    db = SQLite(DB_DIRNAME, DB_FILENAME)

    table_schema = {'tank_id': int, 'measurements': float, 'timestamp': float}
    table = Table(db, 'test_table', schema=table_schema)

    ser = Serial(USB_PORT, 9600)
    tank_id = int.from_bytes(ser.read()[0:1], 'big')
    arduino = Arduino(ser, tank_id)

    data = []
    for _ in range(10):
        arduino.trigger_measurement()
        data.append(arduino.read_data('f').as_dict())
    
    table.insert(data)

    res = [(reg[0], reg[1], datetime.fromtimestamp(reg[2])) for reg in table.select_all()]
    print(res)

if __name__ == '__main__':
    main()
```
> **NOTE to self:** this is a WIP main file. You **MUST** change it whenever the code in the repo gets updated.

The server currently imports the contents of 5 custom files: `environment.py`, `database.py`, `sqlite.py`, `serialcomms.py` and `arduino.py`. The `environment`, as the name sugests, contains only environment variables that can be configured as the user may see fit. More about them soon. `database` has the main definitions for a database connection and a table object, to which the server will write and read. The `sqlite` package defines only how an SQLite connection should work, and as such the `SQLite` class inherits the behaviour of the generic `Database` class. `serialcomms` defines behaviour for serial communication with the Arduino boards. Finally, `arduino` provides a high-level interface for communication with the boards.

The `main` function creates a new SQLite connection using the environment variables, and creates a new table on this database according to the `table_schema` dictionary. Then, it creates a new serial connection and associates it with a new Arduino board. The Arduino is then invoked, triggering 10 measurements from the sensors and retrieving their data, which in sequence is  inserted into the database. Finally,  the contents of the table are retrieved and printed to the screen. The `datetime` class is native to the Python standard library and is used to manipulate dates to and from a timestamp integer.

## Environment variables

The variables defined in `environment.py` should help with fine tuning `Ech.ino` to the user needs. Variables that don't have default values must be configured by the user in order to function properly. Currently, the supported variables are the following:

|Variable name|Type    |Default value   |Description                                                                          |
|-------------|--------|----------------|-------------------------------------------------------------------------------------|
|`DB_DIRNAME` |*string*|`"../db/"`      |(*SQLite only*) The path of the directory where the database file should be storaged.|
|`DB_FILENAME`|*string*|`"database.py"` |(*SQLite only*) The name of the file where the database will be storaged.            | 
|`USB_PORT`   |*string*|`"/dev/ttyUSB0"`|(*Serial only*) The location of the USB port to be used for serial communication.    |

## Communication with the Arduinos

There are two main files used for communicating with the Arduinos: `arduino.py` and `comms.py`. `comms` defines the behaviour of the [communication protocol](../The-Communication-Protocol) developed for the `Ech.ino` project, based on a `Comms` class. Other classes may inherit this class, defining methods for different linking technologies, such as USB or Bluetooth. The general interface is as follows: 

### `Comms`

#### `Comms(self)`

**Inputs:** None (depends on technological implementation).

**Outputs:** A new `Comms` object.

Instantiate a new communication interface for the [`Ech.ino` communication protocol](../The-Communication-Protocol). Parameters may vary depending on inheriting classes.

**Example:**
```python
from comms import Comms

c = Comms()
```

#### `read(self)`

**Inputs:** None.

**Outputs:** A `bytearray` object.

Reads the communication medium and returns a `bytearray` with the information retrieved. Discards init and end markers. In case of collision, an empty array is returned.

**Example:**
```python
from comms import Comms

c = Comms()
print(c.read())
```

#### `write(self, data: bytearray)`

**Inputs:**
- `data` (*bytearray*): Data to be streamed to the communication medium. Markers for message must be provided correctly.

**Outputs:** None.

Transmits the given data `bytearray` to the boards. It does not include any markers by default, which should be included by the user.

**Example:**
```python
from comms import Comms

c = Comms()
data = b'abcd'
c.write(data)
```

#### `close(self)`

**Inputs:** None.

**Outputs:** None.

Closes the connection.

```python
from comms import Comms

c = Comms()
c.write(b'test')
c.close()
```

### Additional Files

Additional files may be present, defining extensions of the `Comms` class for different linking technologies, as `serialcomms.py`. These are the classes that should effectively be used, as `Comms` is merely an interface. Currently, the supported mediums are:

- USB (Serial interface).

For more information, refer to the [communication interfaces]() page.

***

`arduino` is designed to offer a higher level interface with the boards, given a `Comms` class for lower level communication. It can be used to easily trigger measurements and reading results. The documnentation of its classes is as follows:

### Datum

#### `Datum(self, info: bytearray, measurement_type: str)`

**Inputs:**
- `info` (*bytearray*): The `bytearray` object to be interpreted as containing data.
- `measurement_type` (*string*): The type of data contained in the `bytearray` object.

**Outputs:** a new unmarked `Datum` object.

Creates a new `Datum` object from the `info` array, which *must* be 6 bytes long. The first 2 bytes indentify the tank ID and the following 4 have the measurement encoded. For more information, refer to the [protocol definition](../The-Communication-Protocol). The type of measurement is defined by a string containing a single character, which is used to decode the information appropriately. It can be any string defined in the Python native [`struct`](https://docs.python.org/3/library/struct.html#format-characters) module documentation.


**Example:**
```python
from arduino import Datum

ba = bytearray(b'\000\001\000\000\000\000')
d = Datum(ba, 'f')
```

#### `mark_with_timestamp(self, timestamp: int)`

**Inputs:**
- `timestamp` (*integer*): The timestamp to be associated with the Datum.

**Outputs:** None.

Converts the given timestamp to a  Python `datetime` object and associates it with the `Datum` object.

**Example:**
```python
from arduino import Datum

ba = bytearray(b'\000\001\000\000\000\000')
d = Datum(ba, 'f')

d.mark_with_timestamp(0)
```

#### `mark_as_now(self)`

**Inputs:** None.

**Outputs:** None.

Associates the current system timestamp to the `Datum` object, without the need of providing an external stamp.

**Example:**
```python
from arduino import Datum

ba = bytearray(b'\000\001\000\000\000\000')
d = Datum(ba, 'f')

d.mark_as_now()
```

#### `as_tuple(self)`

**Inputs:** None.

**Outputs:** A `tuple` object.

Returns the `Datum` object as a tuple with the following format: `(tank_id, measurement, timestamp)`. Behaviour undefined for unmarked objects.

**Example:**
```python
from arduino import Datum

ba = bytearray(b'\000\001\000\000\000\000')
d = Datum(ba, 'f')

d.mark_as_now()

print(d.as_tuple())
```

#### `as_dict(self)`

**Inputs:** None.

**Outputs:** A `dict` object.

Returns the `Datum` object as a dictionary with the following format: `{'tank_id': self.tank_id, 'measurement': self.measurement, 'timestamp': self.timestamp}`. Behaviour undefined for unmarked objects.

**Example:**
```python
from arduino import Datum

ba = bytearray(b'\000\001\000\000\000\000')
d = Datum(ba, 'f')

d.mark_as_now()

print(d.as_dict())
```

### `Arduino`

#### `Arduino(self, comms: Comms, tank_id: int)`

**Inputs:**
- `comms` (*Comms*): `Comms` object used for low level communication with the board.
- `tank_id` (*integer*): The unique identifier for the Arduino and its tank

Creates a new `Arduino` object, associated with a `Comms` object.

**Example:**
```python
from comms import Comms
from arduino import Arduino

c = Comms()
ard = Arduino(c, 1)
```

#### `read_data(self, measurement_type)`

**Inputs:**
- `measurement_type` (*string*): The type of data sent by the board. It can be any string defined in the [`struct`](https://docs.python.org/3/library/struct.html#format-characters) module documentation.

**Outputs:** A `Datum` object.

Reads the data sent by the Arduino in the communication medium and returns a new `Datum` object with the measurement and marked with the current timestamp.

**Example:**
```python
from comms import Comms
from arduino import Arduino

c = Comms()
ard = Arduino(c, 1)

data = ard.read_data('f')
print(data.as_dict())
```

#### `trigger_measurements(self)`

**Inputs:** None.

**Outputs:** None.

Triggers the board for measurements. The data will then be available to be read from the communication medium.

**Example:**
```python
from comms import Comms
from arduino import Arduino

c = Comms()
ard = Arduino(c, 1)

ard.trigger_measurements()
data = ard.read_data('f')
print(data.as_dict())
```

## Connection to the Database

The file `database.py` defines the two main classes for connecting to databases. The `Database` class contain information relevant to the DBMS connection, as well as wrappers for basic SQL queries and scripts. The `Table` class offers an even higher level interface for the tables managed by the `Database` class. The documentation on each is as follows:

### `Database`

#### `create_or_replace(self, table: str, schema: dict, pk=None)`

**Inputs:**
- `table` (*string*): The name of the table to be created (or replaced).
- `schema` (*dict*): A dictionary with key-value pairs defined as the name of the column in the table and its type as a Python type.
- `pk` (*string*): The column to be used as primary key in the schema. Defaults to `None` (table has no primary key).

**Outputs:** Undefined.

Executes a `CREATE OR REPLACE TABLE` statement (or equivalent) within the DB Manager.

**Example:**
```python
from database import Database

schema = {'tank_id': int, 'measurement': float, 'timestamp': float}

db = Database() # Replace Database with the appropriate connection wrapper
db.create_or_replace('test_table', schema, 'timestamp')
```

#### `drop_if_exists(self, table: str)`

**Inputs:**
- `table` (*string*): The name of the table to be dropped.

**Outputs:** Undefined.

Executes a `DROP TABLE IF EXISTS` statement (or equivalent) within the DB Manager.

**Example:**
```python
from database import Database

db = Database() # Replace Database with the appropriate connection wrapper
db.drop_if_exists('test_table')
```
#### `select(self, table: str, columns: list, where=None)`

**Inputs:**
- `table` (*string*): The name of the table to be queried.
- `columns` (*list*): Strings that indicate the columns to be queried.
- `where` (*TODO*): An SQL `WHERE` statement to filter results.

**Outputs:** A list with specified entries in the table.

Executes a `SELECT` statement on the specified table. The columns to be queried must be specified in `columns`. Optionally, the user can also pass a `WHERE` statement (TODO).

**Example:**
```python
from database import Database

db = Database() # Replace Database with the appropriate connection wrapper 
results = db.select('test_table', ['tank_id', 'measurements'])
```

#### `insert(self, table: str, data: list)`

**Inputs:**
- `table` (*string*): The name of the table where the data will be inserted.
- `data` (*list*): List of dictionaries with the data, in the format `{'column': value}`. All the dictionaries *must* have the same keys (columns).

**Outputs:** Undefined.

Executes an `INSERT` statement in the table. The data to be inserted are in a list of dictionaries, where the keys are the column names, which all must have the same value.

**Example:**
```python
from database import Database

data = [
        {'tank_id': 1, 'measurement': 23},
        {'tank_id': 2, 'measurement': 34.5}
       ]

db = Database() # Replace Database with the appropriate connection wrapper 
results = db.insert('test_table', data)
```

#### `table_exists(self, table: str)`

**Inputs:**
- `table` (*string*): The name of the table which the existence we want to check.

**Outputs:** `True` if the table already exists on the database. `False` otherwise.

Checks if the database already has a table with the given name.

**Example:**
```python
from database import Database

db = Database() # Replace Database with the appropriate connection wrapper 

if not db.table_exists('test_table'):
    # Create new instance of table
```

### `Table`

#### `Table(self, db: Database, name: str, reflect=False, schema=None)`

**Inputs:**
- `db` (*Database*): Database object where the table will be stored.
- `name` (*string*): Name of the new table.
- `reflect` (*boolean*): Wheter or not the new `Table` object should reflect an existing table in the database (i.e. don't create a new table). Defaults to `False`.
- `schema` (*dict*): A dictionary with key-value pairs defined as the name of the column in the table and its type as a Python type. Defaults to `None`.

**Outputs:** A new `Table` object.

Creates a new `Table` object with given name in the referred database. Wheter or not the new object should reflect an existing table is determined by the `reflect` flag. If `reflect` is `False`, a `schema` dictionary with the columns of the table and its types must be provided.

**Example:**
```python
from database import Database, Table

schema = {'tank_id': int, 'measurement': float, 'timestamp': float}

db = Database() # Replace Database with the appropriate connection wrapper
table = Table(db, 'test_table', reflect=False, schema)
```

#### `select_all(self)`

**Inputs:** None

**Outputs:** A list with all the entries in the table.

Executes a `SELECT` statement with all the entries on the specified table.

**Example:**
```python
from database import Database, Table

db = Database() # Replace Database with the appropriate connection wrapper 
table = Table(db, 'test_table', reflect=True)
results = table.select_all()
```

#### `insert(self, data: list)`

**Inputs:**
- `data` (*list*): List of dictionaries with the data, in the format `{'column': value}`. All the dictionaries *must* have the same keys (columns).

**Outputs:** Undefined.

Executes an `INSERT` statement in the table. The data to be inserted are in a list of dictionaries, where the keys are the column names, which all must have the same value.

**Example:**
```python
from database import Database, Table

data = [
        {'tank_id': 1, 'measurement': 23},
        {'tank_id': 2, 'measurement': 34.5}
       ]

db = Database() # Replace Database with the appropriate connection wrapper
table = Table(db, 'test_table', reflect=True) 
results = table.insert(data)
```

### Additional files

Any additional files, such as `sqlite.py`, only extend the behavior of the `Database` class according to different Database Management Systems. Currently supported DBMS interfaces are:

- SQLite;

Check the [Database interfaces]() page for more info on the subject.