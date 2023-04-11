`Ech.ino` is composed of many layers and, therefore, needs to be well organized. The project structure is defined in a directory tree as follows:

```
├── arduino
|    ├── src
|    |    ├── sensors
|    |    ├── comms
|    ├── tank1
|    |    ├── src ──> ../src
|    ├── tank2
|    ├── ...
├── db
|    ├── database.db
├── img
|    ├── *.png
├── server
|    ├── *.py
├── metabase
|    ├── docker-compose.yml
├── .gitignore
├── LICENSE
└── README.md
```

However, it can easily be summarized on its basic directories:
- [`arduino`](../blob/main/arduino) contains all the source-code files used for the Arduinos. The [`src`](../blob/main/arduino/src) subdirectory is where the custom libraries of the project are defined. The other subdirectories are the projects of the individual boards. All of them have symbolic links to the "root" `src` directory, as it is needed to be able to include user-made libraries.
- [`db`](../blob/main/db) is where the file for the database is stored (here assumed to be a SQLite `.db` file). Any other auxiliary files that may show necessary will be stored in here as well.
- [`img`](../blob/main/img) is the directory that stores the PNG images used in this Wiki, as well as in the [README.md] file.
- [`server`](../blob/main/server) is where the code for the server is defined. It contains a `server.py` and other Python files to enable communication with the Arduino boards and the database. For a more detailed view on these files, refer to the [Server](The-Server) page.
- [`metabase`](../blob/main/metabase) contains the Docker-Compose file to initialize our Metabase instance.