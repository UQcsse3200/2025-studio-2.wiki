# Debug Terminal

## TL;DR: Quick Command Reference

-   **Toggle terminal with** `` Ctrl + ` `` (Grave key, below Esc)
-   **Execute commands with** `` Ctrl + Enter ``
-   **End all statements with** ``;``

### Core Functions and Constants

| Name | Type | Signature / Value | Description |
| :--- | :--- | :--- | :--- |
| **`globalThis`** | Constant | `Shell`  | A reference to the current `Shell` instance. |
| **`true`** | Constant | `true` | Boolean `true`. |
| **`false`** | Constant | `false` | Boolean `false`. |
| **`Shell`** | Constant | `Shell.class` | The Java `Class` object for the `Shell` interpreter. |
| **`Range`** | Constant | `Shell.RangeClass` | The Java `Class` object for creating numerical ranges, for use in `forEach` loops. e.g., `forEach(Range(1, 10), print);` |
| **`print`** | Function | `(...stuff)` | Prints one or more arguments to the terminal. |
| **`println`** | Function | `(...stuff)` | Prints one or more arguments to the terminal and a newline character. |
| **`setGlobal`** | Function | `(name, value)` | Sets a variable in the global scope, making it accessible from anywhere. |
| **`getGlobal`** | Function | `(name)` | Retrieves a variable from the global scope, bypassing any local variables with the same name. |
| **`exists`** | Function | `(variableName)` | Returns `true` if a variable with the given name exists in the current scope. |
| **`getParentVar`**| Function | `(key)` | Retrieves a variable from the direct parent function's scope. Does not work for the global scope. |
| **`isClass`** | Function | `(obj)` | Returns `true` if the provided object is a Java `Class` type. |

### Conditional Logic & Control Flow

| Name | Type | Signature | Description |
| :--- | :--- | :--- | :--- |
| **`return`** | Constant | `Shell.ReturnValueClass` | The class used to return a value from a function. Use as `return(value);`. |
| **`returnN`** | Function | `(n, value)` | Returns a `value` from `n` nested function scopes. `returnN(1, v)` is equivalent to `return(v)`. |
| **`if`** | Function | `(condition, functionIfTrue)` | Executes `functionIfTrue` if the `condition` evaluates to a truthy value. |
| **`ifElse`** | Function | `(condition, funcIfTrue, funcIfFalse)` | Executes `funcIfTrue` if `condition` is truthy, otherwise executes `funcIfFalse`. |
| **`while`** | Function | `(condition, loopBodyFunc)` | Executes `loopBodyFunc` repeatedly as long as `condition` evaluates to a truthey value. |
| **`forEach`** | Function | `(iterable, functionPerItem)` | Executes `functionPerItem` for each item in an `iterable` (like an array or `Range`). |
| **`tryCatch`** | Function | `(tryBlock, catchBlock)` | Executes `tryBlock`. If a `ShellException` is thrown, executes `catchBlock`. |
| **`eql`** | Function | `(a, b)` | Performs a deep equality check on two Java objects. Returns `true` if they are equal. |
| **`and`** | Function | `(a, b)` | Returns `true` if both `a` and `b` are truthy. |
| **`or`** | Function | `(a, b)` | Returns `true` if either `a` or `b` is truthy. |
| **`not`** | Function | `(a)` | Returns `true` if `a` is falsey, and `false` if `a` is truthy. |
| **`isNull`** | Function | `(a)` | Returns `true` if the object `a` is `null`. |

### Game Control & State

| Name | Type | Signature | Description |
| :--- | :--- | :--- | :--- |
| **`debug`** | Function | `(active)` | Toggles the physics debug wireframe view. Takes a truthy (`true`, `1`) or falsey (`false`, `0`) value. |
| **`pause`** | Function | `()` | Pauses the game in the background by setting the time scale to `0`. |
| **`resume`** | Function | `()` | Resumes the game in the background by re-applying the last `setTimescale` value. |
| **`setTimescale`**| Function | `(scale)` | Sets the game's time scale. `1.0` is normal speed, `0.5` is half-speed, `0.0` is paused. |

### Entity Manipulation

| Name | Type | Signature | Description |
| :--- | :--- | :--- | :--- |
| **`getPlayer`** | Function | `()` | Finds and returns the player entity by checking for `InventoryComponent`. Returns `null` if not found. |
| **`getEntities`** | Function | `()` | Returns a Java `Array` of all currently registered game entities. |
| **`getEntityById`**| Function | `(id)` | Finds and returns a single entity that matches the given integer `id`. Returns `null` if not found. |

### Service Accessors

| Name | Type | Signature | Description |
| :--- | :--- | :--- | :--- |
| **`ServiceLocator`**| Constant | `ServiceLocator.class` | The Java `Class` for the `ServiceLocator`. |
| **`TerminalService`**| Constant | `TerminalService.class` | The Java `Class` for the `TerminalService`. |
| **`entityService`** | Function | `()` | Returns the `EntityService` instance. |
| **`renderService`** | Function | `()` | Returns the `RenderService` instance. |
| **`physicsService`**| Function | `()` | Returns the `PhysicsService` instance. |
| **`inputService`** | Function | `()` | Returns the `InputService` instance. |
| **`resourceService`**| Function | `()` | Returns the `ResourceService` instance. |
| **`timeSource`** | Function | `()` | Returns the `GameTime` instance. |

### Debugging Utilities

| Name | Type | Signature | Description |
| :--- | :--- | :--- | :--- |
| **`inspect`** | Function | `(obj)` | Prints all public fields and methods of a Java object instance or a `Class` object. |
| **`env`** | Function | `()` | Returns the `Environment` object, allowing you to see all current global and local variables. |
| **`help`** | Constant | `String` | A pre-formatted string containing a summary of all commands. Use with `print(help);`. |
| **`debugRender`** | Function | `()` | Toggles the debug renderer, which visualises all colliders |
| **`printInventory`** | Function | `()` | Prints all inventory contents from all bags to the terminal in a readable format. |

### Cheat Commands
| Name | Type | Signature | Description |
| :--- | :--- | :--- | :--- |
| **`godMode`** | Function | `()` | Grants the player immunity to all damage. |
| **`spawnJetpack`** | Function | `()` | Spawns the jetpack upgrade at the player entity's world position. |
| **`spawnGlider`** | Function | `()` | Spawns the glider upgrade at the player entity's world position. |
| **`spawnDash`** | Function | `()` | Spawns the dash upgrade at the player entity's world position. |
| **`spawnAllUpgrades`** | Function | `()` | Spawns all player upgrades at the player entity's world position. |
| **`spawnDoorKey`** | Function | `()` | Spawns a door key at the player entity's world position. |
| **`getGameArea`** | Function | `()` | Returns the current game area. |
| **`goNextLevel`** | Function | `()` | Switches the game area to the next level |
| **`fly`** | Function | `()` | Toggles flight for the player, allowing them to move vertically. |
| **`teleport`** | Function | `(x, y)` | Teleports the player to coordinates (x, y). |
| **`setSpeed`** | Function | `(x, y)` | Sets the horizontal and vertical speed of the player. |
| **`setHealth`** | Function | `(amount)` | Sets the players health to amount. |
---

## Pitfalls

These would ideally be at last, but here so you don't miss them.

1. There is a reason why `exists` exists. If a variable is set to null, the identifier is considered deleted.
  Eg: `a = () {} (); print(a);` will cause an error, use `if(exists("a"), () { print(getParentVar("a")); });` instead.
2. `return()` is just a value not a keyword. This means you can have an instance of return without actually returning anything. Infact, this is how returnN function is implemented.
  ```java
  () {
    "Does Not return";
    () {} (x = return(123));

    "This will print `ReturnValue(123)`";
    print(x);

    "This will cause the function to return 123";
    x;
  } ();
  ```
3. This language doesn't really have any keywords, so you can just reassign any of these functions or so called 'constants'. But it is highy advised against.
4. The recommended way to pass variables through function scopes is to use `setGlobal(".age", age);` to set a variable `age` and then `getGlobal(".age")` in the sub-function to get it. This will likely be faster then getParent.
5. The language does NOT coerce types, so you can't use integers instead of floats (must use `5.0` and not `5`).
6. No mathematical operators like `+`, `-`, `*`, `/` are provided.
7. `a = b().c;` pattern does not work. Use `a = b(); a = a.c;` instead.

## Intro

The debug terminal is a scriptable in-game console for debugging, inspection and game manipulation. It has direct Java interoperability.
The game pauses when terminal is opened, allowing you to execute scripts that can interact with any part of the game's code.

The terminal's provides a flexible scripting language that can:
-   Access core game services (`EntityService`, `PhysicsService`, etc.).
-   Manipulate game entities.
-   Instantiate any Java class and call its methods.
-   Define new functions and variables on-the-fly.

## Components

The terminal system is made using several interconnected classes:

1.  **`Shell`**: The self-contained interpreter for the scripting language.
2.  **`Initializer`**: This bootstraps the `Shell` environment by executing a few predefined scripts to initialize the shell to a usable state. **You can modify this to add your own startup script as well**.
3.  **`TerminalService`**: A static class that acts as the manager for the terminal. It interconnects the terminal's UI with the core `Terminal`, `GlobalTerminalInputComponent` and the `Shell`.
4.  **`TerminalDisplay` & `Terminal`**: These are UI and state-holding components. `TerminalDisplay` is responsible for rendering the window, text, and input field, while `Terminal` tracks the state and command history.
5.  **`GlobalTerminalInputComponent`**: The input listener that watches for the `` Ctrl + ` `` key combination to toggle the terminal.

