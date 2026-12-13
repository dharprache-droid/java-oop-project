# Word & Character Counter — Java Swing OOP Project

A structured, event-driven desktop application built with **Java Swing** following **Object-Oriented Programming (OOP)** principles. This project analyzes any sentence or paragraph in real time and displays detailed text statistics through a clean, modern graphical user interface.

---

## 1. Project Overview & Objective

The **Word & Character Counter** is designed to provide instant and accurate text analysis for students, writers, and developers. Originally built as a console-based Java program, it has been upgraded into a modular, user-friendly GUI application that counts:

- **Total Words**
- **Total Characters** (including spaces and punctuation)
- **Total Spaces**
- **Total Vowels** (`a, e, i, o, u` — case-insensitive)
- **Total Consonants** (excluding digits, spaces, and special symbols)

### Project Objectives
- Apply core **OOP principles** (Abstraction, Encapsulation, Inheritance, Polymorphism) in a real Java project.
- Separate business logic from graphical user interface (GUI) code.
- Implement responsive **event-driven programming** using Java Swing listeners.
- Handle common text-processing edge cases accurately.

---

## 2. Project Outline & GUI Architecture

The application interface is divided into **4 main sections**:

1. **Header Panel (Top):**
   - Displays the application title (**Word & Character Counter**) and a short user instruction.
2. **Input Panel (Left):**
   - Features a scrollable multi-line `JTextArea` wrapped inside a `JScrollPane` with automatic line and word wrapping.
3. **Analysis Results Panel (Right):**
   - Displays **5 color-coded statistic cards** (`TOTAL WORDS`, `TOTAL CHARACTERS`, `TOTAL SPACES`, `TOTAL VOWELS`, `TOTAL CONSONANTS`) for clear readability.
4. **Control Bar (Bottom):**
   - **Live Count Checkbox:** Enables or disables automatic real-time updates while typing.
   - **Analyze Button:** Manually triggers text analysis when Live Count is turned off.
   - **Sample Text Button:** Loads a sample sentence for quick testing and demonstration.
   - **Clear Button:** Clears the input field and resets all counters to `0`.
   - **Exit Button:** Safely terminates the application.

---

## 3. Key Features

- **Real-Time Live Counting:** Automatically updates statistics on every keystroke using `DocumentListener`.
- **Manual Analysis Mode:** Supports on-demand counting via the **Analyze** button.
- **Multi-Line Text Support:** Handles single sentences as well as long paragraphs.
- **Edge-Case Safe:**
  - Empty or whitespace-only input accurately reports `0` words.
  - Multiple consecutive spaces between words are handled correctly using regex (`\\s+`).
  - Numbers, spaces, and punctuation marks are ignored when counting vowels and consonants.
- **Custom Styled UI:** Smooth rounded buttons with hover/click effects and clean card borders.

---

## 4. OOP Concepts Applied

| OOP Principle | Class / Interface | How It Is Used |
| :--- | :--- | :--- |
| **Abstraction** | `interface TextAnalyzer` | Declares the `analyze(String sentence)` contract without exposing internal implementation details. |
| **Encapsulation** | `class TextStatistics` | Keeps all 5 count fields (`words`, `characters`, `spaces`, `vowels`, `consonants`) `private final` and provides public getter methods. |
| **Polymorphism** | `class WordCounterService` | Implements `TextAnalyzer`; the GUI interacts through the `TextAnalyzer` interface reference for loose coupling. |
| **Inheritance** | `class WordCounterGUI` | Extends `javax.swing.JFrame` to build and manage the desktop application window. |
| **Separation of Concerns** | All classes | Separates data (`TextStatistics`), logic (`WordCounterService`), UI (`WordCounterGUI`), and startup (`WordCounter`). |

---

## 5. How the Counting Logic Works

1. **Word Count:**
   - Trims leading and trailing whitespace using `sentence.trim()`.
   - If the trimmed string is not empty, splits it by one or more whitespace characters (`text.split("\\s+")`) and counts the resulting tokens.
2. **Character Count:**
   - Uses `sentence.length()` to return the exact total number of characters.
3. **Space Count:**
   - Iterates through every character in the string and increments the space counter whenever `ch == ' '`.
4. **Vowel & Consonant Count:**
   - Verifies each character with `Character.isLetter(ch)` so numbers and symbols are excluded.
   - Converts the letter to lowercase and checks against `'a'`, `'e'`, `'i'`, `'o'`, `'u'` for vowels; all other letters are counted as consonants.

---

## 6. Technologies Used

- **Programming Language:** Java (JDK 8 or higher)
- **GUI Toolkit:** Java Swing & AWT (`JFrame`, `JPanel`, `JTextArea`, `JScrollPane`, `JButton`, `JCheckBox`, `DocumentListener`, `ActionListener`)
- **IDE Compatibility:** Eclipse / NetBeans / IntelliJ IDEA

---

## 7. Project Structure

```text
src/
└── WordCounter.java
    ├── interface TextAnalyzer        (Abstraction)
    ├── class TextStatistics          (Encapsulation / Model)
    ├── class WordCounterService      (Polymorphism / Logic)
    ├── class WordCounterGUI          (Inheritance / Swing UI)
    └── public class WordCounter      (Main Entry Point)
```

*(Note: If organized inside a package such as `package wordcounter;`, place the file inside `src/wordcounter/WordCounter.java`.)*

---

## 8. How to Run the Project

### Option 1: Using an IDE (Eclipse / NetBeans / IntelliJ IDEA)
1. Open or create a Java project and place `WordCounter.java` inside the `src` folder.
2. Ensure the `package` declaration matches your folder structure (remove `package ...;` if using the default package).
3. Right-click `WordCounter.java` and select **Run As → Java Application** (or **Run File**).

### Option 2: Using Command Prompt / Terminal
```bash
javac WordCounter.java
java WordCounter
```

---

## 9. Sample Input & Output

**Input:**
```text
Java is an Object Oriented Programming language.
```

**Output:**
- **Total Words:** `7`
- **Total Characters:** `48`
- **Total Spaces:** `6`
- **Total Vowels:** `18`
- **Total Consonants:** `23`

---

## 10. Future Improvements

- Add **Sentence**, **Line**, and **Paragraph** counters.
- Add **File Import (`.txt`)** and **Export Report** options.
- Add a **Dark Mode / Light Mode** toggle.
- Display **Word Frequency** (most repeated words).

---

## 11. Author

- **Name:** Your Name
- **Student ID:** Your ID
- **Course:** Object-Oriented Programming (Java)
- **Submitted To:** Your Instructor / Ma'am Name
