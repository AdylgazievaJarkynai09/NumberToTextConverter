# Project: Number to Text Converter

![Converter Image](image.png)

## Prepared By

**Adylgazieva Jarkynai**
**Group:** SCA-25B

---

## Contents

- [Presentation](#presentation-link)
- [Video](#video-link)
- [Description](#description)
- [Algorithms](#algorithms)
- [Screenshots](#screenshots)
- [Tests](#tests)
- [Conclusion](#conclusion)

---

### Presentation Link

Click [here](https://drive.google.com/file/d/1-XLCyypwGd7MWYWbE5d4g9oqP8deksRN/view?usp=sharing) to open my presentation.

### Video Link

Click [here](https://youtu.be/e4SSOL-f10A?si=xguh74opcbh9H8lF) to watch the demo video.

---

## Description

This **project** is about converting numbers to English words.

This program is written in **Java**.

The **NumberToTextConverter** is a console application that reads numeric values from an input file and writes their English word representation to an output file. The main goal of the project is to demonstrate how strings, characters, loops, arrays, and file input/output work together in a real Java program.

The program supports the following types of input:

- positive integers, including zero
- negative integers with the `minus` prefix
- decimal fractions such as `42.5`
- mixed lines that contain both ordinary words and numbers, for example `I have 42 apples`
- numbers with leading zeros such as `007` or `000123`
- values up to twelve digits, which covers the `billion` scale

A few examples of how the program works:

```text
Input:  123
Output: one hundred twenty-three

Input:  -3.14
Output: minus three point one four

Input:  I have 42.5 apples and -3 oranges
Output: I have forty-two point five apples and minus three oranges
```

### Design

The whole program is contained in one class called `NumberToTextConverter`. It is built as a pipeline of small static methods, where each method is responsible for exactly one step of the conversion. This makes the code easier to read, test, and extend.

The general flow of the program looks like this:

```text
input.txt → main() → processLine() → convertMixedLine() / convertNumericToken()
                                                  │
                                       convertNumberToWords() → convertPositive()
                                                  │
                                       convertBelowThousand() → convertBelowHundred()
                                                  │
                                              output.txt
```

The class uses four lookup arrays to map numbers to English words:

- `DIGITS` stores words for digits from zero to nine
- `TEENS` stores words for numbers from ten to nineteen
- `TENS` stores words for tens such as twenty, thirty, and so on
- `SCALES` stores the scale names: thousand, million, billion

The program does not use collections or external libraries. It relies only on `String`, `char`, arrays, loops, and the `Scanner` and `PrintWriter` classes for file input and output. This keeps the code simple and close to the material covered in the lectures.

---

## Algorithms

The core algorithm of the program is based on splitting an integer into groups of three digits. This approach is called base-1000 decomposition. Each group of three digits is converted independently, and then the scale word is attached to it.

```java
while (number > 0) {
    int group = (int) (number % 1000);
    if (group > 0) {
        result.insert(0, convertBelowThousand(group) + " "
                         + SCALES[scaleIndex] + " ");
    }
    number /= 1000;
    scaleIndex++;
}
```

Each group is passed to `convertBelowThousand`, which splits it into hundreds and a remainder below one hundred. The remainder is handled by `convertBelowHundred`, which chooses between the `DIGITS`, `TEENS`, and `TENS` arrays. If both a ten and a unit are present, they are joined with a hyphen, for example `twenty-one`.

Decimal numbers are handled separately. The number is split at the decimal separator. The whole part is converted as a regular integer, then the word `point` is inserted, and each digit of the fractional part is converted individually. For example, `42.5` becomes `forty-two point five`, and `3.14` becomes `three point one four`.

Validation of input is performed by `isNumericToken`. This method removes the optional minus sign, checks whether the token has a valid decimal format, and verifies that the integer part, after removing leading zeros, has at most twelve digits. If the token is invalid, the program does not crash but returns a descriptive error message instead.

This is a piece of code I learned for the first time during the lectures:

```java
char a = 'A';
int value = 65;
System.out.println((int) a);
System.out.println((char) value);
```

The time complexity of integer conversion is **O(d)**, where `d` is the number of digits in the number. The space complexity is **O(1)** extra memory, since the result string grows linearly with the number of digits but no additional data structures are created.

---

## Screenshots

### Screenshot 1: `input.txt` with 20 test cases

![Input file](images/input.png)

This screenshot shows the input file that contains twenty different test cases, starting from simple numbers and ending with edge cases such as leading zeros and the maximum allowed number of digits.

### Screenshot 2: `output.txt` with converted words

![Output file](images/output.png)

This screenshot shows the output file that is generated automatically by the program after reading the input file. Each line of input corresponds to exactly one line of output.

### Screenshot 3: Project structure in IntelliJ IDEA

![Project structure](images/structure.png)

This screenshot shows how the project is organized in IntelliJ IDEA. The `input.txt` file is located in the project root, next to the `src` folder, so that the program can find it when it starts.

---

## Tests

The project includes **20 test cases** saved in `input.txt` and `output.txt`. The tests cover both normal cases and edge cases, so that every branch of the conversion logic is checked at least once.

| #  | Input             | Output                                                                                                                      | Type                               |
|----|-------------------|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| 1  | `0`               | `zero`                                                                                                                      | Edge: zero                         |
| 2  | `5`               | `five`                                                                                                                      | Normal: one digit                  |
| 3  | `10`              | `ten`                                                                                                                       | Normal: first teen                 |
| 4  | `20`              | `twenty`                                                                                                                    | Normal: round ten                  |
| 5  | `21`              | `twenty-one`                                                                                                                | Normal: hyphen                     |
| 6  | `99`              | `ninety-nine`                                                                                                               | Normal: max below 100              |
| 7  | `100`             | `one hundred`                                                                                                               | Edge: exact hundred                |
| 8  | `999`             | `nine hundred ninety-nine`                                                                                                  | Normal: max below 1000             |
| 9  | `1000`            | `one thousand`                                                                                                              | Normal: first scale                |
| 10 | `1000000`         | `one million`                                                                                                               | Normal: million                    |
| 11 | `42.5`            | `forty-two point five`                                                                                                      | Normal: decimal                    |
| 12 | `-17`             | `minus seventeen`                                                                                                           | Edge: negative                     |
| 13 | `-3.14`           | `minus three point one four`                                                                                                | Edge: negative decimal             |
| 14 | `I have 42 apples`| `I have forty-two apples`                                                                                                   | Normal: mixed line                 |
| 15 | `007`             | `seven`                                                                                                                     | Edge: leading zeros                |
| 16 | `000123`          | `one hundred twenty-three`                                                                                                  | Edge: many leading zeros           |
| 17 | `0000`            | `zero`                                                                                                                      | Edge: all zeros                    |
| 18 | `0.5`             | `zero point five`                                                                                                           | Edge: zero whole part              |
| 19 | `00.5`            | `zero point five`                                                                                                           | Edge: leading zeros plus decimal   |
| 20 | `999999999999`    | `nine hundred ninety-nine billion nine hundred ninety-nine million nine hundred ninety-nine thousand nine hundred ninety-nine` | Edge: max 12 digits              |

Each test can be run separately. To run a specific test, open **Run → Edit Configurations** in IntelliJ IDEA and pass the test file names as program arguments:

```text
tests/test01_input.txt tests/test01_output.txt
```

This makes it easy to verify that the program produces exactly the expected output for every input file.

---

## Conclusion

During this project I learned a lot of new things about Java and about programming in general.

First, I learned how to work with **strings and characters**. Methods such as `charAt`, `toCharArray`, and the `Character` class helped me inspect and modify text. I also learned how ASCII codes work and how to convert between `char` and `int`.

Second, I learned how to **read from and write to files** using `Scanner` and `PrintWriter`. This was the first time I worked with file input and output, and it showed me that a program does not have to rely only on the console.

Third, I learned how to **split a problem into small, single-purpose methods**. The program has about thirty functions, and each of them does exactly one thing. This made the code much easier to debug, because when something went wrong, I could immediately see which method was responsible.

Fourth, I learned how to handle **edge cases**. Zero, negative numbers, leading zeros, decimals, mixed lines, and maximum-length numbers are all cases that can easily break a naive implementation. Writing tests for each of them helped me make the program more reliable.

Finally, I understood why using `long` instead of `int` matters when working with large values. The maximum supported number in this project has twelve digits, which is far beyond the range of `int`.

In the future, this project could be improved in several ways:

- add support for **ordinal numbers** such as `first`, `second`, and `twenty-third`
- add a **currency mode** that outputs `one hundred twenty-three dollars and forty-five cents`
- support **languages other than English** by replacing the word arrays
- add **JUnit tests** for automated verification of every method
- replace string concatenation with `StringBuilder` in places where performance matters

Overall, this project helped me understand how a relatively simple idea (converting numbers to words) can be implemented in a clean, structured, and testable way.

---

## How to Run

1. Place `input.txt` in the project root, next to the `src` folder.
2. Run `NumberToTextConverter.main()` in IntelliJ IDEA.
3. The program creates `output.txt` in the same folder with the converted results.

Alternatively, pass the file names as program arguments:

```bash
java NumberToTextConverter tests/test01_input.txt tests/test01_output.txt
```
