## What is MVC?

The Model-View-Controller pattern (MVC) is an architectural pattern in software design that divides the program logic into three interconnected parts. It decouples major elements of the program for better code reuse and collaborative development.

## Model

### Definition

The data structure of the program. Business logic defining the rules of the application independent of the user interface are managed by models.

### Implementation

Most models in **A Mad King's Quest** inherit the base Entity class. This includes Weapons, Armor, Food, Puzzles, Items, Chests, and Characters. Each subclass also defines various unique methods specific to that class (e.g.: chests can be unlocked, armor can be equipped, etc).

The game also defines a Map class which models the game map (a collection of rooms which contains doors, items, and characters). The Map class similarly defines a set of methods to manage character movement and map state.

Lastly, the Game class is a model that manages all entity creation, map creations, and game state.

## View

### Definition

The representation of data to the user. Views should be defined in such a way that they can easily be switched out to provide different user interfaces (e.g.: web interface, mobile application interface, text user interface, etc) without adjusting any of the business logic.

### Implementation

**A Mad King's Quest** allows various classes to be defined that extend the abstract View class. Subclasses should define an output method that displays information to the user. For the purposes of this game, only a Text User Interface is provided, though implementing other classes that extend View could be easily implemented to provide alternate clients to the game.

## Controller

### Definition

The controller accepts user input and converts it into commands to be used by Models or Views. 

### Implementation

An abstract CommandController class defines a set of methods for parsing lines of input from the user, converting them into commands that are mapped to various method calls. Several different controllers extend this abstract class to provide different sets of commands available to the user based on the game state.

## Overview

* The model handles data and business logic of the application. In **A Mad King's Quest**, this would be the Entity class and all inheriting classes, the Map class, and the Game class.
* The view handles representation of data to the user. In **A Mad King's Quest**, this would be the abstract View class and all inheriting classes. For now this is simply the single TUI class, though future updates will include a web interface and local desktop application.
* The controller parses user input and passes it to models. In **A Mad King's Quest**, this is the CommandController and all inheriting classes.