# AnswerCommandTest — Test Suite Documentation

This test suite verifies that the `AnswerCommand` behaves correctly when players answer questions,
whether they are correct, incorrect, undone, or logged. It also confirms that descriptions and scoring
logic work as intended.

---

## 1. Test: `correctAnswerUpdatesScore`

**Purpose:**  
Checks that a correct answer increases the player's score.

**Test Data:**
- Player: "Dee"
- Question Category: "Math"
- Question Value: 100
- Correct Answer: "A"
- Player Input: `"A"`

**Expected Behavior:**
- `isCorrect()` → `true`
- `delta` → `+100`
- Player score should become `100`

**If wrong data is entered:**
- If the player input is not `"A"`, the command must *not* treat the answer as correct.
- Score must not increase.
- `isCorrect()` should return `false`.

---

## 2. Test: `incorrectAnswerUpdatesScore`

**Purpose:**  
Confirms that an incorrect answer penalizes the player.

**Test Data:**
- Player: "Frank"
- Question Category: "Math"
- Question Value: 100
- Correct Answer: "A"
- Player Input: `"B"` (incorrect)

**Expected Behavior:**
- `isCorrect()` → `false`
- `delta` → `-100`
- Player score should become `-100`

**If the wrong kind of data is entered:**
- If the input is an option *not* in the map (e.g., `"Z"`), the system should still treat it as wrong.  
- Score must decrease by the question value.  
- No crash or exception should happen in normal operation.

---

## 3. Test: `undoRevertsScore`

**Purpose:**  
Verifies the Command pattern’s undo functionality.

**Test Data:**
- Player: "Charlie"
- Input Answer: `"A"` (correct)
- Initial Score: `0`

**Expected Behavior:**
1. After `execute()`:
   - Score = `100`
2. After `undo()`:
   - Score returns to `0`

**If undo is called without execute():**
- Score should remain unchanged.
- No exception should occur; the command should safely handle this.

---

## 4. Test: `descriptionContainsPlayerAndQuestionInfo`

**Purpose:**  
Ensures that the generated description string contains readable, useful information.

**Test Data:**
- Player: "Dennis"
- Question Category: "Math"
- Question Value: `100`

**Expected Behavior:**
The `getDescription()` output should contain:
- `"Dennis"`
- `"Math"`
- `"100"`

**If data is missing or wrong:**
- If the player name is empty, the description should still generate (but will not contain a name).
- If the question has null fields, the description must not throw an exception.

---

## Utility Methods Used in the Tests

### `makeSampleQuestion()`
Creates a consistent question with:
- Category: `"Math"`
- Value: `100`
- Options:  
  - A → `"2"` (correct)  
  - B → `"3"`  
  - C → `"4"`  
  - D → `"5"`

### `testerScoreboard()`
A no-op `ScoreObserver` used to avoid side effects during tests.

### `@TempDir`
Each test uses a temporary directory for its own CSV log file:
- `"correct.csv"`
- `"incorrect.csv"`
- `"undo.csv"`
- `"desc.csv"`

These ensure isolated, non-conflicting logging during test execution.

---

# EventLoggerTest — Test Suite Documentation

This test suite verifies the behavior of the `EventLogger`, ensuring the log file is created correctly,
events are written properly, and header formatting is correct. It also validates that the event log
contains all expected fields after writing entries.

---

## 1. Test: `testEventLoggerCreation`

**Purpose:**  
Confirms that creating an `EventLogger` instance successfully produces a log file on disk.

**Test Data:**
- Log file name: `"test_log.csv"`
- Case ID: `"TEST-GAME"`

**Expected Behavior:**
- `new EventLogger(...)` should return a non-null logger.
- After `logger.close()`, the log file should exist at the given path.

**If wrong data is entered:**
- If the log file path is invalid (e.g., directory does not exist), logger creation would fail with an exception.
- If the case ID is null or empty, the logger should still be created but the resulting CSV may have a blank case ID.

---

## 2. Test: `testEventLogging`

