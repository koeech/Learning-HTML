# Quiz 4: Tables and forms

## Multiple choice
1. Which element identifies a table header cell?  
   A. `td`  B. `th`  C. `caption`
2. Does `required="false"` turn off a boolean `required` attribute?  
   A. Yes  B. No

## Short answer
3. Why is placeholder text not a replacement for a visible form label?

## Code question
4. Add a visible label to `<input id="email" name="email" type="email">`.

## Answer key
1. **B.** `th` marks a header; `caption` names the whole table.
2. **B.** Boolean attributes are enabled by presence. Remove the attribute to disable it.
3. A placeholder can disappear, often has weaker contrast, and does not provide a persistent label for the control.
4. `<label for="email">Email address</label><input id="email" name="email" type="email">`.
