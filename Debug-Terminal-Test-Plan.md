# Debug Terminal Test Plan

To ensure the reliability and correctness of the debug terminal, testing is divided into three main layers: the `Terminal` component for state management, the `Shell` interpreter for language execution, and the `Initializer` for bootstrapping the command environment. Tests primarily use JUnit assertions with a mock `TestConsole` to capture and verified any output.

## `Terminal` Component
This component manages the terminal's state, including its visibility and command history. Testing focuses on verifieding this state management. Java reflection is used to access private fields for asserting the internal state of the command history.

### `toggleIsOpen()`
Verified that the terminal's visibility state cycles correctly. The test calls `toggleIsOpen()` multiple times and asserts that `isOpen()` returns the expected sequence of `false` -> `true` -> `false`.

### `addCommandToHistory()`
Confirmed that commands are successfully added to the history. The test calls `addCommandToHistory()` and then uses reflection to access the private `commandHistory` `ArrayList`. It asserts that the list size increases and that the last element matches the command that was added.

### History Limit (`MAX_HISTORY`)
Confirmed that the command history does not exceed its predefined maximum size. The test loops to add more than `MAX_HISTORY` commands. It then uses reflection to assert that the size of the `commandHistory` list is capped at `MAX_HISTORY` and that the oldest command has been correctly dequeued (i.e., the first element is now the second command that was added).

## `Shell` Interpreter
The `Shell` class is the core language engine. Tests for the shell validate its ability to parse, evaluate, handle variables, interact with Java, and manage errors.

### Literals and Basic Evaluation
Verified that the shell can correctly parse and evaluate all primitive data types. The test evaluates strings containing literals for integers, floats, chars, and strings (e.g., `"123;"`, `"12.3;"`, `"'c';"`, `"\"hello\";"`) and asserts that the returned `Object` matches the expected type and value.

### Variable Assignment and Access
Confirmed that variables can be created and their values retrieved. The test executes an assignment statement (e.g., `x = 10;`) followed by an access statement (`x;`) and asserts that the final evaluated result is the assigned value.

### Java Interoperability
Verified that the shell can access and call static Java methods and fields. The test evaluates a statement that calls a static method from the Java standard library (e.g., `.java.lang.Math.abs(-10);`) and asserts that the returned value is correct.

### Error Handling
-   **Syntax Errors**: The test attempts to evaluate a syntactically incorrect string (e.g., `"1 + ;"`). It asserts that a `RuntimeException` (or subclass) is thrown.
-   **Undefined Variables**: The test attempts to evaluate an identifier that has not been assigned a value. It asserts that a `RuntimeException` is thrown.

## `Initializer` and Built-in Commands
These tests validate that the scripts in `Initializer.java` are executed correctly, populating the shell's global environment with a standard library of functions and constants.

### Core Utilities
-   **`print()`**: Verified that the function correctly outputs strings to the console. The test calls `print("hello", 123);` and asserts that the `TestConsole`'s internal buffer contains `"hello123"`.
-   **`exists()`**: Verified that the function correctly checks for the existence of a variable. The test asserts `exists("a");` is `false`, then defines `a = 1;` and asserts `exists("a");` is `true`.
-   **`isClass()`**: Verified that the function correctly distinguishes between Java `Class` objects and instances. The test asserts that `isClass(.java.lang.String);` is `true` and `isClass("a string");` is `false`.

### Scope Management
-   **`setGlobal()` / `getGlobal()`**: Verified that global variables can be set from any scope and retrieved. A function is defined that sets a local variable, and `getGlobal()` is called inside it to assert that the global value is correctly retrieved, bypassing the local one.
-   **`getParentVar()`**: Verified that a function can access a variable from its immediate parent's scope. A nested function structure is created, and the inner function calls `getParentVar("varName")` to assert it can retrieve a variable defined in the outer function.
-   **`returnN()`**: Verified that a value can be returned from multiple nested function scopes. A doubly nested function calls `returnN(2, "value");` and the test asserts that `"value"` is the final result of the outer function call.

### Control Flow and Logic
-   **`if()` / `ifElse()`**: Tests call these functions with both `true` and `false` conditions and assert that the correct function block is executed by checking the return value.
-   **`while()`**: Verified correct loop execution. The test initializes a counter, uses a `while` loop to increment it, and asserts that the counter has the correct value in the end.
-   **`forEach()`**: Verified iteration over a `Range`. The test uses `forEach` to iterate over `Range(1, 5)` and sum the numbers, asserting the final sum is correct.
-   **`and()` / `or()` / `not()`**: Verified logical operations by providing various truthy and falsey inputs and asserting the expected boolean outcome.
-   **`eql()` / `isNull()`**: Verified object comparisons. Tests assert that `eql()` correctly compares different objects and that `isNull()` correctly identifies null and non-null values.
-   **`tryCatch()`**: Verified error handling. One test forces an exception (e.g., by calling `Class.forName` with an invalid name) and asserts that the `catch` block is executed. Another test runs without an error.

### Cheat Commands
-  **`godMode()`**: testGodModeCommand() calls this function and verifies that the set health of the player entity is that set by the `godMode()` command
- **`spawnJetpack()`**: testSpawnJetpackCommand() calls this function and verifies that the jetpack entity is registered with the entity service the correct number of times. 
- **`spawnDash()`**: testSpawnDashCommand() calls this function and verifies that the dash upgrade entity is registered with the entity service the correct number of times.
- **`spawnGlider()`**: testSpawnGliderCommand() calls this function and verifies that the glider entity is registered with the entity service the correct number of times.
- **`spawnAllUpgrades()`**: testSpawnAllUpgrades calls this function and verifies that the upgrade entities are registered with the entity service the correct number of times.
- **`spawnDoorKey()`**: testSpawnDoorKey() calls this function and verifies that the key entity is registered with the entity service the correct number of times.
- **`getGameArea()`**: testGetGameArea() calls this function and verifies that the set up mock game area matches the area obtained through this function. 
- **`goNextLevel()`**: goNextLevel() was visually tested to ensure the player entity went to the next game area when called
- **`fly()`**: fly() was visually tested to ensure the player is able to move vertically when enabled. 
- **`teleport()`**: teleport(x, y) was visually tested to ensure the player could teleport to the desired location after calling this.
- **`printInventory()`**: This function was visually tested to make sure the string to terminal matches the contents of the players inventory