**Purpose:**  
Ensures that calling `logger.log()` writes correct and complete entries to the CSV file.

**Test Data Logged:**
1. `("P1", "Start Game", null, null, null, "", 0)`
2. `("P1", "Select Category", "Math", "100", null, "", 0)`
3. `("P1", "Answer Question", "Math", "100", "A", "CORRECT", 100)`
4. `(null, "Generate Report", null, null, null, "", 0)`

**Expected Output Should Contain:**
- `"TEST-GAME"` (case ID)
- `"P1"`
- `"Start Game"`
- `"Select Category"`
- `"Answer Question"`
- `"Generate Report"`
- `"CORRECT"`

**If wrong data is entered:**
- Null player IDs are allowed (as tested in entry 4).
- Missing fields such as category or answer should still result in a valid CSV row.
- The logger should not crash due to null values; instead it should write empty columns.

---

## 3. Test: `testEventLoggerHeader`

**Purpose:**  
Validates that the CSV file contains the proper header row upon creation.

**Expected Header Columns:**
- `Case_ID`
- `Player_ID`
- `Activity`
- `Timestamp`
- `Category`
- `Question_Value`
- `Answer_Given`
- `Result`
- `Score_After_Play`

**Expected Behavior:**
- Immediately after creating and closing the logger (without logging events), the file should contain the full header row.

**If wrong data is entered:**
- Even with invalid case IDs or an empty file, the logger must still generate the correct header.
- Missing header fields would indicate a formatting error.

---

## Utility: `@TempDir`
Each test uses a temporary directory automatically provided by JUnit:
- Ensures isolated log files for each test.
- Prevents old test data from interfering with new runs.

---

# FileParserTest — Test Suite Documentation

This test suite validates all three file parsers used in the Jeopardy project:

- **CSVQuestionParser**
- **XMLQuestionParser**
- **JSONQuestionParser**

It also verifies the core behavior of the `Question` class.

The tests ensure the system can consistently load Jeopardy questions regardless of file format and correctly reject malformed or invalid inputs.

---

## Test Setup

Each test creates a temporary file using JUnit’s `@TempDir`.  
This ensures:

- No real files are touched  
- Tests remain isolated  
- File content can be safely overwritten  

Every fully valid test question includes:

| Field          | Sample Value       |
|----------------|--------------------|
| Category       | `Math`             |
| Value          | `100`              |
| QuestionText   | `What is 1+1?`     |
| Options (A–D)  | `"0"`, `"1"`, `"2"`, `"3"` |
| CorrectAnswer  | `"A"`, `"B"`, `"C"`, `"D"` |

---

# 1. CSV Parser Tests

## Test: `testCSVParser`

**Purpose:**  
Verify that a correctly formatted CSV file produces a valid `Question` object.

**Test Data Used:**
- Category = `"Math"`
- Value = `100`
- QuestionText = `"What is 1+1?"`
- CorrectAnswer = `"A"`

**Expected Behavior:**
- Parser reads exactly 1 question
- All fields match the input
- CorrectAnswer loads properly

---

# 2. XML Parser Tests

## Test: `testXMLParser`

**Purpose:**  
Verify correct parsing of a fully valid XML structure.

**Expected Behavior:**
- Category, Value, QuestionText match
- Options A–D load correctly
- CorrectAnswer `"B"` is returned

---

# 3. JSON Parser Tests

## Test: `testJSONParser`

**Purpose:**  
Verify proper parsing of a valid JSON array of Question objects.

**Expected Behavior:**
- JSON parser returns exactly 1 Question
- Category = `"Math"`
- Value = `100`
- Options load all four keys (A, B, C, D)
- CorrectAnswer = `"C"`

---

# 4. Question Class Test

## Test: `testQuestionClass`

**Purpose:**  
Ensure the `Question` object stores and retrieves its fields properly.

**Expected Behavior:**
- Category → `"Test"`
- Value → `100`
- QuestionText → `"Test question?"`
- CorrectAnswer → `"A"`
- Options map stores `"A" = "Answer A"`

---

# Invalid Data Handling (General Rules)

