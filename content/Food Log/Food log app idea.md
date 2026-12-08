[[2026-12-07 much too loud!|2026-12-07]] I woke up wondering if it is finally time to convert my food log to an app. David and I discussed his doubg this for me back in 2012, and he stsrted writing a script to convert my spreadsheet into a form that could become a database, which could then be used by an app. But the project stalled and was forgotten as we did other things.
# current spreadsheet structure, columns
When I started my foodlog, I did so in Excell, but with a designthat is visual, with each day as a block, with a mergeds cells showing today's date in column A, a time stamp in column B, what I ate (as a name, description, and/or ingredients list), in column C. Column D was for a description of how much (things like "half" or "full batch"), while D is a decimal number showing the amount, with the unit being "bowls of food", where one bowl is equivalent to 2 standatd measuring cups. The next six columns records the percentage (as a decimal value) of each of my measureed categories (protein, dairy, veg, fruit, starch, water, other), followed by cells with formulas. 

Column M calculate the sum of columns F to L, and has condotional formatting to make the cell text black if the sum is exactly 1, and red if it is not.

The remaining columns (M to V) ,  are formulas used to make the graphs.
# current spreadsheet structure, rows 
As mentioned above, the rows ate grouped by days, with cells merged vertically in column A such that all rows for the same day share a single date stamp.
Then, below each day's list of food eaten is a summary row with formulas to calculate the day's totals. This row is formatted to be taller than the starmndard row height, and has a solid black line before and after, which helps make it easy to spot the breaks between the days (that the day's date cell is merged also helps with that.)
The day's  summary row has a repeat of the day's date (in column C this time,where it is just an equals expression pointing to the day's date in the first cell of column A for a given day). There is a simple "sum the above cells", formula for each of the catagory percentage columns (N to U), and other formulas for calculating sums for how many bowls of food total for the day (column E), and how much of that wasn't water (column F), as that is the intake value that I find more interesting. 
After each month is an additional row, showing the month's summary.
# needed to convert to an app

- [ ] fill this in
