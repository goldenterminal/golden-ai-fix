![Golden AI Fix. In development. Describe the problem. You decide what changes.](assets/cover.webp)

# Golden AI Fix

**In development · Private alpha · Windows**

Golden AI Fix is a self-service troubleshooting app for people who want help with their own PC. Describe what went wrong in everyday language. The app is designed to check your computer with your permission, explain what it finds and ask before making a change.

There is no public download yet. The examples below show the experience we’re building.

## “Why does my PC take so long to start?”

> Every time I sign in, a game launcher opens and my laptop slows down. I still use it on weekends. Can I keep it?

Here’s how a session could work.

1. **Check startup apps.** With your permission, Golden AI Fix checks whether the launcher is set to open when you sign in. That setting alone can’t tell us how much it slows down your PC.
2. **Review one change.** Turn off automatic launch for that app. Your games stay installed, and you can still open the launcher yourself.
3. **Decide.** Approve the change or leave the setting alone. You can stop after the diagnosis.
4. **Test it.** Sign in again. Did the launcher stay closed? Can you still open it manually? Is the PC ready sooner?

If the launcher stays closed but the PC is still slow, the setting changed successfully and the original problem remains open.

[How permissions and verification are designed to work](docs/control.md)

## When the evidence is missing

[![A laptop running hot, a cooling fan and a magnifying glass with a question mark](assets/cooling.webp)](docs/cooling.md)

In a private Windows test, a laptop owner reported overheating. The app couldn’t obtain reliable temperature or fan speed readings. It made no changes and left the case unresolved.

[Read the test notes](docs/cooling.md) to see which checks ran and why the results didn’t justify a repair.

## Questions before release

**Do I need a technician or my own AI account?**  
The home version is designed to work without a technician or a separate AI setup. Some problems will still need hands-on service.

**Will I need a subscription?**  
We’re planning a free initial assessment and an optional one-time fee for an agreed repair. Pricing and launch terms are still open.

**Which computers will it support?**  
The private alpha focuses on Windows PCs. We haven’t announced a public compatibility list or a release date.

**Is the source code available?**  
Golden AI Fix is proprietary. This repository contains product documentation and illustrations only.

Questions about Golden AI Fix? Email [hello@goldenterminal.dev](mailto:hello@goldenterminal.dev). Please keep device logs and personal files out of your message.

[Explore the Golden Terminal family](https://github.com/goldenterminal)
