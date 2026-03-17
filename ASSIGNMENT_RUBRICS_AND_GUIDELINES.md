# ECS7033P – Assignment 1: Rubrics & Guidelines

**Source:** Assignment PDF only (`7033_CA_and_DS___2025_25___Assignment_1-2.pdf`).  
**Deadline:** 10:00:00, 18th March 2026.

---

## Submission

- **One zip file** with all answers to **Parts A–F** in the correct order.
- **Code:** Python; must be **runnable** (penalties if not).
- **Report:** PDF (not Word or handwritten), or text in Jupyter/Colab notebooks.
- Marks are for **correctness of code and performance** and for **clarity of explanations and justifications**.

---

## Part A: Task-Based Conversational Agent (Finite State) [10 marks]

**Platform:** Google Dialogflow CX – tutorial “Build A Virtual Retail Agent”:  
https://codelabs.developers.google.com/codelabs/dialogflow-cx-retail-agent#0

**Steps to follow:** Before you Begin → Environment Setup → Flows → Entity Types → Intents → Pages → Confirmation Page. **Skip Step 8;** use **Step 9** (Test Your Virtual Agent) with the Simulator only (no test set of dialogues).

**Modifications (do not follow tutorial literally here):**
1. **Entity Types (Step 4):** Add one extra artist – **your own name** (extra entity at step 2 in part 4).
2. **Pages (Step 6):**  
   - **Artist Overview** (parameter `artist`): Add yourself to the list (Initial prompt fulfillment → Agent responses → Add Custom payload so “Which artists are included in the catalog?” includes you).  
   - **Product Overview:** Same for parameter `artist` and the two Event Handlers – include yourself.
3. **Confirmation Page (Step 7), first intent route:** Change `confirm.proceed.order` to transition to **End Session Page** and add Agent response: *“Thank you for your order! Your merchandise will be shipped today!”* in Fulfillment.

**Marking – Task 1 [10 marks]:**  
Create the conversational agent and have a dialogue with it; buy merchandise about yourself.

**Report must include:**
- Diagram of the virtual agent.
- The dialogue you had.

---

## Part B: Dialogue Act Tagging [15 marks]

**Lab script:** `7033_25_26_Lab2_Dialogue_Act_Tagging_Student.ipynb`

| Task | Marks | Report requirements |
|------|-------|----------------------|
| **Task 1** | 5 | Utterance-based tagger (standard text classification from lectures). Include **code**, **accuracy figures**, and **explanation** as in the script. |
| **Task 2** | 5 | Minority DA tag analysis + utterance-based tagger with **re-balanced weighted cost function**. Include **code**, **accuracy figures**, and **explanation** as in the script. |
| **Task 3** | 5 | **Hierarchical utterance+DA-context-based tagger**. Include **code**, **accuracy figures**, **explanation**, **effect on minority DA classes**, and **one example of how model outputs changed** as in the script. |

---

## Part C: Sequence-to-Sequence Agent [25 marks]

**Lab script:** `7033_25_26_Seq2seq_Dialogue_Model_Student.ipynb`

| Task | Marks | Report requirements |
|------|-------|----------------------|
| **Task 1** | 10 | Implement seq2seq agent (encoder + decoder). Include **your code**. |
| **Task 2** | 8 | Test on **Cornell** and **HybridDialogue**; discuss findings, differences between datasets and why. Include **training outputs**, **selected query–response pairs with attention weight plots** as in the script, and **discussion**. |
| **Task 3** | 7 | Test and discuss **possible improvements** (as in script). Include **code**, **example outputs**, and **discussion**. |

---

## Part D: Retrieval-Augmented Generation (RAG) [15 marks]

**Lab script:** `7033_25_26_Lab4_RAG_Student.ipynb` (or provided Lab4 script)

| Task | Marks | Report requirements |
|------|-------|----------------------|
| **Task 1** | 8 | Implement and test RAG agent: complete code for **retrieval query** (from user query), **RAG prompt** (query + retrieved docs), **response generation** (query, dialogue context, retrieval results; baseline response generator as guide). Include **code**, **outputs**, and **evaluation**. |
| **Task 2** | 7 | Answer the **three questions** at the end of the lab script. **Explain and justify** in the report. Descriptions can be at the level of query processing, retrieval step, etc. |

---

## Part E: Task-Oriented Dialogue (Restaurant Agent) [20 marks]

**Lab script:** `Lab5_restaurant_agent_Student.ipynb`

Implement the agent via an **LLM prompt** so it can complete the tasks below. For each task, report must include **code (prompt)** and **resulting outputs** for suitable examples, and **explanation of how the prompt allows the agent to complete the task**.

| Task | Marks | Requirement |
|------|-------|-------------|
| **Task 1** | 4 | Agent **handles off-topic user input** appropriately. |
| **Task 2** | 8 | Agent **completes booking conversations** (follow-up questions for missing info, clarification when input is vague). |
| **Task 3** | 2 | Agent **detects incorrect order numbers** and handles them appropriately. |
| **Task 4** | 3 | Agent **handles order cancellation requests** appropriately. |
| **Task 5** | 3 | Agent **allows user to check orders by number**, including previously cancelled orders. |

---

## Part F: Fine-Tuning LLMs [15 marks]

**Lab script:** `Lab6_LLM_Train_Student.ipynb`  
**Model:** Gemma 3 270M – normal fine-tuning then LoRA.

| Task | Marks | Report requirements |
|------|-------|----------------------|
| **Task 1** | 4 | Configure **SFT** with `SFTConfig` and create **SFTTrainer** with appropriate parameters. Score also depends on **evaluation** of fine-tuned model. Include **‘Plot Training Log’** and **‘Evaluate SFT’** outputs. |
| **Task 2** | 6 | Fine-tune with **LoRA**: set **LoRA parameters** with `LoraConfig`, then configure and create **SFTTrainer**. Score also depends on **evaluation**. Include **training plot** and **‘Evaluate LORA’** results. |
| **Task 3** | 5 | **Explain:** difference between normal fine-tuning and LoRA; when each is more appropriate; which method is most appropriate for this setting (SmolTalk, Gemma-3-270m). Did results meet your expectations? |

---

## Checklist for All Parts

- [ ] Part A: Diagram + dialogue; yourself as artist and in responses; confirmation → End Session + given message.
- [ ] Part B: Code, accuracy, explanations; minority analysis; context-based tagger and one example of changed output.
- [ ] Part C: Encoder–decoder code; Cornell & HybridDialogue results and discussion; improvements and discussion.
- [ ] Part D: RAG code (query, prompt, generation); outputs and evaluation; three questions answered with justification.
- [ ] Part E: Prompt + examples + explanation for off-topic, booking, wrong order#, cancellation, check (incl. cancelled).
- [ ] Part F: SFT + LoRA config/training/eval outputs; comparison and appropriateness discussion.
- [ ] Code is runnable; report is PDF or in notebooks; one zip, correct order, submitted by deadline.