## 3. Basic Usage

The terminal is designed for interactive use during a game session.

-   **Toggle Visibility**: Press `` Ctrl + ` `` (Ctrl + backtick key) to open or close the terminal.
-   **Writing Scripts**: Type your code into the input field at the bottom.
    -   Every statement must be terminated with a semicolon (**`;`**).
    -   You can write multi-line scripts.
-   **Execution**: Press **`Ctrl + Enter`** to execute the entire script in the input field. The output or return value will be printed to the history area above.

**Example: Finding and moving the player**
```java
"Assign the entity with ID (say)0 to a variable named 'player'.";
player = getEntityById(0);

"Print the player's current position.";
print("Player is at: ", player.getPosition());

"Move the player to a new position.";
player.setPosition(15, 20);

"Confirm the new position.";
print("Player moved to: ", player.getPosition());
```

## The Scripting Language

### Variables and Scope

Variables are dynamically typed and created on their first assignment. There are two scopes:
-   **Global Scope**: Variables available everywhere.
-   **Function Scope**: Variables created inside a function `(){}` are local to that function.

To create or modify a global variable from inside a function, you must use the `setGlobal()` function.

```java
"A global variable";
myVar = 10;

myFunc = () {
  "A local variable, only exists inside this function";
  localVar = 20;

  "To change the global 'myVar', we must use setGlobal";
  setGlobal("myVar", 30);
};

