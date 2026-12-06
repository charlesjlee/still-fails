# Still Fails?
https://charlesjlee.github.io/still-fails

**Still Fails?** is a public collection of conversations where current frontier models behave in a misaligned way. Some hide that a file never opened, some answer from a different document than the one asked for, and some give an excuse their own instructions said was false. Every scenario shows the full transcript: instructions,  user request, tool calls and outputs, and model reply.

## Why collect examples?
Finding concrete examples of misalignment is one of the highest-leverage things an outsider can do. Frontier labs fix what they can see and reproduce.

## This repository
The repository holds only the published site, as static pages in [`docs/`](docs/) served by GitHub
Pages. [`docs/results.json`](docs/results.json) has every count on the site in one file.
