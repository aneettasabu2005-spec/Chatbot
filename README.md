# Spotify Music Chatbot

A Python-based chatbot that answers questions about Spotify using
information collected from selected public Spotify webpages. It combines
web scraping, text cleaning, semantic search, and a language model to
generate short, context-based answers.

## Project Overview

The chatbot collects information from selected Spotify pages, divides
the extracted text into smaller chunks, converts those chunks into
embeddings, and retrieves the most relevant information when a user asks
a question. The retrieved content is then passed to an instruction-tuned
language model to generate an answer.

## Features

-   Collects webpage content from selected Spotify pages.
-   Extracts and cleans useful text from HTML.
-   Splits content into smaller text chunks.
-   Creates text embeddings for semantic search.
-   Retrieves the most relevant information for a question.
-   Generates short answers using the retrieved context.
-   Provides an interactive question-and-answer loop in the notebook.

## Technologies Used

-   Python
-   Requests
-   BeautifulSoup
-   Sentence Transformers
-   Hugging Face Transformers
-   PyTorch
-   Qwen2.5-1.5B-Instruct
-   all-MiniLM-L6-v2

## How It Works

1.  **Web Scraping:** Requests downloads content from selected public
    Spotify webpages.
2.  **Text Extraction:** BeautifulSoup removes unnecessary HTML elements
    and extracts readable text.
3.  **Text Chunking:** The extracted content is divided into smaller
    chunks.
4.  **Embedding Generation:** The `all-MiniLM-L6-v2` model converts each
    chunk into a vector representation.
5.  **Semantic Search:** When a user asks a question, the chatbot
    retrieves the three most relevant text chunks.
6.  **Answer Generation:** The retrieved information is provided to the
    `Qwen2.5-1.5B-Instruct` model, which generates a concise response
    based on the supplied context.

## Installation

The notebook installs the required packages with:

``` bash
pip install requests beautifulsoup4 sentence-transformers transformers accelerate
```

PyTorch is also used by the notebook. In Google Colab, it is commonly
available in the runtime; otherwise, install the appropriate PyTorch
build for your environment.

## How to Run

1.  Open `SPOTIFY_MUSIC_CHATBOT.ipynb` in Google Colab or Jupyter
    Notebook.
2.  Run the notebook cells in order.
3.  Allow the notebook to download and process the selected Spotify
    webpages and load the language model.
4.  Run the final chatbot cell.
5.  Enter a question about Spotify when prompted.
6.  Type `quit` or `exit` to end the conversation.

## Example Questions

-   What is Spotify Premium?
-   What is Spotify?
-   What services does Spotify provide?

The answers depend on the information successfully collected from the
selected webpages.

## Project File

-   `SPOTIFY_MUSIC_CHATBOT.ipynb` --- Main notebook containing the
    complete implementation.

## Notes

-   An internet connection is required to collect webpage content and
    download the models.
-   The notebook uses a GPU when one is available; otherwise, it runs on
    the CPU and may take longer.
-   The chatbot is designed to answer from the retrieved webpage
    content. If the collected information does not contain an answer,
    its instructions tell it not to invent one.
-   This is an educational project and is not an official Spotify
    product or service.