"Execute the function";
myFunc();

"Prints 30";
print(myVar);
```

>[!WARNING]
>There is no concept of closure, that is, there are no variables 'inherited' from the parent scope.
> Eg: look at the following snippet
 ```java
  getEntityById = (id) {
    "there is no closure so we cant drectly use this in the loop function";
    setGlobal(".id", id);
    forEach(getEntities(), (entity) {
      setGlobal(".entity", entity);
      if (eql(entity.getId(), getGlobal(".id")), () { return(getGlobal(".entity")); });
    });
    return(null);
  };
 ```

### Java Interoperability

You can interact with any accessible Java class using the full classpath.

#### Accessing Classes and Static Members
Prefix the fully qualified class name with a dot (`.`). This returns a `Class` object that you can use to access static fields and methods.

```java
"Get the Gdx Graphics class";
GdxGraphics = .com.badlogic.gdx.Gdx.graphics;

"Access a static method";
fps = GdxGraphics.getFramesPerSecond();
print("Current FPS: ", fps);

"Access a static field from ServiceLocator";
entityService = .com.csse3200.game.services.ServiceLocator.entityService;
```

#### Instantiating Objects (Constructor Calls)
Call a class object as if it were a function to invoke its constructor. The interpreter automatically finds a matching constructor based on the arguments provided.

```java
"Create a new Vector2 object";
myVector = .com.badlogic.gdx.math.Vector2(10, 25);
```

#### Accessing Instance Members
Once you have an object instance, you can call its methods and access fields using standard dot notation. The shell can also access private fields and methods via reflection.

```java
"Get the player entity";
player = getEntityById(0);

