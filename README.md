# Soulsborne Intelligence System

Ever wanted to ask a hardened Dark Souls veteran about the deep lore of the game, without getting a vague response ending in an evil laugh? This is exactly that. 

This project is an AI agent that acts as a seasoned Dark Souls NPC. Under the hood, it uses Retrieval-Augmented Generation (RAG) to sift through a ton of lore from the `SantaBot/dark-souls-lore` dataset on Hugging Face. It can answer your burning questions, pull out key themes, compare characters, and even cook up some wild speculative theories. Praise the Sun!

---

## How does it actually work?

If you've heard of RAG (Retrieval-Augmented Generation) but never seen it broken down, here's the magic behind the curtain:

Instead of just hoping the AI remembers the lore from its training data, we actually give it an open book to read from before it answers you. 

Here is what happens when you ask it a question:

1. **Grabbing the Lore:** First, we pull down a massive dataset of Dark Souls questions and answers from Hugging Face.
2. **Turning Text into Math:** We use `sentence-transformers` (specifically `all-MiniLM-L6-v2`) to turn all that text into mathematical vectors called embeddings. Basically, it groups ideas that mean similar things together.
3. **The Database (FAISS):** We throw all those vectors into a blazing-fast vector database called FAISS. When you ask a question, we turn your question into a vector too, and FAISS instantly finds the closest matching lore pieces.
4. **The Big Brain (LangChain & Groq):** We hand those relevant lore pieces over to an AI agent (powered by LangChain and Groq's lightning-fast `gpt-oss-20b` model). The agent reads the context, figures out which of its tools to use, and writes back to you in character.

---

## What can it do?

- **Deep Lore Summaries:** Ask a question, and it'll dig up the closest lore entries and give you a concise summary.
- **Theme Extraction:** It uses `KeyBERT` to pull out the most important keywords from any piece of lore.
- **Lore Battles (Comparisons):** Want to know how Gwyn stacks up against the Furtive Pygmy? It'll generate a neat markdown table comparing their origins, key events, and themes.
- **Tinfoil Hat Theories:** It can pull together related context and hypothesize entirely new, speculative lore theories. VaatiVidya would be proud.

## What you need to run it

You just need a few things set up locally:
- Python 3.9 or higher
- A free [Groq API Key](https://console.groq.com/keys) (Groq is insanely fast and free for rate-limited use). Put this in a `.env` file in the same folder:
  ```env
  GROQ_API_KEY=gsk_your_api_key_here
  ```

## Let's go!

The whole thing lives in a single interactive Jupyter Notebook (`soulsborne_agent.ipynb`). It's super easy to play with:

1. **Install the stuff:** (The first cell in the notebook does this for you!)
   ```bash
   pip install -U langchain langchain-groq datasets sentence-transformers faiss-cpu keybert python-dotenv pandas
   ```
2. **Fire it up:** Open `soulsborne_agent.ipynb` in Jupyter Lab or VS Code.
3. **Run the cells:** Go from top to bottom. It'll download the data, build the search index, and wake up the agent.
4. **Start asking questions:** At the bottom of the notebook, you'll find the `AgentExecutor`. Try throwing prompts like these at it:
   - *"Search the archives and summarize the lore behind the First Flame."*
   - *"Compare Gwyn and the Furtive Pygmy."*
   - *"Generate a speculative theory about Velka, the Goddess of Sin."*
