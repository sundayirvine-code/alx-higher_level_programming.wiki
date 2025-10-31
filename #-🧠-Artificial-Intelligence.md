# Fundamentals

## 1.1 Natural vs. Artificial Intelligence

Natural intelligence is demonstrated through diverse activities like driving on highways, solving complex math, crafting poetry, and mastering music.  
These skills—**learned rather than innate**—showcase our brain's remarkable ability to process vast amounts of information.  

The human brain is incredibly sophisticated, with its capacity to acquire and apply knowledge leading to:
- **Technological innovations** that far surpass the tools of past centuries.  
- **Tool creation**, highlighting our unique ability as humans to enhance our productivity through innovation.

## 1.2 Brief History of AI

- Early Beginnings: 
  - **1950 – Alan Turing's Seminal Question:** Alan Turing publishes *“Computing Machinery and Intelligence”* asking, *“Can machines think?”* and introduces the **Turing Test** as a criterion for machine intelligence.

- Formal Recognition: 
  - **1956 – Dartmouth Conference:** The term *“Artificial Intelligence”* is coined, marking the **formal start** of AI as a field of study.

- Period of Stagnation: 
  - **1960s–1970s – AI Winter:** Limited technology and lack of data caused reduced funding and slowed progress.

- Technological Resurgence: 
  - **1997 – IBM’s Deep Blue:** Defeats world chess champion Garry Kasparov, reigniting global AI interest.  
  - **Late 1990s–2000s:** A surge in computing power and the Internet accelerates AI research.

- Advancements in Neural Networks
  - **2006 – Geoffrey Hinton’s Deep Learning Paper:** Revives neural networks via deep learning techniques requiring vast data and computation.  
  - **2011 – IBM’s Watson on *Jeopardy!*:** Showcases advanced natural language processing.  
  - **2012 – Stanford & Google’s Unsupervised Learning Paper:** Breakthrough in deep neural networks and image recognition.

- Breakthroughs in Language Processing
  - **2017 – Transformers (Google Brain):** Revolutionize NLP using *self-attention* for efficient sequence handling.  
  - **2018 – OpenAI’s GPT:** Launches generative transformer models, leading to **ChatGPT (2022)**.

---

## 1.3 Demystifying AI, Data Science, Machine Learning, and Deep Learning

- **Artificial Intelligence (AI)**
  - **Objective:** Create machines that mimic human intelligence through learning.  
  - **Scope:** The overarching discipline that includes **Machine Learning** and **Deep Learning**.

- **Machine Learning (ML)**
  - **Definition:** Uses statistical methods for machines to improve with experience.  
  - **Examples:**
    - Predicting movies based on viewing history.  
    - Using transaction data to generate credit scores.
  - **Importance:** Core driver enabling computers to learn and make predictions from data.

- **Data Science**
  - **Relationship:** Broader than AI/ML — includes statistical methods, visualization, and inference.  
  - **Applications:**
    - Predicting future client orders.
    - Correlating store visits with order volume.
  - **Goal:** Understand and visualize data to aid decision-making.


## 1.4 Weak vs. Strong AI

- Narrow AI
  - **Definition:** Designed for specific, limited tasks.  
  - **Example:** Movie recommendation systems.

- Semi-Strong AI
  - **Example:** OpenAI’s **ChatGPT (GPT-3.5)** — performs varied tasks:
    - Writing jokes, proofreading, solving problems, creating visuals.
  - **Relevance:** Its human-like responses align with **Turing Test** principles.

- Artificial General Intelligence (AGI)
  - **Goal:** Machines capable of outperforming humans across domains.  
  - **Status:** Not yet achieved; ongoing work by OpenAI and Google.  
  - **Ethics:** Raises crucial questions as we near potential human-level AI.

---

## 2. Data & AI
### 2.1 Structured vs. Unstructured Data

**Structured Data**
- Organized into rows/columns (e.g., Excel spreadsheets).

**Unstructured Data**
- No fixed schema; includes text, images, videos, and audio.  
- Represents **80–90%** of global data.

**Evolution of Data Value**
- Past: Structured data valued more.  
- Present: AI unlocks insights from unstructured data (e.g., Meta, Google).

*The MNIST Database*
- **Overview:** 70,000 handwritten digits (28×28 pixels).  
- **Purpose:** Train ML algorithms to recognize digits despite handwriting variance.

**Machine Learning Process**
- Training on binary pixel data (0–255 grayscale).  
- Learns to differentiate digits (0–9).

**Broader Implications**
- All data — images, audio, video — is converted to machine-readable format.  
- AI learns to detect patterns similar to human perception.

**Quality Matters**
- “**Garbage in, garbage out**” — poor data = poor models.


### 2.3 Labeled vs. Unlabeled Data

**Labeled Data**
- Manually tagged (e.g., “dog” vs. “not dog”).  
- Increases accuracy but costly to prepare.

**Unlabeled Data**
- No preexisting tags; AI must find patterns autonomously.  
- Cheaper but less precise.

**Choosing Between Them**
- Depends on project scope, resources, and accuracy needs.

