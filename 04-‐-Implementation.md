## 1. Loading Game Files

**Supported Formats:**

**CSV Format:**
- Flexible column structure with headers: Category, Value, QuestionText/Question, CorrectAnswer, OptionA, OptionB, etc.
- Automatically detects option columns and maps to multiple-choice format

**JSON Format:**
- Array of question objects, each containing:
  - "Category"
  - "Value" 
  - "QuestionText" or "Question"
  - "CorrectAnswer"
  - "Options" object with key-value pairs

**XML Format:**
- Root contains multiple `<QuestionItem>` elements
- Each question has: `<Category>`, `<Value>`, `<QuestionText>`, `<CorrectAnswer>`, `<Options>`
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

## 3. Reporting System (Strategy Pattern)

The system uses the Strategy Pattern for generating game reports:

**Available Strategies:**
- `TextReportStrategy` - generates detailed text summary with turn-by-turn gameplay
- `PDFReportStrategy` - creates formatted PDF documents using Apache PDFBox

**Usage:**
```java
ReportGenerator.generate(
    Path.of("report.txt"), 
    gameId, players, turnHistory, 
    new TextReportStrategy()
);