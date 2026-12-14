# Shape Project

A Java project that uses an abstract class and inheritance to work out the surface area and volume of 3D shapes.

## Classes

| Class | Description |
|-------|-------------|
| `Shape` | Abstract class with the methods `surface_area()` and `volume()` |
| `Sphere` | Extends `Shape`. Attribute: radius |
| `Cylinder` | Extends `Shape`. Attributes: radius, height |
| `Cone` | Extends `Shape`. Attributes: radius, height |
| `ShapeArray` | Driver class. Puts the shapes in an array and prints each one with `toString()` |
## Formulas

| Shape | Surface Area | Volume |
|-------|--------------|--------|
| Sphere | 4πr² | (4/3)πr³ |
| Cylinder | 2πr² + 2πrh | πr²h |
| Cone | πr(r + √(r² + h²)) | (1/3)πr²h |
## How to Run

1. Open the project in IntelliJ IDEA (or another Java IDE).
2. Run `ShapeArray.java`.

## Sample Output

    Sphere [radius = 3.00]
    Surface Area: 113.10
    Volume: 113.10

    Cylinder [radius = 3.00, height = 5.00]
    Surface Area: 150.80
    Volume: 141.37

    Cone [radius = 3.00, height = 5.00]
    Surface Area: 83.23
    Volume: 47.12

## UML Diagram

![UML Diagram](Shape_UML.png)

## Author

Sandra Mendoza
