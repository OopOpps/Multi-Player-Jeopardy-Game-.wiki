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
