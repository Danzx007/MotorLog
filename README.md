# MotorLog — Vehicle Rental System

MotorLog is a collaborative academic project developed by Software Engineering students at Anhembi Morumbi University during their first semester. The project applies fundamental Java programming and object-oriented programming concepts.

## Features

- Vehicle and driver registration and consultation
- Vehicle rental, return and availability management
- Rental consultation
- Traffic fine registration, consultation and removal

## My Contribution — Daniel Pierrott

I was responsible for the driver registration module, including:

- Driver class implementation, attributes, constructors, getters and setters
- Driver registration and duplicate CPF prevention
- Input validation, including CPF format, date validation and minimum driver age
- Integration with the main application

## Technologies

- Java
- Object-oriented programming
- Git and GitHub

## Getting Started

Install JDK 21 and run these commands from the project root:

```bash
git clone https://github.com/Danzx007/MotorLog.git
cd MotorLog
javac -encoding UTF-8 -d bin src/App.java src/Model/*.java
java -cp bin App
```

If wildcard expansion does not work in Windows PowerShell, use:

```powershell
javac -encoding UTF-8 -d bin (Get-ChildItem -Recurse src -Filter *.java).FullName
java -cp bin App
```

## Project Structure

```text
src/
  App.java
  Model/
README.md
.gitignore
```

## Limitations

This is an educational, console-based prototype. Data is stored in memory, and authentication is not designed for production use. Use fictional data when testing.

## Credits

Developed collaboratively as an academic project. This repository showcases the complete team project and documents my individual contribution.