Even though the test file only checks valid cases, your parsers should:

- Reject **non-numeric** values in the Value field  
- Reject missing fields like CorrectAnswer  
- Reject incorrect values (like "Z") for CorrectAnswer  
- Reject incomplete Option sets  
- Throw an Exception instead of returning invalid Questions  

---

# Summary

This test suite confirms:

- CSV, XML, and JSON parsers correctly load valid questions  
- The Question class works as intended  
- The system avoids loading invalid gameplay data  
- Parsers behave consistently across formats  

These tests ensure stable, predictable behavior for the Jeopardy game's question-loading system.


---
# GameLogicTest — Test Suite Documentation

This test suite validates the core gameplay mechanics of the Jeopardy-style game, focusing on:

- Command pattern execution (`AnswerCommand`)
- Scoring logic for correct and incorrect answers
- Undo functionality
- RemoteControl command execution stack
- Interaction between Player, Question, Logger, and ScoreObserver

It uses a custom `FakeEventLogger` to prevent real file logging.

---

## Test Setup

Before each test:

- A Player `"Carl"` (`ID: P1`) is created.
- A Math question worth **100 points** is created:
  - Text: `"2+2?"`
  - Correct answer: `"A"`
- A `FakeEventLogger` replaces the real logger.
- A no-op `ScoreObserver` is used.

These guarantee isolated, predictable tests.

---

## 1. Test: `testAnswerCommandCorrect`

**Purpose:**  
Verifies the behavior when the player enters the **correct answer**.

**Test Data:**
- Correct answer → `"A"`
- Question value → `100`

**Expected Behavior:**
1. `cmd.execute()`:
   - `isCorrect()` → `true`
   - `delta` → `+100`
   - Player score → `100`
2. `cmd.undo()`:
   - Score returns to → `0`

**If wrong or unexpected data is entered:**
- If the answer is null or empty, the command should treat it as incorrect.
- Player score should never increase unless the correct answer matches.

---

## 2. Test: `testAnswerCommandIncorrect`

**Purpose:**  
Ensures the system correctly handles wrong answers.

**Test Data:**
- Player answer → `"B"`
- Correct answer → `"A"`
- Question value → `100`

**Expected Behavior:**
1. `cmd.execute()`:
   - `isCorrect()` → `false`
   - `delta` → `-100`
   - Player score → `-100`
2. `cmd.undo()`:
   - Score returns to → `0`

**If wrong data is entered:**
- Invalid option (e.g., `"Z"`) → still treated as incorrect.
- Score must not become positive for any incorrect attempt.

---

## 3. Test: `testRemoteControl`

**Purpose:**  
Validates the Command Pattern implementation using the `RemoteControl` class.

**Test Flow:**

### Step 1 — Execute correct command  
`cmd1` with answer `"A"`  
- Score becomes **100**

### Step 2 — Execute incorrect command  
`cmd2` with answer `"B"`  
- Score becomes **0** (100 - 100)

### Step 3 — Undo last command  
Undo incorrect command  
- Score returns to **100**

### Step 4 — Undo again  
Undo correct command  
- Score returns to **0**

**Expected Behavior Summary:**
| Action                   | Expected Score |
|--------------------------|----------------|
| Execute `"A"` (correct)  | 100            |
| Execute `"B"` (incorrect) | 0             |
| Undo incorrect           | 100            |
| Undo correct             | 0              |

**If wrong data is entered:**
- RemoteControl must safely handle undo calls even when no commands exist.
- Commands must always revert score exactly based on the applied delta.

---

## FakeEventLogger

A lightweight subclass of `EventLogger` used to:

- Avoid writing real CSV files during tests.
- Override `log()` to do nothing.
- Maintain compatibility with methods expecting an EventLogger.

---

## Summary

This suite confirms the integrity of:

- Answer evaluation logic  
- Score updates and penalties  
- Undo mechanics  
- Command pattern execution flow  

All of which form the core of the game's interaction model.

---

# PlayerTest — Test Suite Documentation

