# Design Pattern Justification and Usage

The project makes use of several object-oriented design patterns to improve structure, flexibility, and maintainability. Each pattern was selected based on specific requirements of the Jeopardy game and contributes directly to the project’s modular architecture.

---

## Factory Pattern – Question File Parsing

The system supports loading questions from XML, JSON, and CSV files. To avoid hard-coding parsing logic inside the game engine, the Factory Pattern is used to determine which parser to instantiate based on the file extension.

This approach allows the program to support additional file formats without modifying existing classes. The `ParserFactory` selects the appropriate parser implementation (`XMLQuestionParser`, `JSONQuestionParser`, or `CSVQuestionParser`) at runtime. This keeps parsing logic isolated and maintains a clean separation of responsibilities.

---

## Command Pattern – Handling Player Actions

Answering a question involves several steps: checking correctness, adjusting the player’s score, updating the scoreboard, and logging the action. The Command Pattern wraps these steps into a single executable object (`AnswerCommand`).

The `RemoteControl` class acts as the invoker responsible for executing the command. This design keeps the game engine simple, makes individual actions easier to test, and allows features such as undo functionality to be added in the future if needed.

---

## Observer Pattern – Scoreboard Updates

The scoreboard must remain up to date as players answer questions. Using the Observer Pattern, the scoreboard listens for score changes and updates automatically.

The `ScoreBoard` class implements a simple observer structure that can be easily extended or replaced. This pattern ensures loose coupling between UI elements and game logic, making the system more adaptable.

---

## Strategy Pattern – Report Generation

The project supports generating reports in multiple formats. Because each report format requires its own output process, the Strategy Pattern is used.

The `ReportGenerator` works with a `ReportStrategy` interface, and each format—such as `TextReportStrategy` or `PDFReportStrategy`—provides its own implementation. This makes it simple to add new report types without modifying existing report-generation code.

---

# Application of SOLID Principles

## Single Responsibility Principle

Each major class has a single, clearly defined purpose.  
Examples include:

- `EventLogger` handles logging only  
- `ReportGenerator` coordinates report output  
- Each parser class is responsible for its specific file format  
- Command classes focus solely on processing player actions  

This prevents bloated classes and keeps the codebase easy to understand and maintain.

---

## Open/Closed Principle

New functionality—such as additional file formats or report types—can be added by creating new parser or strategy subclasses without modifying existing code. This is achieved through the use of interfaces and design patterns that promote extension rather than modification.

---

## Liskov Substitution Principle

Any parser can be used wherever a `QuestionParser` is expected, and any strategy can be used wherever `ReportStrategy` is referenced. Because components depend on abstractions instead of concrete implementations, they can be interchanged without breaking existing functionality.

---

## Interface Segregation Principle

Interfaces in the system are intentionally small and focused.  
Examples include:

- `Command`  
- `ScoreObserver`  
- `ReportStrategy`  
- `QuestionParser`  

Each interface defines a minimal set of behaviors, ensuring that classes are never forced to implement methods they do not need.

---

## Dependency Inversion Principle

High-level components depend on abstractions rather than concrete classes.  
For example:

- The game engine depends on the `QuestionParser` interface instead of specific parser implementations  
- The report generator depends on the `ReportStrategy` interface instead of a specific output format  

This approach improves flexibility and makes the system easier to extend.

