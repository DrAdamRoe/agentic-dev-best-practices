# Google's Elephant - Goldfish Method on Claude 

[Here's the article](https://drensin.medium.com/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874) that outlines the ideas and the [getting started guide](https://egm.dev/install/). 
The big idea is to split the context (elephant) from independent one-shot reviewers (goldfish). 
My naive understanding is that this helps find a global maximum (as opposed to a local maximum) in a classic machine learning sense, while also playing against the weaknesses of LLMs when context gets large.  

## Quickstart with Claude

This assumes that you have already [installed Claude on a VM](https://github.com/DrAdamRoe/agentic-dev-best-practices/tree/main/setup-claude-remotely) 

1. Have a half-baked idea ("I want an app that...")
2. Start a fresh repo, e.g. `great-half-baked-idea` and make sure your git authentication is working properly. 
3. Open Claude on your VM and run a few quick commands [to install the official plugin](https://egm.dev/install/)
4. Run `/egm-brainstorm` from within Claude and answer some questions.


### Notes & Experience 
- As of running (4 December 2026) I found that it wanted to jump to review before I had even answered most of its questions.
  I selected "chat more" to at least answer its open questions a few times. When I went to a first review, I felt it was still underspecced.
  
