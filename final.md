# Final summary: Web Brochure Builder

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the 2 notebooks in this repo.

## 1. Summary

- **What it does:** Give a company website. The tool reads the site and writes a short company brochure in Markdown for customers, investors, and job seekers. A 2nd version translates the brochure into another language with a humorous tone.
- **Models:** GPT-4o-mini, Claude 3.7 Sonnet, and Gemini 2.5 Flash-Lite.
- **App:** A Gradio page ("Brochure Studio") with a model choice.

## Words used in this file

| Word | Meaning |
|---|---|
| **Scrape** | Download a web page and keep only its text. |
| **BeautifulSoup** | A Python library that reads the parts of a web page. |
| **JSON output mode** | A model setting that forces the answer to be valid JSON, so code can read it. |
| **User-Agent header** | A line in a web request that says which browser sends it. |

## 2. Final algorithm and model

1. **Pick links:** `gpt-4o-mini` reads all links on the landing page and returns the useful ones (about, careers, pricing, and so on) as JSON. It skips terms, privacy, and email links.
2. **Collect text:** The code downloads each chosen page and keeps only the text.
3. **Write:** The chosen model writes the brochure from up to 20,000 characters of text.
4. **Translate (2nd version):** The model rewrites the brochure in the target language.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A company name, a website URL, a model, and (optionally) a language. |
| **Output** | A brochure in Markdown, streamed to the page, in English or the chosen language. |

**1 real example: how the tool picks which pages to read.** The notebook runs on the Hugging Face website. `gpt-4o-mini` gets the full link list of the landing page and returns JSON in this shape: `{"links": [{"type": "about page", "url": "https://..."}, {"type": "careers page", "url": "https://..."}]}`. The code then downloads only those pages. So the model makes the choice, and the code does the work.

## 4. Libraries and frameworks

- Python, requests, BeautifulSoup (web page text), validators (URL check)
- OpenAI SDK (with JSON output mode), Anthropic SDK, Google Gemini SDK
- pycountry (language check), Gradio

## 5. Pipeline

1. Check the URL. Download the landing page with a browser-like header.
2. Remove scripts, styles, images, and input boxes. Keep the text.
3. Ask the model to pick the useful links (JSON output).
4. Download and clean each chosen page.
5. Join the text, cut it to 20,000 characters, and ask the model for a brochure.
6. Stream the answer. Translate it if the user asks.

## 6. How I checked the output

- **Sample run:** The notebook shows a full run on the Hugging Face website.
- **Format check:** JSON output mode makes sure that the link list can be read by code.
- **Not measured:** No check that the brochure facts match the website. A model can add facts that are not on the site.

## 7. What I tried

| What I tried | What it is | What I learned |
|---|---|---|
| 1 page only | Brochure Studio reads only the landing page | Fast, but less detail. |
| Landing page + chosen links | The multilingual version reads the pages that the model picks | More detail about culture, customers, and jobs. |
| JSON output mode | Force a JSON answer for the link list | The code can read the answer without errors. |
| 3 providers in 1 menu | GPT, Claude, and Gemini with the same prompt | The same prompt gives different writing styles. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| Some sites block simple scripts. | Send a browser-like `User-Agent` header. |
| Pages hold scripts and styles, not only text. | Remove those parts with BeautifulSoup. |
| Too much text for 1 prompt. | Cut the text to 20,000 characters. |
| Pages that need JavaScript show little text. | Not fixed. A browser tool (for example Playwright) is the next step. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Models | Fixed model names, no temperature and no seed, so the brochure text can change between runs. |
| Data | Live websites, so the input can change from day to day. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| How to run | Put the API keys in a `.env` file and run [Project Brochure Studio.ipynb](Project%20Brochure%20Studio.ipynb). |

## 10. Impact and results

No measured results. The notebook shows a sample run on the Hugging Face website.

## 11. Lessons learned

- Let the model choose the useful links, then read only those pages.
- Ask for JSON when code must read the answer.
- Clean the web text before it goes to the model.
