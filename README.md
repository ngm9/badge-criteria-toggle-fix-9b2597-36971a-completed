# Fix Skill Badge Criteria Toggle on Badge Detail Page

## Task Overview

You are working on the Skill Badge Detail page for Utkrusht's proof-of-skills platform. Each badge card displays information about a specific certification a candidate can earn — including the assessment criteria that define how the badge is awarded. A 'View Assessment Criteria' button is supposed to reveal this criteria section when clicked and hide it again on a second click, giving candidates a clean, interactive way to explore what is expected of them. Currently, clicking the button throws an error in the browser console and the criteria panel never appears, leaving candidates unable to review the requirements for earning the badge. Your job is to locate and fix the broken interaction so the page works as intended.

## Objectives

- Clicking 'View Assessment Criteria' reveals the hidden criteria panel below the button.
- Clicking the button a second time hides the criteria panel again.
- The button label updates to reflect the current state — indicating whether clicking will show or hide the panel.
- No page reload occurs at any point during the interaction.

## Helpful Tips

- Consider carefully reading both the HTML and the JavaScript to spot any mismatch between element identifiers.
- Think about how CSS classes can be used to control whether an element is visible or hidden.
- Explore how a single function can both reveal content and update a button label depending on the current state.
- Review the browser console when you load the page — it may give you a meaningful starting point.

## How to Verify

- Open `index.html` in a browser and confirm the page loads with no errors in the console.
- Click the 'View Assessment Criteria' button and confirm the criteria panel becomes visible.
- Confirm the button label changes after clicking.
- Click the button again and confirm the criteria panel is hidden and the label reverts.
- Verify the toggle works correctly across multiple clicks in sequence.
