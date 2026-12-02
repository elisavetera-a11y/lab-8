# Lab Reflection: Git Version Control + Debugging (BuggyProgram)

## Student Name
Samuel Murrish.

## GitHub Repository URL
https://github.com/elisavetera-a11y/lab-8/tree/master/src

---

# Commit 1: Initial Commit

## What did you include in this commit?
- I fought my way through setting up the IDE and getting it connected to git, I'm reminded why I liked filezilla back in the late 2000's early 2010's when I was building websites pre HTML5... 

- I loaded a completely unedited copy of all items... also strongly dislike having to manually type each item from the virtual machine, very very slow when you're accessing it from across the world.
## What was the purpose of this commit?
- The purpose of this commit was to push the original, bugged product as a starting point, a base/top of the tower missing all the steps to get to the lookout point.


---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- testGrades and testEdges: line 8 - exceeds, and line 16 meets (task1test) were failing prior to fixing the program.

## What was the issue in the code?
- line 6 should have read Exceeds instead of Meets. Line 9 should have read Meets instead of Exceeds. (BuggyProgram.java) these two return lines were swapped 
## What change did you make to fix it?
- (buggyprogram) lines 6 and 9 swapped. both > on lines 5 and 8 switched to >=
## How did the tests help guide your fix?
- They showed something was wrong with lines 8 and 16 originally in (task1test), after fixing that issue it began to show issues with line 15 (task1test), which led to determining the comparisons were incorrect.
---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- All tests are failing at beginning due to crash as a result of ArrayInexOutOfBoundsException. 

## What was the issue in the code?
- (buggy program) line 18 says int sum = 1, counts should start at 0, starting them at 1 starts them 1 higher all the time. line 20 says i <= values... this makes the loop attempt to read places that don't exist. An array with four places only reads 0-3 and <= treats it like it has a 0-3.. then 4.

## What change did you make to fix it?
- line 18 changed to int sum = 0; line 20 changed to for (int i = 0; i < values.length; i++) {

## How did the tests help guide your fix?
- the loop was attempting to go past the end of the array, causing it to crash, which mean the loop condition was wrong. after fixing the loop the exected/actual was wrong, off by 1, and odd numbers were returning 1 instead of 0.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
- testSumRangeReverseOrder failed. 2/3 tests were fine, but sumRange(5, 1) was excpcting a 15 for return but gave a 0 instead.

## What was the issue in the code?
- the method assumed start was always less than or equal to end... when numbers are given in reverse order like (5, 1) the loop starts at 5 and checks 5 <= 1 which is undeniably false, and the loop never runs, so the sum/return is 0

## What change did you make to fix it?
- i added an if statement prior to the loop that checks if the start is greater than the end. If that's true then the two values are swapped using temp so that start is always a smaller number. this way the loop doesn't need to be changed and (5, 1) becomes 1 through 5 and returns 15.

## How did the tests help guide your fix?
- the code looked right at first and 2/3 seemed to pass, getting a 0 for one told me the loop didn't run at all, which led me to the start and end values. the other two tests passing again confirmed me swapping values for test three didn't break it worse.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
- once I realized that the test was technically an answer key, task 1 was the easiest I could reverse what it was looking for to see where it failed, it led to swapped labels and bad comparisons.

## Which task was the most difficult? Why?
- task three, because nothing was really wrong with the program, it was just failing to handle input in a reverse order, that wasn't super necessary, but doable none-the-less.

## How did Git help you track your progress through the debugging process?
- each task shows the original buggy code and then the fixes separately, if a later fix breaks something I can go back and look at filechange history to see what the differences between the versions were and narrow down my causes for error.

## Why is it important to make small, frequent commits when debugging code?
- small commits are sort of like aiming a gun, aim small - miss small. That is, aim for a shirt button and you might miss by 2 inches, aim for a shirt and you might miss by two feet. the same can be said for programming, a singular fix to a problem saved, time and time again for multiple problems in narrow groupings allows a better look at what changed and what broke what.

## What did you learn about using JUnit tests to guide debugging? 
- I learned that the tests define what the code should do, which helped me narrow down what the program wants/is expected to do, the expected vs actual messages helped further as they pointed to a line error for the function that was causing the issue making it easier to determine which portions were wrong, which needed corrections, and in one case, which needed additions.

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
-  I updated the overall reflection, I evicted my cat from the office because she decided chewing on plastic from the 3d printer is her night job. I re-ensured that I added the correct URL for the repository on github, as I haven't used github in a very very long time. I also went back through and corrected minor spelling mistakes.

## Why is it useful to document your work after completing a programming task?
- A. so you know what the task was for/supposed to do B. so that if you have to come back to it much later you don't have to try and guess why it's there C. to help you if it breaks something.