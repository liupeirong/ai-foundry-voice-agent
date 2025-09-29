# Azure AI Foundry examples of chatting with AI using voice

This repo contains two examples of using voice to chat with AI:

* [main.py](./main.py): voice chat with Azure AI Foundry models.
This code came from AI Foundry speech playground.
* [agent.py](./agent.py): voice chat with Azure AI Foundry agents.
This code came from [Voice Live documentation](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/voice-live-agents-quickstart?tabs=windows%2Ckeyless&pivots=programming-language-python)

To run these examples,

* clone and run `uv sync`.
* create your own `.env` from [sample.env](./sample.env).
* run `python main.py` or `python agent.py`.
* asking a question using voice, and hear the response back in voice.
* press `q` to quit.
