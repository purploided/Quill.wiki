This section provides an example of how to implement the Quill module in a simple HTML page.

## HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quill Typing Test</title>
</head>
<body>
    <script src="https://cdn.purploid.xyz/quill-module.js"></script>
    <h1>Quill Typing Test</h1>
    <p id="typer">Press the start button to begin!</p>
    <input type="text" id="userInput" placeholder="Start typing here..." autofocus />
    <p id="wpm">WPM: 0</p>

    <script>Quill.start();</script>
</body>
</html>
```

# How to Use

1. Copy the provided HTML structure into your HTML file.
2. Ensure the `quill-module.js` file is hosted at the specified URL.
3. Open the HTML file in a web browser and start typing!