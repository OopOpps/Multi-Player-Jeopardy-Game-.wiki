## Implementation

### 1. Loading Game Files
The system supports loading questions from **CSV**, **JSON**, or **XML** files.  
The user is prompted at startup to either provide a file path or press Enter to load the default sample file.

- If the file is found, it is passed to the appropriate parser.
- If not, an error message is displayed.

### Supported Formats

#### **CSV Format**
- Each line represents a question category entry.
- Columns typically include:
  - Category
  - Question
  - Answer
  - Points
- The CSV is read using a buffered file reader.
- Rows are parsed by splitting on commas.
- Parsed rows are converted into `Question` objects and stored in their respective categories.

#### **JSON Format**
- The JSON file contains an array of categories.
- Each category has a list of question objects with:
  - "question"
  - "answer"
  - "points"
- Parsed using a JSON library.
- Each JSON object is mapped to internal `Question` and `Category` classes.

#### **XML Format**
- Root element contains multiple `<category>` nodes.
- Each category node contains `<question>` entries.
- Each `<question>` includes:
  - `<text>`
  - `<answer>`
  - `<points>`
- XML is parsed using a DOM parser.
- Nodes are converted into Java objects for game use.

---

### 2. Game Engine Flow
1. Categories and questions are loaded from the selected file.
2. The game initializes a list of players.
3. The board is displayed with categories and point values.
4. A player selects a category and question value.
5. The question is presented; the player enters an answer.
6. The answer is checked, and the player’s score is updated.
7. The game continues until all questions are answered.
8. The system generates a final score report.

---

### 3. Reporting System (Strategy Pattern)
The project uses the **Strategy Pattern** to generate different output formats.

Available strategies:
- `TextReportStrategy` – outputs a plain-text summary.
- `PDFReportStrategy` – outputs a PDF-like text file (simulated PDF content).

`ReportGenerator` selects and executes the chosen strategy at runtime:
```java
reportGenerator.setStrategy(new TextReportStrategy());
reportGenerator.generateReport(players);
