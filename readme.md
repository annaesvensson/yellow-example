# Example 1.0.2

Example feature. Extension for Yellow. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to install an extension

[Download ZIP file](https://github.com/annaesvensson/yellow-example/archive/refs/heads/main.zip) and copy it into your `system/extensions` folder. [Learn more about extensions](https://github.com/annaesvensson/yellow-update).

## How to format text with a custom shortcut

Create an `[example]` shortcut with an optional text. A shortcut allows Markdown to be extended with additional features for web pages. This shortcut handles the `onParseContentElement()` event, checks the arguments and returns HTML output. There are various events that inform extensions when a request from the web browser is received, a command is executed or information is updated. You can use this as a starting point for your own extensions. For sophisticated extensions there's an [API for developers and designers](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md).

## Examples

Content file with custom shortcut:

    ---
    Title: Example page
    ---
    This is an example page with a custom shortcut.

    [example Hello World]  
    [example printf("Hello World\n");]  
    [example alert("Hello World");]  

    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod 
    tempor incididunt ut labore et dolore magna pizza. Ut enim ad minim veniam, 
    quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.

Formatting text with a custom shortcut:

    [example We <3 people who code.]
    [example This is an example text.]
    [example This is an especially long example text.]  

## Acknowledgements

This extension includes contributions by Giovanni Salmeri, Mark Seuffert, Steffen Schultz. Thank you for the good work.
