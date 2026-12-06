# GlucoSafe

A small web tool that helps my mother estimate how much insulin to take before a meal.
She has diabetes and injects insulin before eating. Sometimes she guesses a little too high or too low.

Live site: https://mushroom722.github.io/insulin-calculator/

## Who it is for

People who already inject insulin and already have their own numbers from their doctor.
The tool only does the arithmetic. It never decides the numbers.

## What it does

- Pick the insulin and the pen, syringe or pump you use
- Type your current glucose
- Pick the food you are about to eat, or type the carbs
- It shows the meal dose, the correction dose and the active insulin still in your body
- It shows the final estimate, rounded to the step your pen supports
- Every calculation can be saved to a log

## The maths

    meal dose       = carbs / carb ratio
    correction dose = (current glucose - target glucose) / correction factor
    final estimate  = meal dose + correction dose - active insulin

Active insulin is counted from the doses saved in the log.

## Safety rules built in

- Below 4.4 mmol/L it shows no number at all
- It warns when insulin from an earlier dose is still active
- It warns when a dose is above your own maximum
- It never fills in a number for you

This is not medical advice.

## How it was built

One file, index.html. Plain HTML, CSS and JavaScript. No framework and no build step.
Settings and the log stay in the browser, so nothing leaves the phone.
The site is served by GitHub Pages.

## What a real user said

My mother used it and said the dose it gave was close to her own estimate.
She also said some fields were hard to fill, because she does not write those numbers down.
The next version would ask her to fill them once with her doctor and keep them.

## Disclaimer

Estimate only. Always confirm with your doctor.
