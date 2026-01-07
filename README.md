# BMI-Calculator
Simple Java BMI Calculator

###  Overview

This project is a Java-based BMI (Body Mass Index) Calculator** that takes user input for height (feet and inches) and weight (pounds), calculates BMI, and displays the corresponding health category.

It demonstrates:

* Basic Java programming concepts
* User input handling with `Scanner`
* Conditional logic
* Mathematical calculations

---

##  Technologies Used

* Java
* Scanner class (for user input)
* Math library (for BMI calculation)

##  Project Structure

```
BMICalculator.java
```

##  How It Works

1. The program asks the user to enter:

   * Height in feet
   * Height in inches
   * Weight in pounds
2. Height is converted into total inches.
3. BMI is calculated using the standard formula:

   ```
   BMI = (weight × 703) / (height²)
   ```
4. Based on the BMI value, the program outputs the health category:

   * Underweight
   * Healthy weight
   * Overweight
   * Obese

---

##  How to Run the Program

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/BMICalculator.git
   ```
2. Navigate to the project directory:

   ```bash
   cd BMICalculator
   ```
3. Compile the program:

   ```bash
   javac BMICalculator.java
   ```
4. Run the program:

   ```bash
   java BMICalculator
   ```

## Sample Output

```
Enter your height, number of feet
5
Enter number of inches
6
Enter weight in pounds
150
Your BMI is : 24
You are in healthy weight
```

---

## 📈 Possible Enhancements

* Input validation for negative or invalid values
* Support for metric units (cm/kg)
* Improved precision using `double` instead of `int` for BMI
* Convert to a reusable method or OOP-based design
* Add unit tests using JUnit

---

## 👤 Author

**Sireesha Gumireddy**
💼 Aspiring QA Automation Engineer | Java | Selenium

---

##  Notes for Recruiters

This project highlights:

* Logical thinking
* Java fundamentals
* Clean, readable code
* Console-based application design

---


Just tell me 👍
