# 📘 How, Where & Why to Use This Project

## Project
**JavaScript Responsive Image Slider**

## Why Use It

This repository is a compact vanilla JavaScript exercise demonstrating DOM selection, event listeners, previous and next navigation, automatic playback, responsive width recalculation, CSS transitions, and slider state management.

Use it to:

- Practise JavaScript DOM manipulation
- Learn event-driven interface behaviour
- Understand carousel position and counter logic
- Review responsive width handling
- Build a small JavaScript portfolio example

## Where It Can Be Used

- Beginner JavaScript assignments
- Front-end interview practice
- DOM and event-listener demonstrations
- Slider prototyping
- Code-refactoring exercises

> The images are loaded from external websites. Replace them with reliable local or licensed assets before publishing.

## How to Use It

```bash
git clone https://github.com/samusa099/Js-assignment.git
cd Js-assignment
```

Open `index.html` in a browser or use **VS Code Live Server**.

## How the Slider Works

1. JavaScript selects the slider, list, slides, and navigation controls.
2. The current slide is tracked with a counter.
3. Previous and next buttons update the list's left position.
4. `setInterval()` advances the slider automatically.
5. A resize listener recalculates the slider width.

## File Guide

| File | Purpose |
|---|---|
| `index.html` | Slider markup, inline CSS, image sources, and JavaScript logic |
| `README.md` | Project overview and quick start |
| `HOW_TO_USE.md` | Detailed logic, usage, and improvement guide |

## Customisation Steps

1. Replace the image URLs in the slide list.
2. Adjust width and height rules in the inline CSS.
3. Change the autoplay duration in `setInterval()`.
4. Improve previous and next button styles.
5. Prevent default link behaviour on navigation clicks.
6. Test resizing and repeated navigation.

## Recommended Workflow

1. Run the original slider.
2. Use browser developer tools to inspect position changes.
3. Move CSS and JavaScript into separate files.
4. Fix conditional logic and event defaults.
5. Add accessible labels and keyboard support.
6. Test with local images and different slide counts.

## Suitable Practice Tasks

- Refactor to `const` and `let`
- Fix assignment operators used inside conditions
- Add touch and keyboard navigation
- Pause autoplay on hover
- Add slide indicators
- Convert the code into a reusable class or module

## Limitations

- Images depend on external URLs
- CSS and JavaScript are embedded in one HTML file
- Accessibility and keyboard support are limited
- The current conditional logic should be reviewed before production use

## Author

**Musa** — Internationally certified HR professional and data analytics practitioner building structured, practical, and technology-focused projects.

[GitHub Profile](https://github.com/samusa099)
