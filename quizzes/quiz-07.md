# Quiz 7: Advanced HTML and capstone

## Multiple choice
1. Which element best represents completion of a task?  
   A. `meter`  B. `progress`  C. `output`
2. Which element provides the built-in disclosure summary?  
   A. `summary` inside `details`  B. `caption` inside `table`  C. `legend` inside `form`

## Short answer
3. Why should a canvas graphic have an equivalent text alternative?

## Code question
4. Add an accessible name to this inline SVG: `<svg viewBox="0 0 10 10"><circle cx="5" cy="5" r="4"></circle></svg>`

## Answer key
1. **B.** `progress` represents completion of a task; `meter` represents a scalar measurement in a known range.
2. **A.** `summary` labels the disclosure inside `details`.
3. Canvas pixels do not automatically expose drawn content as readable document text; an equivalent makes the information available to more people and contexts.
4. One option is `<svg viewBox="0 0 10 10" role="img" aria-labelledby="circle-title"><title id="circle-title">A circle</title>…</svg>`. Use the actual graphic description and valid SVG content.
