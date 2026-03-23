# How I Use LLMs

## Introduction

Large language models (LLMs) like ChatGPT have transformed the way we interact with information, and the ecosystem surrounding them has grown enormously since OpenAI first deployed ChatGPT in late 2022. In a previous deep dive, Andrej Karpathy explored the under-the-hood fundamentals of how these models are trained and how to think about their cognition. This article shifts to the practical side: how to actually use these tools effectively in everyday life and work, illustrated with real-world examples and concrete recommendations.

---

## The LLM Ecosystem: ChatGPT and Beyond

ChatGPT by OpenAI was the original breakout product -- the first time ordinary people could simply talk to a large language model through a text interface. It went viral and remains the most popular and feature-rich option, in large part because it has been around the longest.

Since then, however, the ecosystem has expanded dramatically. As of 2025, the major players include:

- **Big Tech offerings:** Google's Gemini, Meta's Meta AI, and Microsoft's Copilot
- **Startups:** Anthropic's Claude, xAI's Grok (Elon Musk's company), and others
- **International players:** DeepSeek (China), Mistral / Le Chat (France)

To keep track of how these models compare, leaderboards such as **Chatbot Arena** and the **SEAL Leaderboard** from Scale AI provide rankings across various tasks. These are useful for understanding which models currently perform best.

While this article uses OpenAI's ChatGPT as the primary example (since it is the incumbent and most feature-rich), examples from other providers are included throughout to illustrate the breadth of the ecosystem.

---

## How LLMs Work Under the Hood

### Tokens and the Context Window

When you type a message into ChatGPT, what looks like a simple chat bubble is actually something more structured happening underneath. Your text is broken up into small chunks called **tokens** -- typically short word fragments or whole words. For example, a 15-word query might become a sequence of exactly 15 tokens.

You can visualize this using tools like **Tik Tokenizer**: paste in some text, select a model like GPT-4o, and see exactly how your text is tokenized. The vocabulary typically contains around 200,000 possible tokens, each with a unique ID.

When you send a message and the model responds, you are both collaborating on a single one-dimensional token sequence. Your message contributes some tokens, and the model continues with its response tokens. Together, you are building out what is called the **context window** -- the working memory of the conversation.

When you click "New Chat," the context window is wiped clean and the conversation starts from scratch.

### Pre-Training and Post-Training

The language model you are talking to is trained in two major stages:

1. **Pre-training:** The model reads essentially all of the internet, chopping it into tokens and compressing that knowledge into a neural network -- think of it as a lossy, probabilistic "zip file." A one-terabyte model might contain roughly one trillion parameters. Through the process of predicting the next token in internet documents, the network acquires a vast amount of world knowledge. This phase is extremely expensive (tens of millions of dollars, months of compute), which means it happens infrequently. That is why models have a **knowledge cutoff** -- their knowledge only extends to the point when pre-training was completed.

2. **Post-training:** This stage attaches a "smiley face" to the zip file. Through supervised fine-tuning on human-curated conversation datasets, the model takes on the persona of a helpful assistant rather than an internet document generator. The personality comes from post-training; the knowledge comes from pre-training.

### The "Zip File" Mental Model

A useful way to think about what you are talking to: it is a fully self-contained entity. By default, there is no calculator, no Python interpreter, no web browsing -- just a neural network that takes in tokens and predicts the next one. If we were to write an introduction for ChatGPT, it might read:

> "Hi, I'm ChatGPT. I am a one-terabyte zip file. My knowledge comes from the internet, which I read in its entirety about six months ago -- and I only remember vaguely. My personality was programmed by example by human labelers at OpenAI."

This framing helps set appropriate expectations: the model's knowledge is slightly out of date, probabilistic, and better on topics that are frequently discussed on the internet.

---

## Practical Tips for Using LLMs

### Start New Chats Frequently

As conversations grow longer, the context window fills with tokens. This matters for two reasons:

1. **Distraction:** The model's "working memory" becomes cluttered. Irrelevant tokens from earlier in the conversation can decrease accuracy.
2. **Performance:** More tokens in the window means slightly slower and more expensive computation for each new response.

**Recommendation:** Whenever you switch topics, start a new chat. Think of the context window as a precious resource -- keep it focused on the current task.

### Be Mindful of Which Model You Are Using

Different models have very different capabilities. In ChatGPT, you can check the model selector in the top-left corner. When not logged in or on the free tier, you may be using a smaller model like GPT-4o Mini, which is less creative, less knowledgeable, and more prone to hallucination than the full GPT-4o.

### Understand Pricing Tiers

Most LLM providers offer tiered pricing:

- **Free tier:** Access to smaller, less capable models (e.g., GPT-4o Mini)
- **Plus tier (~$20/month):** Access to flagship models like GPT-4o with usage limits
- **Pro tier (~$200/month):** Unlimited access to the best models plus premium features like Deep Research

The same principle applies across providers -- Claude, Gemini, Grok all have their own tiers. For professional use, paying for the top-tier models is often well worth the investment.

### Consult the "LLM Council"

One effective strategy is to ask the same question to multiple models and compare their answers. Think of it as convening a "council of language models." This is particularly useful for important decisions, where getting diverse perspectives can surface better answers.

---

## Thinking and Reasoning Models

### What Are Thinking Models?

Beyond standard pre-training and post-training, a third stage has emerged: **reinforcement learning (RL)**. In this stage, models practice on large collections of problems (math, code, logic) and discover effective thinking strategies through trial and error. The resulting models exhibit an "inner monologue" -- they try ideas, backtrack, revisit assumptions, and work through problems step by step.

This approach was popularized by DeepSeek's paper on incentivizing reasoning capabilities via reinforcement learning, and all major labs now offer some form of thinking model.

### How to Identify Thinking Models

- **OpenAI:** Models starting with "o" (o1, o3-mini, o1-Pro) are thinking models
- **Grok:** Toggle the "Think" button to enable reasoning mode
- **Claude:** As of Claude 3.7, "Extended Thinking" mode is available
- **DeepSeek:** DeepSeek R1 (available through Perplexity)

### When to Use Them

Thinking models shine on **difficult problems in math, code, and logic**. They take longer -- sometimes several minutes -- because the model is generating many tokens of internal reasoning before producing a final answer.

**Practical example:** Karpathy encountered a gradient check bug in a multi-layer perceptron implementation. GPT-4o (without thinking) gave generic debugging advice that did not solve the problem. When he switched to o1-Pro (a thinking model), it thought for one minute and correctly identified the parameter packing/unpacking mismatch.

Interestingly, Claude 3.5 Sonnet (not a thinking model) also solved the same problem, as did Gemini and Grok 3. This illustrates that thinking models provide a meaningful accuracy boost on hard problems, but capable non-thinking models can sometimes solve them too.

**Rule of thumb:** Start with non-thinking models (they respond faster). If the answer seems inadequate, switch to a thinking model.

---

## Tool Use: Internet Search

### Why Search Matters

The language model's knowledge has a cutoff date. For anything recent -- news, schedules, current events -- the model needs to search the internet. The mechanism works as follows:

1. The model emits a special "search" token
2. The application intercepts this, performs web searches, visits pages, and extracts their text
3. All that text is inserted into the context window
4. The model can now reference this fresh information to answer your question

### Search in Practice

**Example:** Wanting to know when new episodes of White Lotus Season 3 were releasing -- information that postdates the model's training. Rather than manually Googling, clicking links, and sifting through ads, you can ask the model and it handles the entire search process, returning a clean answer with citations.

Different providers handle search differently:
- **Perplexity:** Purpose-built for search queries, with strong citation support
- **ChatGPT:** Has a "Search the web" button; sometimes auto-detects search needs
- **Grok:** Supports search, often auto-triggers it
- **Claude:** As of the time of the video, did not have integrated web search
- **Gemini:** Some models have search access, some do not (e.g., 2.0 Pro Experimental lacked it)

### Types of Queries Best Suited for Search

Karpathy's real search queries illustrate the pattern -- use search whenever information is **recent**, **niche**, or **likely to change over time**:

- "Is the market open today?" (time-sensitive)
- "Where is White Lotus Season 3 filmed?" (niche, recent)
- "Does Vercel offer a PostgreSQL database?" (offerings change over time)
- "What is Apple launching tomorrow?" (very recent)
- "Why is Palantir stock going up?" (current events)
- "Is it safe to travel to Vietnam?" (conditions change)
- Trending topics from social media ("What is happening with USAID?")

---

## Deep Research

### What It Is

Deep Research combines internet search with extended thinking, running for **10-15 minutes** to produce a comprehensive research report. It issues many search queries, reads through papers and articles, synthesizes information, and produces a structured document with citations.

### Availability

- **ChatGPT:** Available on the Pro tier ($200/month); generally produces the most thorough reports
- **Perplexity:** Has a "Deep Research" mode
- **Grok:** Has "Deep Search" with similar functionality

### Practical Examples

**Supplement research:** Karpathy wanted to understand Calcium Alpha-Ketoglutarate (Ca-AKG), an ingredient in a longevity supplement. He prompted Deep Research to investigate its efficacy in human and animal models, mechanisms of action, and safety concerns. After about 10 minutes, ChatGPT produced a detailed report covering research in worms, Drosophila, mice, and human clinical trials, with proposed mechanisms and safety information -- all with citations.

**Product comparison:** When switching browsers, he used Deep Research to compare Brave and Arc on privacy. The report helped him make an informed decision (he switched to Brave).

**Company research:** He asked for a table of major LLM labs in the USA with funding data. This example also illustrates limitations -- the table had some inaccuracies (xAI was missing, Hugging Face arguably should not have been included), and some numbers were questionable.

### Important Caveats

Deep Research reports are **first drafts**, not verified truth. Hallucinations can still occur at any point. The citations are the most valuable part -- use them as starting points for your own verification. Always treat the output as a research launching pad rather than a final answer.

---

## File Uploads and Reading Documents with LLMs

### Reading Papers

One of the most powerful use cases for LLMs is reading documents together with them. You can upload a PDF (or paste text) into the context window and then ask questions about it.

**Example:** Karpathy uploaded a paper from the Arc Institute about Evo 2, a language model trained on DNA. Despite not being a biologist, he could ask for a summary, then dive deeper into specific sections, asking clarifying questions as he read.

Under the hood, the PDF is likely converted to text (images may be discarded or poorly understood), and that text is loaded into the token window as working memory.

### Reading Books

Karpathy makes a strong recommendation: **do not read books alone anymore.** He always involves an LLM as a reading companion.

**Example:** While reading *The Wealth of Nations* by Adam Smith (1776), he would copy-paste the chapter he was currently reading into Claude or ChatGPT, ask for a summary to orient himself, and then ask questions as he read through the text.

This approach dramatically increases retention and comprehension, and is especially valuable when:
- Reading material outside your area of expertise (e.g., biology papers)
- Reading older texts with unfamiliar language (e.g., Shakespeare, 18th-century economics)
- Approaching any dense or technical material

**Current limitation:** There is no seamless tool that lets you highlight a passage in a book and immediately ask an LLM about it. The process remains somewhat clunky -- copying and pasting between the book and the chat interface. But even in this awkward form, it is tremendously helpful.

---

## Python Interpreter and Advanced Data Analysis

### Code Execution as a Tool

Beyond text responses, LLMs can write and execute computer programs. When the model encounters a problem it cannot solve "in its head" (e.g., complex arithmetic), it can emit special tokens that signal the application to run code.

**Simple example:** Ask ChatGPT "What is 30 times 9?" and it will likely compute the answer directly (270). But ask it to multiply two large numbers, and it will open a Python interpreter, write a short program, execute it, and return the precise result.

### Beware of Inconsistent Tool Access

Not all models have access to code execution:
- **ChatGPT:** Has a built-in Python interpreter
- **Claude:** Can write and run JavaScript
- **Grok 3:** At the time of the video, did not have a code interpreter -- it would attempt multiplication "in its head" and get impressively close but ultimately wrong answers
- **Gemini:** Also attempted mental math, producing incorrect results for sufficiently hard problems

**Key takeaway:** If a model does not have code execution tools, it may confidently hallucinate numerical results. Always be aware of what tools your model has access to.

### Advanced Data Analysis

ChatGPT's Advanced Data Analysis feature lets you use the model as a junior data analyst. You can upload spreadsheets, collect data via search, and have the model generate plots and figures.

**Example:** Karpathy researched OpenAI's valuation over time, had ChatGPT create a table, then plot the data on a log scale. He then asked for a trend line extrapolation to 2030.

However, this example also illustrates important pitfalls:
- The model silently assumed a $100M valuation for 2015 (where data was "N/A") without flagging the assumption
- It reported a 2030 projected valuation of $1.7 trillion, but the actual extrapolation was roughly $20 trillion -- a clear hallucination in the summary text

**Lesson:** Advanced Data Analysis is powerful but requires scrutiny. Always read the generated code, verify assumptions, and double-check reported numbers. Treat it like working with a very capable but absent-minded junior analyst.

---

## Claude Artifacts

### What Are Artifacts?

Claude has a unique feature called **Artifacts** that allows the model to write interactive applications (using React) that run directly in your browser. This is a fundamentally different paradigm from traditional software: instead of using pre-built apps, the AI writes a custom application just for you, on the fly.

### Flashcards Example

Karpathy asked Claude to generate 20 flashcards from a Wikipedia article about Adam Smith, then asked it to create an interactive flashcard app. Claude wrote React code that rendered a fully functional flashcard interface -- with card flipping, progress tracking, shuffling, and a reset button.

### Diagram Generation

The use case Karpathy finds most valuable is **conceptual diagram generation**. When reading a book chapter, he asks Claude to create a conceptual diagram, and it generates a **Mermaid diagram** that visually lays out the chapter's argument structure.

**Example:** For Adam Smith's chapter on the division of labor and market extent, Claude produced a tree diagram showing how the key principle connects to trade examples, geographic factors, transport comparisons, and historical civilizations -- a visual summary that aids memory and comprehension.

### Limitations

Artifact apps are client-side only -- there is no backend, no database, no persistent storage. They are local apps running in the browser. But for prototyping, visualization, and educational tools, they can be remarkably useful.

---

## Vibe Coding with Cursor

### Beyond Copy-Pasting Code

For professional coding, going to ChatGPT and copying code snippets back and forth is too slow and lacks context. Instead, dedicated coding tools like **Cursor** (as well as VS Code, Windsurf, etc.) integrate LLMs directly into your development environment.

Cursor works with the files on your local file system. Under the hood, it calls Claude's API, but it handles all the context management automatically -- your project files, directory structure, and conversation history are all accessible to the model.

### The Evolution of AI-Assisted Coding

The tools have evolved through several levels of capability:

1. **Cmd+K (inline edit):** Change a single line of code with a natural language instruction
2. **Cmd+L (explain):** Highlight code and ask the model to explain it
3. **Cmd+I (Composer/Agent):** An autonomous agent that can execute commands, edit across multiple files, install dependencies, and make sweeping changes to your codebase

### Vibe Coding in Action

Karpathy demonstrates building a Tic Tac Toe app from scratch in about a minute using Cursor's Composer. He wrote approximately five sentences of instructions, and Cursor (using Claude 3.7 Sonnet) set up the project, wrote all the CSS and JavaScript, and deployed it locally.

He then asked for confetti effects when a player wins. The agent installed a `react-confetti` library, added winning cell styling, fade-in animations, and even attempted to add a victory sound effect -- downloading a sound file from a URL it somehow knew about. The entire enhancement took about a minute of wall-clock time with minimal human intervention.

**The key insight:** With vibe coding, you give up fine-grained control in exchange for speed. If something breaks, you can always fall back to traditional programming since you have access to all the files. But for rapid prototyping and many development tasks, letting the AI agent drive is remarkably effective.

---

## Multimodality: Voice Input and Output

### Speech-to-Text (Fake Audio)

Roughly half of Karpathy's queries are spoken rather than typed. On mobile, the percentage is even higher (around 80%).

- **Mobile:** The ChatGPT app has a microphone button that transcribes speech to text before sending it to the model
- **Desktop:** ChatGPT's desktop app does not have a built-in microphone button for speech-to-text. Instead, system-wide transcription apps like **SuperWhisper**, WhisperFlow, or MacWhisper can be used. You bind a hotkey (e.g., F5), speak, press the hotkey again, and the transcription appears wherever your cursor is

For output, most apps have a "Read Aloud" button that converts the model's text response to speech using a text-to-speech model.

This is "fake audio" because the model itself still processes text -- the audio conversion happens as pre- and post-processing.

### Advanced Voice Mode (True Audio)

**Advanced Voice Mode** is fundamentally different. Here, audio is tokenized directly -- broken into spectrograms, windowed, and quantized into audio tokens -- and the language model processes these audio tokens natively. There is no text intermediary.

This enables capabilities that fake audio cannot match:
- The model can adjust its speaking style on command (speak like Yoda, like a pirate, tell a story)
- It can attempt to speak very fast
- It understands vocal nuance and tone
- It can make animal sounds (though it sometimes refuses)

**Availability:** Advanced Voice Mode is available in ChatGPT (originally Pro-only, but rolling out to free users) and in Grok's mobile app.

**A note on Grok's voice modes:** Grok offers multiple personality modes (Default, Romantic, Unhinged, Conspiracy, and more) that produce dramatically different conversational styles -- ranging from thoughtful to genuinely unhinged. If you want entertainment value, Grok's voice modes are notably less restrained than OpenAI's.

---

## Image Understanding and Generation

### Image Input

Images can be tokenized just like text and audio. An image is chopped into a grid of patches, each patch is matched to the closest entry in a vocabulary of possible patches, and the resulting token sequence is fed into the model. The transformer itself does not distinguish between text, audio, and image tokens -- it simply models statistical patterns in token streams.

**Practical examples of image input:**

- **Nutrition label analysis:** Photographing a supplement label, having the model transcribe and categorize ingredients by safety profile
- **Blood test interpretation:** Uploading screenshots of blood test results panel by panel, verifying the transcription, then getting interpretations and context (while noting this should supplement, not replace, a doctor's advice)
- **Math expressions:** Photographing a complex mathematical expression from a paper and having it converted to text for further analysis
- **Product ingredient analysis:** Photographing toothpaste ingredients to understand which are functional and which are unnecessary additives
- **Meme explanation:** Uploading a meme and asking the model to explain the joke (a group of crows approaching each other = "attempted murder")

**Best practice:** When uploading images, first ask the model to transcribe the relevant information into text. Verify the transcription before asking analytical questions. This two-step approach ensures the model is working with accurate data.

### Image Output

Models like DALL-E 3 (integrated into ChatGPT) and competitors like **Ideogram** can generate images from text prompts. Note that in the current implementation, image generation typically uses a separate model -- ChatGPT generates a caption, which is sent to the image generation model.

Karpathy uses image generation primarily for content creation -- YouTube thumbnails, icons, and illustrative images.

---

## Video Capabilities

### Video Input

Advanced Voice Mode on the ChatGPT mobile app includes camera access. You can point your phone's camera at objects and ask questions in real time. Karpathy demonstrated this by pointing at:

- Acoustic foam panels (correctly identified)
- Book covers (*Genghis Khan and the Making of the Modern World*, *Surely You're Joking, Mr. Feynman* -- both identified)
- A portable CO2 monitor (identified as an Aranet4, with reading interpretation)
- A map of Middle-earth (correctly identified)

Under the hood, the model likely processes individual image frames (perhaps one per second) rather than true video, but the user experience feels like real-time video understanding.

### Video Output

AI video generation models have made remarkable progress. Tools like Sora (OpenAI), Veo 2, and others can generate impressive video clips from text prompts. Karpathy does not use these extensively in his own work but acknowledges they are evolving rapidly and are particularly relevant for creative professionals.

---

## NotebookLM Podcasts

Google's **NotebookLM** offers a fascinating capability: upload any documents (PDFs, text, web pages) and it will generate a **custom podcast** about them. The generated audio features two hosts discussing the material in an engaging, conversational format.

**Example:** Karpathy uploaded the Evo 2 paper and received a roughly 30-minute podcast covering the key concepts. Features include:
- Customizable podcast focus via special instructions
- Regeneration with different parameters
- **Interactive mode:** You can break into the podcast and ask questions while it is playing

**Use case:** This is ideal for topics where you have passive interest, are not an expert, and want a casual overview -- perhaps during a walk or a long drive. Karpathy created an entire Spotify series called "Histories of Mysteries" using NotebookLM, generating deep-dive podcasts on various topics of personal interest.

---

## Quality of Life Features

### Memory

ChatGPT has a **memory feature** that persists information across conversations. Normally, starting a new chat wipes all context. But when the model learns something about you -- your preferences, interests, background -- it can save a short summary to a memory bank.

This memory bank is prepended to every new conversation, giving the model persistent context about you. Memories accumulate naturally over time through regular use, or you can explicitly ask ("please remember that I prefer X").

Over time, this makes ChatGPT noticeably more personalized. For example, knowing your taste in movies leads to better movie recommendations. You can view, edit, add, and delete memories in the settings.

As of the time of the video, memory was largely unique to ChatGPT among the major providers.

### Custom Instructions

In ChatGPT's settings, you can define **custom instructions** that apply to all conversations. These let you shape the model's personality and output style globally.

**Examples of useful custom instructions:**
- "Do not speak like an HR business partner. Talk to me normally."
- "Be educational whenever you can -- provide explanations, insights, and context."
- Language-specific defaults (e.g., "When providing Korean text, use the polite formal register by default")

Other LLM providers offer similar customization in their settings.

### Custom GPTs

Custom GPTs allow you to save a specific prompt configuration as a reusable mini-app. This is essentially a **few-shot prompt** saved permanently so you do not have to re-enter it every time.

Karpathy's custom GPTs focus heavily on language learning:

1. **Korean Vocabulary Extractor:** Given a Korean sentence, extracts all vocabulary items in "Korean; English" format suitable for importing into Anki flashcards. The instructions include detailed examples (few-shot prompting).

2. **Korean Detailed Translator:** Far superior to Google Translate or Papago for language learners. Given a Korean sentence, it provides a full translation, then breaks down every word, particle, and grammatical structure with explanations. You can ask follow-up questions about any aspect of the translation.

3. **Korean Caption OCR + Translator:** Accepts a screenshot from a Korean TV show, performs OCR on the subtitle text, translates it, and breaks down the grammar -- all in one step. Useful for studying while watching content like *Singles Inferno*.

**How to create a Custom GPT:** Navigate to "My GPTs" in ChatGPT, create a new GPT, and configure the instructions. The key to effective custom GPTs is **few-shot prompting** -- include concrete input/output examples, not just task descriptions. This mirrors how humans learn best: through demonstrated examples rather than abstract instructions.

Custom GPTs are primarily a ChatGPT feature, though other providers may offer similar project or system-prompt functionality.

---

## Summary: Navigating the LLM Landscape

The LLM ecosystem is rapidly growing, changing, and shifting. Here is a framework for thinking about the key dimensions:

### 1. The Base Model (The "Zip File")
Know which model you are using and what pricing tier you are on. Larger models have more world knowledge, better writing, and greater creativity. Smaller models are cheaper but more limited and more prone to hallucination.

### 2. Thinking/Reasoning
Reinforcement-learning-trained reasoning models provide higher accuracy on math, code, and complex logic. Try without reasoning first; switch to a thinking model when the problem demands it.

### 3. Tool Use
- **Internet search:** For fresh or frequently changing information
- **Code interpreter:** For computation, data analysis, and figure generation
- **Deep Research:** For comprehensive, multi-source research reports
- **Artifacts:** For interactive prototyping and diagrams
- **Cursor/Composer:** For professional software development

### 4. Multimodality
Both input and output across text, audio, images, and video. Some modalities are handled natively by the model (more powerful), while others are handled by separate models stitched together (less integrated but still useful).

### 5. Quality of Life
Memory, custom instructions, custom GPTs, file uploads, and the distinction between web and mobile app capabilities.

### Choosing Your Tools

ChatGPT remains the best default -- the incumbent with the most features. But each provider has unique strengths:
- **Perplexity** excels at search queries
- **Claude** offers superior Artifacts for prototyping and diagrams
- **Grok** provides entertaining and less restricted voice interactions
- **NotebookLM** uniquely generates custom podcasts
- **Cursor** is the tool of choice for professional AI-assisted coding

Experiment across providers, find what works best for your specific use cases, and do not hesitate to maintain subscriptions to several if they add value to your work. The landscape will continue to evolve rapidly, but the fundamental patterns -- tokens, context windows, tool use, and multimodality -- provide a stable framework for understanding whatever comes next.
