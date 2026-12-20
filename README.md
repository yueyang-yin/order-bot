# Order Bot

A lightweight **Order Bot** built with **Panel** and OpenAI’s **Responses API**.

The goal of this project is not to provide a production-ready chatbot, but to demonstrate clear, minimal code snippets for building conversational flows in specific scenarios.

## Setup (Conda)

```bash
conda env create -f environment.yml
conda activate orderbot
cp .env.example .env
```

Edit `.env`:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

## Run

Open the notebook and run all cells:

```bash
jupyter lab
```

Then open `main.ipynb`.

## License

Original contributions that the copyright holder has authority to license are licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). Course-example code and other third-party material incorporated into the notebook, including portions matching the DeepLearning.AI OrderBot example, remain subject to their applicable original rights and terms and are excluded from this license grant. Previously released versions retain their applicable licenses.
