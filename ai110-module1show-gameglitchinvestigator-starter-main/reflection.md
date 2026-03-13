# 💭 Reflection: Game Glitch Investigator

Answer each question in 3 to 5 sentences. Be specific and honest about what actually happened while you worked. This is about your process, not trying to sound perfect.

## 1. What was broken when you started?

- What did the game look like the first time you ran it?
- List at least two concrete bugs you noticed at the start  
  (for example: "the secret number kept changing" or "the hints were backwards").
  So when I first tried to run it, the import line at the top of the file was written as ipimport.
  The first bug I ran into is that the number that I have to guess is below 1, when it should be 1 to 100 inclusive.
  The if statements are backwards, so if you guess low, it tells you to go lower instead of higher and vice versa.


---

## 2. How did you use AI as a teammate?

- Which AI tools did you use on this project (for example: ChatGPT, Gemini, Copilot)?
- Give one example of an AI suggestion that was correct (including what the AI suggested and how you verified the result).
- Give one example of an AI suggestion that was incorrect or misleading (including what the AI suggested and how you verified the result).
I used the CoPilot integrated into the VS Code IDE.
One example that the AI suggested as a fix was the code where the lower bounds was mistakenly set to 0, not 100. This fixed the lower bound to always be a minimum of 1.
One example was that it wasn't reading the ipimport as an incorrect use of the import statement. I corrected it myself and explained the correction.


---

## 3. Debugging and testing your fixes

- How did you decide whether a bug was really fixed?
- Describe at least one test you ran (manual or using pytest)  
  and what it showed you about your code.
- Did AI help you design or understand any tests? How?
I decided a bug was truly fixed when I tested it myself manually.
One manual fix was going into the game itself and testing out the input 67, which gave me the correct hint of too high.
I guessed lower until I hit the correct number of 63.
AI helped in the idea of giving me numbers to test that are within the midrange of 1 to 100, that being 50 to 70.
---

## 4. What did you learn about Streamlit and state?

- In your own words, explain why the secret number kept changing in the original app.
- How would you explain Streamlit "reruns" and session state to a friend who has never used Streamlit?
- What change did you make that finally gave the game a stable secret number?
I learned that I only need Streamlit to run once, and then it updates automatically with my code on its own server. I only notice it changing when I refresh the window before pressing new game, which seems to reset the secret number.
Streamlit runs on a server and it will update the state changes during every browser refresh. The app keeps running, but variables now change because Streamlit recognizes a fresh session.
Running the AI to fix the inverted high/low statements and the accidental 0 as the minimum parameter fixed the stable number.

---

## 5. Looking ahead: your developer habits

- What is one habit or strategy from this project that you want to reuse in future labs or projects?
  - This could be a testing habit, a prompting strategy, or a way you used Git.
- What is one thing you would do differently next time you work with AI on a coding task?
- In one or two sentences, describe how this project changed the way you think about AI generated code.
I want to use more of remote Github repository access, especially when working on campus.
I would be more descriptive in asking the AI to explain its logic. The first time around, I had to ask a couple of times before it outputted the explanation.
When AI is integrated in the terminal, and thus has access to the entire context of your program, AI generated code can be helpful and not break the flow of your program. It is better to use it as an integration, than go out to the ChatGPT, Gemini or Claude sites and ask for code revision without giving proper cross-file context.
