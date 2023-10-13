# Project Name: Airbnb Console

Welcome to the GitHub Wiki for the Airbnb Console project. This project is a command-line tool for managing various types of data in a property rental application, inspired by Airbnb. In this GitHub Wiki, you'll find information on how to use the command interpreter, how to start and run the application, and details about the classes and methods used in the project.

## Table of Contents
1. [Project Description](#project-description)
2. [Command Interpreter](#command-interpreter)
   - [How to Start](#how-to-start)
   - [How to Use](#how-to-use)
   - [Examples](#examples)
3. [Authors](#authors)
4. [Branches and Pull Requests](#branches-and-pull-requests)
5. [Coding Standards](#coding-standards)
6. [Unit Testing](#unit-testing)
7. [BaseModel Class](#basemodel-class)
8. [FileStorage Class](#filestorage-class)
9. [Console Program](#console-program)
10. [User Class](#user-class)
11. [Other Classes](#other-classes)

## Project Description

This project is a command-line tool for managing data in a property rental application. It provides functionalities to create, retrieve, update, and delete various data types, including users, properties, reviews, and more. The application is inspired by Airbnb and allows users to interact with the system using a command interpreter.

## Command Interpreter

### How to Start

To start the command interpreter, run the following command:

```
python console.py
```

### How to Use

The command interpreter supports various commands for interacting with the application. You can type `help` to see a list of available commands and their descriptions.

### Examples

Here are some examples of commands you can use in the command interpreter:

- `create BaseModel`: Creates a new instance of the BaseModel class and saves it to the JSON file.

- `show BaseModel 1234-1234-1234`: Prints the string representation of the BaseModel instance with the specified ID.

- `destroy BaseModel 1234-1234-1234`: Deletes the BaseModel instance with the specified ID and saves the change to the JSON file.

- `all BaseModel`: Prints all string representations of all BaseModel instances.

- `update BaseModel 1234-1234-1234 email "aibnb@mail.com"`: Updates the email attribute of the BaseModel instance with the specified ID and saves the change to the JSON file.

## Authors

The following individuals have contributed to this project:

- [Author Name 1](#)
- [Author Name 2](#)
- [Author Name 3](#)

For a complete list of authors, please refer to the [AUTHORS](AUTHORS) file in the root of the repository.

## Branches and Pull Requests

We use branches and pull requests on GitHub to organize our work efficiently. When working on new features or bug fixes, please create a new branch for your changes and submit a pull request for review and integration.

## Coding Standards

We follow the Pycodestyle coding standards to ensure clean and readable code. Please make sure your code passes Pycodestyle checks before submitting a pull request.

## Unit Testing

All files, classes, and functions in the project are tested with unit tests to ensure the correctness of the code.

## BaseModel Class

The BaseModel class defines common attributes and methods for other classes in the project. You can find the BaseModel class in [models/base_model.py](models/base_model.py). It includes the following attributes and methods:

### Public Instance Attributes

- `id`: A string assigned with a unique UUID when an instance is created.

- `created_at`: A datetime attribute assigned with the current datetime when an instance is created.

- `updated_at`: A datetime attribute assigned with the current datetime when an instance is created and updated every time the object is changed.

### Public Instance Methods

- `save(self)`: Updates the `updated_at` attribute with the current datetime.

- `to_dict(self)`: Returns a dictionary containing all keys and values of the instance's `__dict__`. It also adds a `__class__` key to the dictionary with the class name of the object. The `created_at` and `updated_at` attributes are converted to string objects in ISO format.

## FileStorage Class

The FileStorage class, located in [models/engine/file_storage.py](models/engine/file_storage.py), is responsible for serializing instances to a JSON file and deserializing JSON files back into instances.

### Private Class Attributes

- `__file_path`: A string representing the path to the JSON file (e.g., `file.json`).

- `__objects`: A dictionary that stores all objects by `<class name>.id`.

### Public Instance Methods

- `all(self)`: Returns the dictionary `__objects`.

- `new(self, obj)`: Sets the object in `__objects` with the key `<obj class name>.id`.

- `save(self)`: Serializes `__objects` to the JSON file specified in `__file_path`.

- `reload(self)`: Deserializes the JSON file back into `__objects` only if the file exists. If the file doesn't exist, no exception should be raised.

## Console Program

The `console.py` program contains the entry point of the command interpreter. It uses the `cmd` module and provides a custom prompt `(hbnb)`.

## User Class

The User class, located in [models/user.py](models/user.py), inherits from BaseModel. It has the following public class attributes:

- `email`: A string attribute with an empty string as the default value.

- `password`: A string attribute with an empty string as the default value.

- `first_name`: A string attribute with an empty string as the default value.

- `last_name`: A string attribute with an empty string as the default value.

The FileStorage class is updated to manage serialization and deserialization of User instances.

## Other Classes

In addition to the User class, the project includes other classes that inherit from BaseModel. These classes include:

- State ([models/state.py](models/state.py))
- City ([models/city.py](models/city.py))
- Amenity ([models/amenity.py](models/amenity.py))
- Place ([models/place.py](models/place.py))
- Review ([models/review.py](models/review.py))

The FileStorage class is updated to manage serialization and deserialization of these new classes. The console program (`console.py`) is also updated to allow actions (show, create, destroy, update, and all) with all these classes.

Enjoy using the Airbnb Console to manage property rental data!
