# 🫧 Raining Bubbles

## Overview

Raining Bubbles is an interactive Java animation that models how bubbles move across a window. You can add and remove bubbles, turn bubble-to-bubble collisions on or off, and use the Rebounce button to reset the bubbles near the top of the window.

## How It Works

Each `Bubble` object stores its position, horizontal and vertical velocity, size, and color. A Swing timer requests a redraw about every 30 milliseconds. During each redraw, the animation applies gravity to the vertical velocity, updates the bubble's position, and draws it using Java 2D. When a bubble hits the floor, it bounces back with reduced speed.

With collisions enabled, the program checks pairs of bubbles for overlap and adjusts their velocities when they collide. The on-screen counter tracks side-wall bounces. Every fifth side-wall bounce changes the background and bubble colors.

## What to Try

Add several bubbles and watch how they move. Then click **Toggle Collisions**. Gravity and wall bounces still work in both modes, so you can watch specifically for changes in how bubbles interact with one another. Try **Remove Bubble** to take one out of the animation or **Rebounce** to send the active bubbles back to the top.

![Raining Bubbles animation with several bubbles, the control buttons, and the side-wall bounce counter](raining-bubbles-demo.png)

*The animation window shows the controls for adding and removing bubbles, toggling collisions, and restarting their fall.*

## Source Files

- `Bubble.java` stores each bubble's state.
- `RainingBubblesOriginal.java` handles the controls, movement, collision checks, and drawing.

The original version uses Java's Applet API.
