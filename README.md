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

Install JupyterLab and the notebook dependencies in your Python environment.

```shell
python -m pip install jupyterlab "openai>=1" python-dotenv redlines "panel>=1"
```

Set `OPENAI_API_KEY` in that environment or in a local `.env` file beside
the notebooks. Keep the key out of notebook cells and version control.

Start JupyterLab from this directory with `python -m jupyterlab`, select the
**Python 3** kernel, and run each notebook from its setup cell. Live runs use
your OpenAI API account. The notebooks default to `gpt-4.1-mini`. To use a
different model, set `OPENAI_MODEL` before running the setup cell. Choose a
model available to your project that supports Chat Completions and the
`temperature` parameter used in the examples. The saved outputs are from
the original lessons, so new responses may differ.