### 2.4 Metadata — *Data About Data*

**Digital Explosion**
- Growth from mobile, IoT, sensors, and social media = vast unstructured data.

**Metadata**
- Describes key attributes (author, date, type, file size).  
- Crucial for managing massive digital ecosystems.


## 3. Key AI Techniques

- Machine Learning
  - **Supervised Learning**
    - Uses **labeled data**.  
    - Examples:
      - Classification: Dog vs. not dog.
      - Regression: Predicting house prices.

  - **Unsupervised Learning**
    - No labels; finds hidden patterns.  
    - Example: Customer segmentation.

  - **Reinforcement Learning**
    - Learns via **rewards and penalties**.  
    - Used in robotics and Netflix’s recommendation engine.

- Deep Learning
  - **Inspiration:** The human brain.  
  - Uses **Artificial Neural Networks (ANNs)** to process data in layers.

  - **Example:**  
    - MNIST dataset — identifies handwritten digits using:
      - Input layer (pixels)
      - Hidden layers (features)
      - Output layer (digit classification)

**Significance:**  
Deep learning powers major AI breakthroughs in **vision, speech, and language**.

---

## 4. Important AI Branches

### 4.1 Robotics

**History:**  
From Da Vinci’s automata to modern industrial robots.

**Modern Robotics:**
- Combines **mechanical, electrical, and AI engineering**.  
- Uses **Computer Vision**, **SLAM**, **Reinforcement Learning**, and **NLP**.

**Applications:**
- Industrial automation  
- Medical surgery  
- Agriculture  
- Space exploration  
- Security and rescue operations

### 4.2 Computer Vision

**Function:** Enables machines to interpret visual data.

**Main Models:**
- **CNNs:** Recognize image hierarchies.  
- **Transformers:** Used in generative visual AI.  
- **GANs:** Create realistic images.  
- **Specialized Nets:** U-Net (medical imaging), EfficientNet (optimization).

**Applications:**
- Self-driving cars  
- Surveillance  
- Medical imaging  
- Virtual & augmented reality

---

### 4.3 Traditional ML

Though less publicized, traditional ML underpins:
- Fraud detection  
- Predictive maintenance  
- Demand forecasting  
- Process automation

### 4.4 Generative AI

**Definition:** AI that creates new data or content (text, image, video).  
**Examples:** ChatGPT (text), DALL·E (images).

**Techniques:**
- **LLMs:** Train on massive text corpora.  
- **Diffusion Models:** Generate high-quality images.  
- **GANs:** Compete generator vs discriminator.  
- **Neural Radiance Fields:** Enable 3D reconstruction.  
- **Hybrid Models:** Combine multiple generative techniques.

**Impact:**  
Transforming industries like media, healthcare, architecture, and design.

---

## 5. Understanding Generative AI

### 5.1 Early Approaches to NLP

**Rule-Based NLP (1950s):**  
Used grammar-based logic (e.g., “Can you…” implies a question).  

**Shift to Statistical NLP (1990s):**  
Probabilistic models replaced rules, improving language understanding.

**Example:**  
Analyzing the word *“can”* — predicting its meaning from context.

### 5.2 Recent NLP Advancements

- **Machine Learning Integration (2000s):** NLP scaled with data.  
- **Vector Embeddings:** Represent words as numbers in high-dimensional space.  
- **Neural Networks (2010s):** Improved translation and sentiment understanding.  
- **Transformers (2018):** Revolutionized NLP; foundation for GPT & Gemini.

### 5.3 From Language Models to LLMs

**How They Work:**  
Predict the next word based on prior context.

**Types:**
- **Masked Models:** Predict missing words.  
- **Autoregressive Models:** Generate text sequentially (e.g., GPT).

**Scaling Up:**  
Modern **LLMs** like GPT-3 and GPT-4 contain hundreds of billions of parameters.


### 5.4 Efficiency in LLM Training — Supervised vs. Semi-Supervised

**Supervised Learning:**
- Expensive and labor-intensive.  
- Example: Labeling 100K reviews = $30,000+.

**Unsupervised Learning:**
- Cheaper but lacks structure and context sensitivity.

**Self-Supervised Learning:**
- Models **generate their own labels** from unlabeled data.  
- Enables **LLMs** like ChatGPT to learn contextually and efficiently.

---

### 5.5 Evolution of NLP Models — *N-Grams → RNNs → Transformers*

- **N-Grams:** Simple but limited context.  
- **RNNs:** Introduce sequence memory but struggle with long texts.  
- **LSTMs:** Handle longer dependencies via gating.  
- **Transformers (2017):** Use *attention mechanisms* to model context efficiently.

**Impact:**  
Transformers enabled **Large Language Models (LLMs)** to produce coherent, human-like text.


### 5.6 Phases in Building LLMs

**1. Model Design**
- Choose architecture (Transformer, CNN, RNN).  
- Decide model size and depth.

**2. Dataset Engineering**
- Collect, clean, and structure large text datasets.  
- Address data bias and ethics.

**3. Pretraining**
- Train on vast unstructured corpora.  
- Build foundational understanding before fine-tuning.

---

