Nightshade Implant is a proof-of-concept persistence payload demonstrating physical intrusion escalation in pentests.
When ambient light drops below threshold (lights off / end of day), the IllumiAuth hardware trigger launches a Rust-based in-memory editor via LD_PRELOAD hijack – injecting a shared library that overloads functions for arbitrary code execution or memory manipulation in targeted processes (e.g., VSCode on next launch).
This extends the core light-triggered auth prototype into a full physical-to-persistent chain: physical access + environmental trigger = silent implant deployment.
Ideal for red team simulations showing how hardware sensors can automate payload delivery without user interaction.

github link for the rust editor: https://github.com/trailofbits/liboverload
