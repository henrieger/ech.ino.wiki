Welcome to `Ech.ino`'s wiki, the [LABPALEO-UFPR](http://www.labpaleo.ufpr.br/) automation project!

Here you can find all the documentation of the project, since its theoretical elaboration, going through the Arduino code, server and database modeling.

## Motivation

`Ech.ino` is a system for monitoring fish tanks containing decaying ophiurioids for an experiment of actualistic taphonomy in LABPALEO-UFPR. It was conceived based on the fact that this experiment requires measuring many conditions of these tanks, such as temperature, light, salinity and oxygen levels dissolved in the water. These measurements must be done consistently, many times a day, through a period of more than a month.

As to avoid the researchers of the lab having to be present monitoring the tanks, the intent of `Ech.ino` is to automate the process of measuring these variables, as well as allowing for much higher resolution of data, considering the Arduinos can trigger measurements virtually any time of day. It can also centralize the data of many tanks in the same computer, which can generate tables, comparative charts and many kinds of visualizations of the results of the experiment.

## What does `Ech.ino` mean?

`Ech.ino` reads as "ekino" and stands for the prefix of *Echinodermata* (which means something like "spiny skin"), the phylum that includes the class *Ophiuroidea*, which contains the animals being observed in this experiment. Also, the extension `.ino` is the default for Arduino source-code files. In turn, `Ech.ino` looks to aggregate both the paleontological and biological aspect of the experiment by referencing these animals as well as the technological part of automating the measurements using Arduinos.

Yes, suggestions of better names are accepted.

## What you can find in this wiki

The Project Wiki will be divided in these topics:

- [Installing and Deploying]()
- [Setup of sensors]()
- [Communication protocol](The-Communication-Protocol)
- [Documentation of Arduino code](Arduino-Code)
- [Documentation of Server code](The-Server)
- [Modelling of the database]()

The project is open-source and can be used by anyone acording to the [MIT License](https://github.com/henrieger/ech.ino/blob/main/LICENSE). You can also contribute, suggesting changes to the structure and content of the project, as well as to this wiki.