This test suite verifies the core behavior of the `Player` class.  
The `Player` object represents a game participant, storing:

- A unique ID  
- The player's display name  
- Their running score  

These tests ensure that score updates, identity values, and object initialization behave predictably.

---

# 1. Test: `testPlayerCreation`

**Purpose:**  
Ensures that a newly created Player is initialized correctly.

**Test Data:**
- Player ID → `"P1"`
- Name → `"Vincent"`
- Default Score → `0`

**Expected Behavior:**
- `getId()` returns `"P1"`
- `getName()` returns `"Vincent"`
- `getScore()` returns `0`

**If wrong or unexpected data is used:**
- Null/empty strings for ID or name should be rejected or handled depending on your constructor rules.
- Score must **always start at 0**.

---

# 2. Test: `testPlayerScoring`

**Purpose:**  
Validates the score update mechanism using positive and negative deltas.

**Test Sequence:**
1. Start at `0`
2. `updateScore(100)` → expected: `100`
3. `updateScore(-100)` → expected: `0`
4. `updateScore(200)` → expected: `200`

**Expected Behavior:**
- Score increases correctly for positive values.
- Score decreases correctly for negative values.
- Score updates must be cumulative.

**If invalid scoring values occur:**
- Passing extremely large integers should NOT break the player score.
- Passing non-numeric values is impossible at compile time, but the method must safely handle very large deltas.

---

# 3. Test: `testPlayersUnique`

**Purpose:**  
Ensures two players with different IDs and names are treated as distinct individuals.

**Test Data:**
- Player 1 → ID `"P1"`, Name `"Vincent"`
- Player 2 → ID `"P2"`, Name `"Jules"`

**Expected Behavior:**
- IDs must not match  
- Names must not match  

**If wrong data is used:**
- If both players somehow had identical IDs, game behavior would become undefined (e.g., logging, score tracking).

---

# 4. Test: `testPlayerToString`

**Purpose:**  
This test doesn’t explicitly call `toString()`, but it verifies the internal state of the Player after updating their score.

**Test Data:**
- ID = `"P1"`
- Name = `"Butch"`
- Score update = `+200`

**Expected Behavior:**
- `getId()` → `"P1"`
- `getName()` → `"Butch"`
- `getScore()` → `200`

**If invalid data is entered:**
- Negative scores should only occur from valid negative deltas.
- Player identity fields must never change after construction.

---

# Summary

This test suite confirms:

- Player objects initialize with correct identity and default score  
- Score updates work for positive and negative values  
- Two players with different IDs/names are always unique  
- Player state remains consistent after score changes  

The `Player` class acts as a stable, predictable data model within the game’s architecture.

---

# ProcessMiningLogTest — Test Suite Documentation

This test suite validates the correctness, structure, and robustness of the **process mining event log** produced by the `EventLogger` class.  
Its purpose is to ensure that logs can be used reliably for audit trails, analytics, and process mining tools such as ProM or Disco.

---

# Test Setup

Each test uses:

- A temporary directory (`@TempDir`) so no real files are touched.
- An instance of `EventLogger` pointing to a fresh CSV log file.
- A known case ID such as `"CASE-123"` or `"TEST-CASE"`.

The logger is closed at the end of each test to flush all file output.

---

# 1. Test: `testLogFormat`

**Purpose:**  
Validates that the generated CSV log contains:

- A proper header
- Correct formatting for every row
- Accurate case ID propagation
- Exactly 9 columns per row
- Logged entries for each game activity

---

## Test Data Logged

| Player | Activity          | Category | Q Value | Answer | Result   | Score |
|--------|-------------------|----------|---------|--------|----------|--------|
| P1     | Start Game        | —        | —       | —      | —        | 0      |
| P1     | Select Category   | Science  | 100     | —      | —        | 0      |
| P1     | Answer Question   | Science  | 100     | A      | CORRECT  | 100    |
| null   | Generate Report   | —        | —       | —      | —        | 0      |
| P1     | Exit Game         | —        | —       | —      | —        | 100    |

---

## Expected Behavior

### ✔ Header validation  
The first row must contain:

