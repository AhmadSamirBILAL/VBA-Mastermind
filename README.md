# Excel Color Mastermind (VBA-Driven)

A lightweight, interactive color-guessing Mastermind game built directly into Microsoft Excel using VBA (Visual Basic for Applications) and custom Graphical UserForms.

---

## 🎮 Features

- **Graphical UserForm Interface**: Play the game in a dedicated window, keeping the gameplay separate from raw spreadsheet manipulation.
- **Dynamic Color Rotation**: Click on the guess boxes to cycle through colors. Each box tracks its own color rotation independently.
- **Adjustable Difficulty Levels**: Four difficulty options (Very Hard, Hard, Medium, Easy) that adjust the maximum trials allowed (8, 10, 12, or 14 tries).
- **Propositions Tracking**: Guesses are recorded directly on the spreadsheet with real-time evaluation:
  - `+` : Correct color and correct position.
  - `-` : Correct color but incorrect position.
  - `x` : Color is not in the secret code.
- **Duplicate Prevention**: The secret code generator ensures the 4 randomly drawn colors are completely unique.

---

## 🚀 How to Play

1. Open [Master-mind.xlsm](file:///C:/Users/ahmad/Documents/UTBM/TC/TC01/IF1A/Master-mind.xlsm) in Microsoft Excel.
2. **Enable Macros** when prompted by Excel's security bar.
3. Select your desired difficulty level using the option buttons.
4. Click **NEW GAME** then click **PLAY**.
5. Click on the gray boxes to cycle through the available colors and make your guess.
6. Once you are satisfied with your selection, click the **Validate** button.
7. Use the feedback (`+`, `-`, `x`) written on the `propositions` worksheet to deduce the secret combination before running out of tries!
