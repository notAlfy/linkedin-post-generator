# AI-Powered LinkedIn Post Generator

**Module 21 Assignment | Md Abrar Nawar**

An AI agent built with LangChain and LangGraph. It takes a topic and a language, decides whether the topic is Tech or General, and hands it to the matching writer agent.

## Files

- `Module_21_Assignment_Md_Abrar_Nawar.ipynb`: the agent and three example runs with their outputs
- `README.md`: this file

## How to run

1. Create an API key at https://console.groq.com/keys.
2. Open the notebook in Google Colab.
3. Open the Secrets panel (key icon), add the key as `GROQ_API_KEY`, and turn on **Notebook access**. The key is not saved in the notebook.
4. Click **Run all**.
5. In the last cell, type your own topic and language.

To use another model, change `MODEL` in the Setup section (currently `groq:openai/gpt-oss-120b`). Another provider also needs its own LangChain package and API key.

## Agent workflow

```
User input (topic, language)
        |
   Router Agent
        |
        |-- Tech ------> Tech Writer Agent -----|
        |                                       |
        |-- General ---> General Writer Agent --|
                                                |
                                          Quality Check
                                                |
                         passed ----------------|---- failed
                           |                          |
                      Final post         back to the same writer
                                         (3 attempts in total)
```

| Step | What it does |
|---|---|
| Router Agent | Classifies the topic and gives a short reason |
| Tech Writer Agent | Writes posts on technology topics |
| General Writer Agent | Writes posts on all other topics |
| Quality Check | Checks the post's format with Python code |

The steps share one LangGraph state, which holds the topic, language, category, post and check results.

## Routing logic

1. The router uses structured output, so its category can only be `Tech` or `General`.
2. **Tech** means the main subject is technology, including technology applied to an industry, such as "AI in Healthcare".
3. **General** means everything else, such as "Remote Work Productivity".
4. A mixed topic is classified by its main subject.
5. `choose_writer()` reads the category, and `add_conditional_edges` runs only the matching writer.

Language does not affect routing. It is passed to the writer, which writes the post in that language.

## How the post rules are met

| Rule | How it is handled |
|---|---|
| 2 to 4 short paragraphs | Prompt sets 2 to 4 paragraphs of under 45 words each; the code checks the paragraph count |
| Professional, engaging tone | Prompt only |
| Ends with a question or call to action | Prompt asks for a question; the code checks for it |
| User-selected language | Prompt; the code also checks the script for Bengali, Hindi and Arabic |

If a check fails, the writer gets its draft back with the list of problems. If the third attempt also fails, the post is shown with a warning.

## Demo examples

| Topic | Language | Route taken |
|---|---|---|
| AI in Healthcare | English | Tech Writer Agent |
| Remote Work Productivity | Bengali | General Writer Agent |
| Cyber Attack in banks of Bangladesh | English | Tech Writer Agent |

All three posts passed the quality check on the first attempt. The full outputs are saved in the notebook.

## Limitations

- The model can make factual mistakes, so check any factual claims before publishing a post.
- Posts differ slightly each time the notebook is run.

## Demo video

[Watch the demo](https://youtu.be/ph2G5jLwdOg)
