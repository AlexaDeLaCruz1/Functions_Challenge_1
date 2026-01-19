//Functions_Challenge_1
#include <iostream>
#include <cmath>
#include <limits>

// Global constant for PI
const double PI = 3.14159265358979323846;

//Calculates the area of circle=  A=πr²
double calculateArea(const double radius) {
    return PI * std::pow(radius, 2);
}

// Calculates the area of a rectangle =  A = l * w
double calculateArea(const double length, const double width) {
    return length * width;
}

// Calculates the circumference of a circle=   C = 2πr
double calculatePerimeter(const double radius) {
    return 2 * PI * radius;
}

// Calculates the perimeter of a rectangle: P = 2(l + w)
double calculatePerimeter(const double length, const double width) {
    return 2 * (length + width);
}

double getValidDouble(std::string prompt) {
    double value;
    while (true) {
        std::cout << prompt;
        if (std::cin >> value && value >= 0) {
            return value;
        } else {
            std::cout << "Please enter a positive numeric value.\n";
            std::cin.clear(); // clear error flags
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // discard buffer
        }
    }
}

int main() {
    int choice;

    do {
        std::cout << "\n--- Geometric Calculator ---\n";
        std::cout << "1. Area of a Circle\n";
        std::cout << "2. Perimeter of a Circle\n";
        std::cout << "3. Area of a Rectangle\n";
        std::cout << "4. Perimeter of a Rectangle\n";
        std::cout << "5. Quit\n";
        std::cout << "Enter your choice: ";


        if (!(std::cin >> choice)) {
            std::cout << "Please enter a menu number (1-5).\n";
            std::cin.clear();
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
            continue;
        }

        switch (choice) {
            case 1: {
                double r = getValidDouble("Enter circle radius: ");
                std::cout << "Area of circle radius: " << calculateArea(r) << std::endl;
                break;
            }
            case 2: {
                double r = getValidDouble("Enter circle radius: ");
                std::cout << "Perimeter of circle radius: " << calculatePerimeter(r) << std::endl;
                break;
            }
            case 3: {
                double l = getValidDouble("Enter rectangle length: ");
                double w = getValidDouble("Enter rectangle width: ");
                std::cout << "Area of a Rectangle: " << calculateArea(l, w) << std::endl;
                break;
            }
            case 4: {
                double l = getValidDouble("Enter rectangle length: ");
                double w = getValidDouble("Enter rectangle width: ");
                std::cout << "Perimeter of a Rectangle: " << calculatePerimeter(l, w) << std::endl;
                break;
            }
            case 5:
                std::cout << "Thank you and Goodbye!\n";
                break;
            default:
                std::cout << "Error. Please try again.\n";
        }

    } while (choice != 5);

    return 0;
}
