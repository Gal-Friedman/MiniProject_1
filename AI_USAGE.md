# AI Usage Disclosure — Mini Project 1

This file explains how we used AI while working on our mini project. We checked all the code, numbers, charts, and conclusions ourselves before including them in the final submission.

## 1. AI Tools Used
* Google Gemini: We used it as a helper for writing code, fixing bugs, organizing our work, and explaining ideas.

## 2. How We Used AI
* Planning how to organize our notebooks and sections.
* Writing first drafts of Python code for cleaning data, making charts, finding unusual values, and running checks.
* Fixing errors, cleaning up warning messages, and saving charts properly.
* Writing and organizing project files like this one.

## 3. Main Ideas & Code We Got Help With
* Storage Type (`Memory` column): Turning messy text like drive sizes and `+` combinations into clear storage types (such as SSD or HDD).
* Unusual Prices (Price (Euro)): Checking both very high prices and laptops whose price did not match their specs, to see if they looked like real high-end models or odd entries.
* Spike Patterns: Checking burst behavior, testing different noise levels and time lengths, and comparing runs with different random seeds.

## 4. How We Checked Everything
* We compared every number, table, and chart against the actual results when we ran our code on the dataset and simulations.
* Changes We Made Along the Way:
  * We kept the original operating system column (`OpSys`) as it was and created a new column (`OpSys_Clean`) for the cleaned labels.
  * We calculated rank correlation directly in `pandas` instead of adding `scipy`.
  * We saved charts to the `figures/` folder right before showing them so the saved images would not come out blank.
  * We checked file names and data rows ourselves instead of relying on automatic assumptions, and we decided manually how to handle unusual values rather than deleting them automatically.
  * We ran all cells from start to finish (`Clear All Outputs` -> `Run All`) to make sure everything works smoothly from top to bottom.