- `Case_ID`
- `Player_ID`
- `Activity`
- `Timestamp`
- `Category`
- `Question_Value`
- `Answer_Given`
- `Result`
- `Score_After_Play`

### ✔ Content validation  
The file must include all of these activities:

- `"Start Game"`
- `"Select Category"`
- `"Answer Question"`
- `"Generate Report"`
- `"Exit Game"`

### ✔ Row count  
`6` total lines → 1 header + 5 event rows.

### ✔ Column count  
Every event row must contain exactly **9 CSV columns**.

### ✔ Case ID consistency  
`columns[0]` must always be `"CASE-123"`.

---

## Handling Wrong or Unexpected Data

- If a null player ID is logged, the logger must still output a valid row.
- Missing category, question value, answer, or result fields must appear as blank CSV entries (`,,`).
- No row should cause malformed CSV formatting.
- Timestamps must always be populated internally (even if other fields are null).

---

# 2. Test: `testNullValues`

**Purpose:**  
Ensures the logger behaves safely when null values are passed in.

---

## Test Data Logged

| Player | Activity        | Category | Q Value | Answer | Result | Score |
|--------|------------------|----------|---------|--------|--------|--------|
| null   | System Event     | —        | —       | —      | —      | 0      |
| P1     | Player Action    | Category | 200     | B      | WRONG  | -200   |

---

## Expected Behavior

### ✔ Log retains both events  
Must contain:

- `"System Event"`
- `"Player Action"`
- `"WRONG"`
- `"-200"`

### ✔ Null-handling rules  
- Null player IDs are allowed.
- Any null field is written as an empty CSV column.
- The file must not throw errors due to missing values.

---

# Summary

This suite confirms:

- CSV headers are correct and present
- Each row contains exactly 9 columns
- Case ID is consistent across all entries
- Logs correctly include all activities
- Null values are supported without breaking format
- Output is suitable for process mining and auditing systems

This ensures that event logging remains stable, predictable, and analytics-ready.

---

# QuestionTest — Test Suite Documentation

This test suite validates the correctness and reliability of the **Question** model class.  
Its purpose is to ensure that all fields in a `Question` object behave predictably and accurately store the data assigned to them.

---

# Test Setup

Each test creates a new `Question` instance and assigns values to its properties:

- `Category`
- `Value`
- `QuestionText`
- `CorrectAnswer`

No external files, dependencies, or observers are involved.  
These tests focus solely on the integrity of the data stored inside the `Question` object.

---

# 1. Test: `testQuestionCreation`

**Purpose:**  
Verifies that a question correctly stores and returns its assigned values.

---

## Test Data Used

| Category | Value | Question Text        | Correct Answer |
|----------|--------|-----------------------|----------------|
| Physics  | 100    | What is torque?       | B              |

---

## Expected Behavior

### ✔ Field validation  
Each setter should correctly store the value, and each getter should return the same value:

- `getCategory()` → `"Physics"`
- `getValue()` → `100`
- `getQuestionText()` → `"What is torque?"`
- `getCorrectAnswer()` → `"B"`

### ✔ Object stability  
The object should not transform or sanitize the input.

### ✔ No default overrides  
After setting values, no field should revert or change automatically.

---

## Handling Wrong or Unexpected Data

Although this test does not explicitly use invalid inputs, the expected behavior of the `Question` class is:

- If null or empty strings are provided, getters should return those null/empty values unchanged.
- If invalid numeric values (like negatives) are set, the object will still store them because the class performs no validation by default.
- The `Question` class does *not* enforce answer formatting rules.

---

# 2. Test: `testQuestionWithDifferentData`

**Purpose:**  
Ensures that the `Question` class behaves correctly with a completely different dataset.

---

## Test Data Used

| Category  | Value | Question Text          | Correct Answer |
|-----------|--------|-------------------------|----------------|
| Chemistry | 200    | What is an electron?    | C              |

---

## Expected Behavior

### ✔ Accurate field storage  
All getters must return the newly assigned values exactly as provided.

