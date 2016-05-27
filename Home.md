# Lights Out!

In this old game, you're given a grid of squares. The center square is "off". All other squares are "on". Your goal is to make all the squares go "off".

When you click one square, the 4 squares to the top, right, bottom, and left all change from "off" to "on" or vice-versa.

You can play the game here: http://ga-wdi-exercises.github.io/lights_out/

**Your assignment** is to take the provided HTML and CSS and make the game work. You will not need to modify the CSS.

## Goal 1

When the player clicks on a square, it changes from "off" to "on" and vice-versa.

- Hint: When a square is "off" it has a class of `off`. When a square is "on" it has no class.
- Hint: Google jQuery's `.toggleClass()`

## Goal 2

When the player clicks a square, the 4 squares to the top, right, bottom, and left all change from "off" to "on" or vice-versa.

- Hint: You can select multiple elements with jQuery in one `$(" ... ")` just like you would in CSS.

## Goal 3

When the player clicks the "Lights Out!" text, all squares go back to "on" and the middle square goes back to "off".
