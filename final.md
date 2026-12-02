# Final summary: Web Brochure Builder

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the 2 notebooks in this repo.

## 1. Summary

- **What it does:** Give a company website. The tool reads the site and writes a short company brochure in Markdown for customers, investors and job seekers. A second version translates the brochure into another language with a humorous tone.
- **Models:** GPT-4o-mini, Claude 3.7 Sonnet and Gemini 2.5 Flash-Lite.
- **App:** A Gradio page ("Brochure Studio") with a model choice.

## 2. Final algorithm and model

- **Step 1, pick links:** `gpt-4o-mini` reads all links on the landing page and returns the useful ones (about, careers, pricing and so on) as JSON. It skips terms, privacy and email links.
- **Step 2, collect text:** The code downloads each chosen page and keeps only the text.
- **Step 3, write:** The chosen model writes the brochure from up to 20,000 characters of text.
- **Step 4 (multilingual version):** The model rewrites the brochure in the target language.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A company name, a website URL, a model, and (optionally) a language. |
| **Output** | A brochure in Markdown, streamed to the page, in English or the chosen language. |

## 4. Libraries and frameworks

- Python, requests, BeautifulSoup (web page text), validators (URL check)
- OpenAI SDK (with JSON output mode), Anthropic SDK, Google Gemini SDK
- pycountry (language check), Gradio

## 5. Pipeline

1. Check the URL. Download the landing page with a browser-like header.
2. Remove scripts, styles, images and input boxes. Keep the text.
3. Ask the model to pick the useful links (JSON output).
4. Download and clean each chosen page.
5. Join the text, cut it to 20,000 characters, and ask the model for a brochure.
6. Stream the answer. Translate it if the user asks.

## 6. What I tried

| What I tried | What it taught me |
|---|---|
| 1 page only (Brochure Studio) | Fast, but less detail. |
| Landing page + model-picked links (multilingual version) | More detail about culture, customers and jobs. |
| JSON output mode for the link list | The code can read the answer without errors. |
| 3 providers in 1 menu | The same prompt gives different writing styles. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| Some sites block simple scripts. | Send a browser-like `User-Agent` header. |
| Pages hold scripts and styles, not only text. | Remove those parts with BeautifulSoup. |
| Too much text for 1 prompt. | Cut the text to 20,000 characters. |
| Pages that need JavaScript show little text. | Not fixed. A browser tool (for example Playwright) is the next step. |

## 8. My own contribution

All commits in this repo are mine.

## 9. Impact and results

No measured results. The notebook shows a sample run on the Hugging Face website.

## 10. Lessons learned

- Let the model choose the useful links, then read only those pages.
- Ask for JSON when code must read the answer.
- Clean the web text before it goes to the model.