### ✔ Independent from previous test  
This test confirms that different question instances can hold different data without interference.

### ✔ Consistent behavior  
Same reliability as Test #1, but with different content.

---

# Summary

This suite confirms:

- All `Question` fields correctly store assigned values  
- Getter methods reliably return the stored data  
- Objects behave consistently across different inputs  
- No automatic validation or alteration occurs  
- The class is stable even if incorrect or unexpected data is provided  

These tests ensure the `Question` model remains predictable, simple, and safe for use across the rest of the game system.
---

# RemoteControlTest — Test Suite Documentation

This test suite verifies the correctness of the **Command Pattern implementation** used in the Jeopardy game system.  
It validates execution, undo behavior, command stacking, and safe handling of empty undo operations.

All tests use a lightweight in-memory `TestCommand` to avoid side effects and provide predictable measurements of `execute()` and `undo()` calls.

---

# Test Setup

Every test creates:

- A fresh `RemoteControl` instance  
- One or more `TestCommand` objects  

The custom `TestCommand` tracks:

- How many times `execute()` is called  
- How many times `undo()` is called  
- A simple description for debugging or UI use  

This guarantees fully isolated and repeatable tests.

---

# 1. Test: `testRemoteControlExecute`

**Purpose:**  
Ensures that executing a command through `RemoteControl` triggers exactly one call to `execute()` and none to `undo()`.

---

## Test Data Used

| Command | Expected `execute()` | Expected `undo()` |
|---------|------------------------|---------------------|
| cmd     | 1                      | 0                   |

---

## Expected Behavior

### ✔ When `remote.executeCommand(cmd)` is called:
- `cmd.execute()` should run once.
- No undo calls should occur.
- Command should be added to the command history.

---

## Handling Wrong or Unexpected Data

- If a null command were passed, the expected behavior would be to handle it safely (though current implementation may not validate this).
- Commands should never undo themselves automatically when executed.

---

# 2. Test: `testRemoteControlUndo`

**Purpose:**  
Confirms that undoing a command calls `undo()` exactly once on the most recently executed command.

---

## Test Data Used

| Operation        | Expected Result                |
|------------------|--------------------------------|
| Execute command  | executeCount = 1               |
| Undo command     | undoCount = 1                  |

---

## Expected Behavior

### ✔ After execution:
- executeCount → **1**

### ✔ After undoing:
- undoCount → **1**

---

## If Unexpected Conditions Occur

- Undo should never increase executeCount.
- Undo should not affect unrelated commands.

---

# 3. Test: `testRemoteControlMultipleCommands`

**Purpose:**  
Validates stack-like (LIFO) undo behavior with multiple commands.

---

## Test Sequence

1. Execute `cmd1`
2. Execute `cmd2`
3. Undo → should undo `cmd2`
4. Undo → should undo `cmd1`

---

## Expected Behavior Summary

| Step | Action            | cmd1 execute | cmd1 undo | cmd2 execute | cmd2 undo |
|------|--------------------|---------------|-------------|---------------|-------------|
| 1    | Execute cmd1       | 1             | 0           | 0             | 0           |
| 2    | Execute cmd2       | 1             | 0           | 1             | 0           |
| 3    | Undo last → cmd2   | 1             | 0           | 1             | 1           |
| 4    | Undo last → cmd1   | 1             | 1           | 1             | 1           |

---

## Expected Behavior

- Undo order must always follow **Last-In, First-Out**.
- Each command's undo count must match exactly one undo call.

---

# 4. Test: `testRemoteControlUndoEmpty`

**Purpose:**  
Ensures the system handles an undo attempt **when no commands exist**.

---

## Expected Behavior

### ✔ No errors or exceptions  
Calling `undoLast()` on an empty history must not crash the system.

### ✔ Test passes if program remains stable  

This reflects real gameplay safety:  
Undo should not break the game even when nothing is available to undo.

---

# Summary

This suite confirms that:

- Commands execute exactly once when triggered  
- Undo operations correctly reverse the latest command  
- Multiple commands are undone in the correct LIFO order  
- Empty undo operations are safely ignored  
- RemoteControl maintains predictable and correct command history behavior  

