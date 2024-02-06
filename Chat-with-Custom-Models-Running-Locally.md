Copilot for Xcode supports using chat/embedding models that have an OpenAI-compatible web API. To use these models, it's as easy as adding the model to the app and changing the chat/embedding provider to the model.

It's recommended to use [LM Studio](https://lmstudio.ai) to run models locally.

To use it, you can

1. Download the latest version from their website.
2. Search for a model you want from either the home tab or search tab.
3. Go to local server tab, select the model you just downloaded to load it.
4. Click "Start Server" to start it. You can find the base url in the "Client Code Example", it looks like `http://localhost:1234`.
  <img width="800" alt="Screenshot 2024-02-06 at 14 55 56" src="https://github.com/intitni/CopilotForXcode/assets/793147/ab925136-8853-4986-ad61-5f675da45f3c">

5. Setup the model in "Service - Chat Models". The model name field can be any value.
  <img width="615" alt="Screenshot 2023-09-07 at 14 27 42" src="https://github.com/intitni/CopilotForXcode/assets/793147/7bb99b2f-49d9-4b01-865a-9a67459da9f2">

6. Change the chat feature provider to the new model in "Feature - Chat"

