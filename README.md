# ChatGPT-Prompt-Engineering-for-Developers

Welcome to the ChatGPT Prompt Engineering for Developers repository! This repository contains seven lesson notebooks from the July 2023 version of the course offered by DeepLearning.AI and OpenAI. The course is designed to equip developers with the skills to effectively use Large Language Models (LLMs) and build powerful applications.

## Table of Contents

1. **[Guidelines for Prompting](ChatGPT-Notebook1.ipynb)** - This notebook provides essential guidelines for crafting effective prompts that yield desired outputs.

2. **[Iterative Prompt Development](ChatGPT-Notebook2.ipynb)** - Learn about the iterative process of prompt development and how to refine prompts for better results.

3. **[Summarizing](ChatGPT-Notebook3.ipynb)** - In this notebook, you'll explore how to use LLMs for summarization tasks, like condensing user reviews.

4. **[Inferring](ChatGPT-Notebook4.ipynb)** - Discover how to leverage LLMs for inference tasks, such as sentiment classification and topic extraction.

5. **[Transforming](ChatGPT-Notebook5.ipynb)** - Learn how LLMs can be used to transform text, enabling functionalities like translation and spelling correction.

6. **[Expanding](ChatGPT-Notebook6.ipynb)** - Dive into automatically generating text, like composing emails, using the capabilities of LLMs.

7. **[The Chat Format](ChatGPT-Notebook7.ipynb)** - Explore the chat format and how to use it effectively in LLM applications.

We hope you find these notebooks valuable for your learning journey in prompt engineering and making the most out of LLMs!

## Running the notebooks locally

Open the notebooks in Jupyter. The API examples require `openai` and
`python-dotenv`. They read `OPENAI_API_KEY` from your environment or a local
`.env` file. Keep the key out of notebook cells and
version control. The Transforming notebook also uses `redlines`, and the Chat
Format notebook uses `panel` for the chatbot interface.

The July 2023 examples call `openai.ChatCompletion.create()`, which was
removed in version 1.0 of the OpenAI Python SDK. To run them with a current SDK,
create an `OpenAI()` client after loading the environment, call
`client.chat.completions.create()`, and read the response text from
`response.choices[0].message.content`. The
[OpenAI Python SDK migration guide](https://github.com/openai/openai-python/discussions/742)
shows both changes.
