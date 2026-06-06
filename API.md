## Available Functions

### 1. `start(uie, tt, wpmE, aceElement)`
Initializes the typing test. This function sets up the typing sample and begins tracking user input.

**Parameters:**

- `uie`: `String` - User Input, the part you type in.
- `tt`: `String` - The generated text part.
- `wpmE`: `String` - WPM counter.
- `aceElement`: `String` - Accuracy counter (if enabled).

**Example Usage:**
```javascript
Quill.start("userInput", "typer", "wpm", "accuracyP");
```

### 2. `reset()`
Resets the typing test to its initial state. It clears the user input, updates the displayed text, and resets the timer and WPM display.

**Example Usage:**
```javascript
Quill.reset();
```

### 3. `getWPM()`
Calculates and returns the user's words per minute (WPM) based on their input and the time taken.

**Example Usage:**
```javascript
const wpm = Quill.getWPM();
console.log(`Your WPM is: ${wpm}`);
```

### 4. `getAdvice(wpm)`
Provides feedback based on the user's WPM.

**Parameters:**

- `wpm`: `Number` - The user's calculated WPM.

**Returns:** `String` - Advice tailored to the user's typing speed.

**Example Usage:**
```javascript
const advice = Quill.getAdvice(75);
console.log(advice); // "Advice: Challenge yourself with advanced typing tests..."
```

### 5. `debug()`
Logs the current WPM and typing test status to the console for debugging purposes. This can help you see what's happening in real-time.

**Example Usage:**
```javascript
Quill.debug();
```

### 6. `timedReset(enabled, cooldown)`
Resets the typing test after a specified cooldown period if enabled. This function helps manage the timing of tests.

**Parameters:**

- `enabled`: `Boolean` - A flag to enable or disable the cooldown.
- `cooldown`: `Number` - The duration of the cooldown in milliseconds.

**Example Usage:**
```javascript
Quill.timedReset(true, 5000); // Resets after 5 seconds
```

### 7. `textRandomiser(length, modifier)`
Randomizes the typing text length based on the specified length. This can be used to generate different typing challenges.

**Parameters:**

- `length`: `Number` - The maximum length of the random text.
- `modifier`: `Number` - The maximum length modifier of the random text.

**Example Usage:**
```javascript
const randomText = Quill.textRandomiser(20, 4);
console.log(randomText); // Outputs a random string with a maximum length of 20 and a modifier of 4
```

### 8. `highlightText(hcG, hcR)`
Highlights text based on correct and incorrect typing.

**Parameters:**

- `hcG`: `String` - Correct text highlighted color
- `hcR`: `String` - Incorrect text highlighted color

**Example Usage:**
```javascript
Quill.highlightText("blue", "yellow");
```

### 9. `timeLimit(enabled, time)`
Adds a time limit to your typing test

**Parameters:**

- `enabled`: `Boolean` - Set to true to enable it.
- `time`: `Number` - How long you want the end user to be typing for.

**Example Usage:**
```javascript
Quill.timeLimit(true, 10000); // 10 second typing test
```

### 10. `wpmHider()`
Hides the wpm and accuracy (if enabled) elements until you've finished the test.

**Example Usage:**
```javascript
Quill.wpmHider();
```

### 11. `getAccuracy()`
Gets the accuracy of your typing.

**Example Usage:**
```javascript
const accuracy = Quill.getAccuracy();
console.log(`Your typing accuracy is: ${accuracy}`);
```


### 12. `ace(defineAccuracyElement)`
Updates the accuracy element on your page.

**Parameters:**

- `defineAccuracyElement`: `String` - Accuracy element.

**Example Usage:**
```javascript
Quill.ace("accuracyP"); // Updates the accuracy of 'accuracyP'.
```

### 13. `spellingBee(enabled)`
Enables spelling bee minigame.

**Parameters:**

- `enabled`: `Boolean` - Enables it true/false.

**Example Usage:**
```javascript
Quill.spellingBee(true); // Enables the spelling bee, randomly picks a word from the list.

// -- Rest of code here --
```

### 14. `catch_()`
Enables the catch function.

**Parameters:**

- //

**Example Usage:**
```javascript
Quill.catch_(); // Enables the catch function, which stops users from prematurely ending the typing test by pressing enter.

// -- Rest of code here --
```

# Note:
These functions provide the core functionalities of the Quill typing test module, allowing users to interact with and utilize the typing test capabilities effectively.