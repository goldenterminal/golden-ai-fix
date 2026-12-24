[<img src="../assets/mark.png" width="36" alt="Golden AI Fix">](../README.md) · [Overview](../README.md) · [User control](control.md) · [Windows test](cooling.md)

# What you control

**In development.** These are design goals for the home version of Golden AI Fix. The private alpha is still being tested.

## Before a check

Describe the symptom and how you normally reproduce it. For example, “After I sign in, I can’t open my browser for about a minute.” That gives the app a specific task to test again later.

The Windows app is designed to run checks on your PC and send the results to the Golden AI Fix service for analysis. Before granting access, you should understand what the app needs to inspect and why. Keep passwords, recovery keys and private documents out of your description.

## Before a change

A repair proposal should answer four questions in plain language.

| Question | Example answer |
| --- | --- |
| What did you find? | The game launcher is set to open at sign-in. |
| What would change? | Turn off automatic startup for this launcher only. |
| What might I notice? | The launcher may wait until you open it to check for game updates. |
| How do I reverse it? | Enable the launcher again in Windows startup settings. |

You should be able to decline the repair or stop the session. Permission to inspect a setting does not authorize editing it. If a step requires administrator privileges, the app should explain why and ask separately. Paying for a repair does not grant unlimited access.

## After a change

Repeat the task that originally failed. A useful summary should tell you what changed, what the app verified and what remains uncertain. If a check fails, the app should explain what evidence is missing and suggest the next step.

Stopping the session prevents further work through that session. It does not automatically reverse earlier changes.

[See an unresolved case from the private alpha](cooling.md)
