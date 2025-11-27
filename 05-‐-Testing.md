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


**Expected Behavior:**
- Parsed list size → `1`
- Question fields:
  - Category → `"Math"`
  - Value → `100`
  - QuestionText → `"What is 1+1?"`
  - CorrectAnswer → `"A"`

**If wrong or malformed data is entered:**
- Missing headers → parser may fail or throw an exception depending on implementation.
- Non-numeric value field → should throw a parsing error or NumberFormatException.
- Missing options (A/B/C/D) → parser should either set defaults or throw, depending on design.

---

## 2. Test: `testXMLParser`

**Purpose:**  
Validates that the XML parser can process well-formed XML question files.

**Test File Content (excerpt):**
```xml
<QuestionItem>
    <Category>Math</Category>
    <Value>100</Value>
    <QuestionText>What is 1 + 1?</QuestionText>
    <Options>
        <A>1</A>
        <B>2</B>
        <C>3</C>
        <D>4</D>
    </Options>
    <CorrectAnswer>B</CorrectAnswer>
</QuestionItem>
