Unit testing is one of the most important things you can do with your classes.\
You may think, it's not so important in game development. If you do, you are wrong.

# Why Unit Testing Saves Time
<details>
  <summary>Read, why unit testing is important (click to expand)</summary>

**Sherlock Holmes once said: "When you have eliminated the impossible, whatever remains, however improbable, must be the truth."**

This principle of eliminating the impossible is a central element in Holmes' deductive method and can also be applied to software development, particularly to unit testing.

## Unit Testing: The "Black Box of Working Code"
Unit tests allow us to test individual units of code independently and ensure they function correctly. When a unit of code is thoroughly tested and verified, we can consider it a “Black Box of Working Code.” This means that we can rely on this part of the code to work correctly, allowing us to focus on other areas that might be causing issues when troubleshooting.

## Example:
Imagine a situation in your game, where your character moves along somewhere, an enemy (controlled by the server) also moves, and for some reason, your character dies unexpectedly.\
Why did this happen?
* Was it, because the collision detection is wrong?
* Did the distance-calculation fail?
* Was there a malformed json-response from the server?
* Was the response correct, but my parser failed?
* Did I misinterpret the contents of the response?

For such a simple situation, we have easily a large group of _possible reasons_. Debugging this is a mess, especially when you might not have a way to reproduce this exact issue and timing again.

This is, where unit testing comes in (or integration testing, to be more correct in the definition of terms, if you use external data in your test).

* If you have stable, reproducible tests for your collision code, you know, "this code is clean"
* If you have stable, reproducible tests for your distance calculation, you know, "this code is clean"
* ...and so on... for each and every mini-system inside your game, you can test this code isolated from any external interferences and create a _black box of working code_.

By using the process of elimination, we can more quickly identify the root cause of the problem, rather than having to go through all the code. This makes unit testing a valuable tool for increasing the efficiency of software development and reducing maintenance costs.

When you now start the bug hunt, you can look at your unit tests and say "ok... this and this and this and this is unit tested, it's 'green', I skip that". And then you will find, there's only so much code left, that _must the source of the problem_, because everything else can't be.
</details>
