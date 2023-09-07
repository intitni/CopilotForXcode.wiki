Copilot for Xcode supports using chat/embedding models that have an OpenAI-compatible web API. To use these models, it's as easy as adding the model to the app and changing the chat/embedding provider to the model.

Let's take [LocalAI](https://github.com/go-skynet/LocalAI) as an example.

LocalAI is a drop-in replacement REST API that's compatible with OpenAI API specifications for local inferencing. It allows you to run LLMs (and not only) locally or on-prem with consumer grade hardware, supporting multiple model families that are compatible with the ggml format. Does not require GPU.

To use it, you can

1. Clone the [repo](https://github.com/go-skynet/LocalAI).
2. Download a model according to [the manual](https://localai.io/howtos/easy-model-import-downloaded/).
3. Run it with Docker or [build and run it locally](https://localai.io/basics/build/).
4. Setup the model in "Service - Chat Models".
  <img width="615" alt="Screenshot 2023-09-07 at 14 27 42" src="https://github.com/intitni/CopilotForXcode/assets/793147/7bb99b2f-49d9-4b01-865a-9a67459da9f2">

5. Change the chat feature provider to the new model in "Feature - Chat"