These tests verify the reliability of the command stack—a critical component of the game’s rewind, mistake correction, and action logging subsystems.
---
# ReportGeneratorTest — Test Suite Documentation

This test suite validates the functionality of the **ReportGenerator** class with different reporting strategies.  
Its purpose is to ensure that game results can be reliably output in **text** and **PDF** formats, accurately reflecting players, scores, and turn history.

---

# Test Setup

Each test uses:

- A temporary directory (`@TempDir`) to prevent real file writes.
- A list of `Player` objects with pre-defined scores.
- A `turnHistory` list simulating gameplay activity.
- Either `TextReportStrategy` or `PDFReportStrategy` to generate the output.

Reports are checked for existence, content correctness, and non-zero size (for PDF).

---

# 1. Test: `testReportGeneratorWithTextStrategy`

**Purpose:**  
Validates that a text report is correctly generated with multiple players and turn history.

---

## Test Data Used

| Player ID | Name     | Score | Turn History Entry                                      |
|-----------|----------|-------|--------------------------------------------------------|
| P1        | Vincent  | —     | "Vincent: Math for 100 points — WRONG (-100 points)"  |
| P2        | Jules    | —     | "Jules: Pop Culture for 200 points — CORRECT (+200 points)" |

---

## Expected Behavior

### ✔ File generation  
- Report file exists at the specified path.

### ✔ Content verification  
The text file must contain:

- `"JEOPARDY PROGRAMMING GAME REPORT"`
- `"Case ID: TEST-GAME"`
- `"Players: Vincent, Jules"`
- `"Final Scores:"`

### ✔ Score and turn history reflection  
- Each player's turn is correctly reflected with points awarded or subtracted.
- Total scores are correctly summarized.

---

## Handling Wrong or Unexpected Data

- If turn history is empty or null, the report should still generate with player names and final scores (default 0).
- Missing or malformed player names should appear as-is in the report.
- The system should not throw exceptions when data is incomplete.

---

# 2. Test: `testReportGeneratorWithPDFStrategy`

**Purpose:**  
Validates PDF report generation with a single player and a single turn.

---

## Test Data Used

| Player ID | Name | Score | Turn History Entry                       |
|-----------|------|-------|-----------------------------------------|
| P1        | Joe  | —     | "Joe: Science for 100 points — CORRECT (+100 points)" |
| P2        | Mama | —     | —                                       |

---

## Expected Behavior

### ✔ File generation  
- Report file exists at the specified PDF path.
- File size > 0 bytes (not empty).

### ✔ Content verification (indirect)  
- PDF generation succeeds without errors.
- All player and turn history information is included internally.

---

## Handling Wrong or Unexpected Data

- If turn history is empty, the PDF should still contain player information and a final score section.
- Multiple players or unusual names should be handled gracefully.

---

# 3. Test: `testReportGeneratorWithEmptyData`

**Purpose:**  
Ensures safe report generation when only a single player exists and no turns were played.

---

## Test Data Used

| Player ID | Name   | Score | Turn History |
|-----------|--------|-------|--------------|
| P1        | Johnny | 0     | —            |

---

## Expected Behavior

### ✔ File generation  
- Report file exists at the specified path.

### ✔ Content verification  
The text report must contain:

- `"Case ID: EMPTY-GAME"`
- `"Players: Johnny"`
- `"Final Scores:"`
- `"Johnny: 0"`

---

## Handling Wrong or Unexpected Data

- No turn history should not cause errors.
- The report should still reflect accurate final scores (0 for players with no recorded turns).
- Missing or null player data should not crash the generator.

---

# Summary

This suite confirms:

- Reports are generated correctly in both text and PDF formats.
- Player names, turn history, and scores are accurately reflected.
- Empty datasets or missing turn history do not break report generation.
- Generated files exist and are non-empty (especially PDFs).

These tests ensure that the **ReportGenerator** reliably produces analytics-ready game reports in multiple formats.

