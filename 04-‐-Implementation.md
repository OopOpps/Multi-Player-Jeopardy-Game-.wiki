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