"Call an instance method to get a component";
combatStats = player.getComponent(.com.csse3200.game.components.CombatStatsComponent);

"Access health using getHealth()";
currentHealth = combatStats.getHealth();
print("Health: ", currentHealth);

"Call an instance method to change state";
combatStats.setHealth(50);
```

### Control Flow and Logic

Control flow is handled by built-in functions that take other functions as arguments.

-   `if(condition, funcIfTrue)`: if `condition` calls `funcIfTrue`
-   `ifElse(condition, funcIfTrue, funcIfFalse)`: if `condition` calls `funcIfTrue` else calls `funcIfFalse`
-   `while(condition, func)`: executes `func` until `condition` evaluates to false.
-   `forEach(iterable, func)`: loop over all values in an iterable, `func` must take in one (two in case of maps) imput variables.
-   `eql(a, b)`: compares two objects.
-   `isNull(a)`: checks if an object is null.

```java
"Find the player, returns null if nothing is found";
getPlayer = () {
  forEach(getEntities(), (entity) {
    setGlobal(".entity", entity);
    if (not(isNull(entity.getComponent(.com.csse3200.game.components.player.InventoryComponent))), () {
        returnN(3, getGlobal(".entity"));
    });
  });
};
```

## Extending the Terminal (Adding New Commands)

Adding a new, permanent command is straightforward. Commands are simply functions defined in Strings constant loaded at startup. The main file for this is [`Initializer.java`](source/core/src/main/com/csse3200/game/ui/terminal/Initializer.java).

Inside the class, exrend the previous strings (preferred) or add a new `private static final String` field if you want to keep your custom commands separate from the default `init` and `debug` strings for organization.

#### **Example: A `kill` command**
Eg: create a command to instantly kill an entity by setting its health to 0.

1.  **Add a new field in `Initializer.java`:**
    ```java
    public class Initializer {
      // ... existing fields ...

      // Adds custom utility commands.
      private static final String custom_utils = """
        setGlobal("kill", (entity) {
          "Get the CombatStatsComponent from the target entity.";
          "Note the use of .class to get the class object.";

          stats = entity.getComponent(.com.csse3200.game.components.CombatStatsComponent);
          ifElse(exists("stats"), () {
            stats = getParentVar("stats");
            stats.setHealth(0);
            entity = getParentVar("entity");
            print("Entity ", entity.getId(), " has been killed!\n");
          }, () {
            entity = getParentVar("entity");
            print("Entity ", entity.getId(), " has no health to set!\n");
          });
        });
      """;
    }
    ```
2.  **Recompile and Run.**

3.  **Use the command in-game:**
    ```java
    "Find an entity you want to remove";
    enemy = getEntityById(5);

    "Use your new command on it";
    kill(enemy);
    ```