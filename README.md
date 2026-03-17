# Conversational Agents & Dialogue Systems (QM 7033)

Course materials and labs for **Retrieval-Augmented Generation (RAG)**, dialogue act tagging, seq2seq dialogue models, restaurant agents, and LLM fine-tuning. Includes HybriDialogue + Contriever-based RAG, Cornell Movie-Dialogs, SWDA, and custom retrieval code.

---

## How to install (for humans and agents)

Follow these steps to get the project running from a fresh clone.

### 1. Clone the repository

```bash
git clone <REPO_URL> "Conversational-Agents-Dialogue-Systems"
cd "Conversational-Agents-Dialogue-Systems"
```

Replace `<REPO_URL>` with your repository URL (e.g. `https://github.com/USERNAME/conversational-agents-dialogue-systems.git`).

### 2. Python environment

- **Recommended:** Python 3.10 or 3.12.
- Use a virtual environment or conda:

```bash
# Option A: venv
python3 -m venv .venv
source .venv/bin/activate   # Linux/macOS
# .venv\Scripts\activate    # Windows

# Option B: conda
conda create -n nlp312 python=3.12 -y
conda activate nlp312
```

### 3. Install dependencies

From the project root:

```bash
pip install -r requirements.txt
```

For **PyTorch**, install the right build for your hardware (not in `requirements.txt` to avoid wrong CUDA/MPS):

- **Mac (Apple Silicon, MPS):**
  ```bash
  pip install torch==2.4.0 torchvision==0.19.0 torchaudio==2.4.0
  ```
- **Linux (NVIDIA CUDA 12.4):**
  ```bash
  pip install torch==2.4.0 torchvision==0.19.0 torchaudio==2.4.0 --index-url https://download.pytorch.org/whl/cu124
  ```
- **CPU only:**
  ```bash
  pip install torch==2.4.0 torchvision==0.19.0 torchaudio==2.4.0
  ```

Optional (if needed on your platform):

```bash
pip install accelerate
```

### 4. Environment variables (optional)

For RAG/retrieval and to avoid threading issues:

```bash
export THREADS=1
export OMP_NUM_THREADS=1
export MKL_NUM_THREADS=1
export OPENBLAS_NUM_THREADS=1
export NUMEXPR_NUM_THREADS=1
export PYTORCH_ENABLE_MPS_FALLBACK=1
```

On Mac with Metal, `PYTORCH_ENABLE_MPS_FALLBACK=1` helps when some ops fall back to CPU.

### 5. Data and assets

- **HybriDialogue / RAG (Lab 4):**
  - `data_api.py` is in the repo; the notebook can also download it from the [HybridDialogue](https://github.com/entitize/HybridDialogue) repo.
  - `experimental_data.json`: the notebook can download it via `gdown` (see notebook cell) if missing.
  - **Wikipedia intro dump (RAG):** ~25GB. The notebook expects the Wikipedia intro-only dump; see notebook or [Contriever](https://github.com/facebookresearch/contriever) for how to obtain and place it (e.g. `enwiki_2020_intro_only` directory or zip). Not included in the repo due to size.

- **Cornell Movie-Dialogs:** The `movie_*.txt` and related files in the repo are from the Cornell Movie-Dialogs Corpus (see `README.txt`).

- **Encoder/decoder checkpoints (`.pth`):** If you need the pre-trained encoder/decoder weights for the seq2seq lab, they must be obtained or trained separately; they are not in the repo because of size.

**Note:** The following large assets are not in the repo (GitHub 100MB limit / size); obtain them as needed:
- `experimental_data.json` — notebook can download via gdown (see Lab 4).
- `enwiki_2020_intro_only.zip` / `enwiki_2020_intro_only/` — Wikipedia intro dump for RAG (~25GB).
- `encoder_*.pth` / `decoder_*.pth` — seq2seq checkpoints; train or obtain separately.
- `glove.6B.50d.txt`, `final_pairs_v21.pkl`, `CA_data.zip`, `DA_data.zip` — see course or notebook for sources.

### 6. Run the notebooks

Open and run the Jupyter notebooks from the project root so that paths (e.g. `./experimental_data.json`, `./data_api.py`, `retrieval/`) resolve correctly:

```bash
jupyter notebook
# or
jupyter lab
```

Key notebooks:

- **Lab 2:** `7033_25_26_Lab2_Dialogue_Act_Tagging_Student.ipynb`
- **Lab 3 (Seq2seq):** `7033_25_26_Lab3_Seq2seq_Dialogue_Model_Student.ipynb`
- **Lab 4 (RAG):** `7033_25_26_Lab4_RAG_Student-2.ipynb`
- **Lab 5 (Restaurant agent):** `Lab5_restaurant_agent_Student.ipynb`
- **Lab 6 (LLM train):** `7033_25_26_Lab6_LLM_Train_Student.ipynb`

RAG uses the `retrieval/` package (Contriever-based passage retrieval). Run notebook cells from the top so that `retrieval` and working directory are set up correctly.

### 7. Quick checklist for an agent

1. Clone repo → `cd` into project root.
2. Create and activate a Python 3.10+ venv or conda env.
3. Run: `pip install -r requirements.txt`.
4. Install PyTorch for the current OS/GPU (see step 3 above).
5. Optionally set env vars in step 4.
6. Download or obtain large assets (Wikipedia dump, `experimental_data.json` if needed) as described in the notebooks.
7. Open the relevant notebook and run cells from the start.

---

## Project layout (summary)

- **Notebooks:** Lab 2–6 (dialogue acts, seq2seq, RAG, restaurant agent, LLM training).
- **`retrieval/`:** Contriever-based retrieval (`passage_retrieval.py`, `retrieval/src/`).
- **`data_api.py`:** HybriDialogue data API.
- **`ASSIGNMENT_RUBRICS_AND_GUIDELINES.md`:** Assignment and rubric summary.
- **Data:** `experimental_data.json`, Cornell `movie_*.txt`, `swda/`, `menus.json`, `restaurants.json`, `orders.json`, `test_scenarios.json`, etc.
- **PDFs:** Lecture slides and assignment PDFs (in repo for reference).

---

## Requirements (hardware / disk)

- **RAG (Lab 4):** GPU recommended (e.g. A100 40GB); at least ~25GB free for the Wikipedia dump.
- Other labs can run on smaller setups or CPU; seq2seq and LLM training benefit from GPU.

---

---

## Pushing this repository to a remote

From the project root, after creating a new empty repo on GitHub/GitLab (no README, no .gitignore):

```bash
git remote add origin <REPO_URL>
git branch -M main
git add -A
git commit -m "Initial commit: Conversational Agents & Dialogue Systems labs and materials"
git push -u origin main
```

Replace `<REPO_URL>` with your repo URL (e.g. `https://github.com/USERNAME/conversational-agents-dialogue-systems.git`). Large files listed in `.gitignore` are not pushed; see the "Large assets" note above for how to obtain them after cloning.

---

## References

- **HybriDialogue:** [HybridDialogue](https://github.com/entitize/HybridDialogue)
- **Contriever:** [facebookresearch/contriever](https://github.com/facebookresearch/contriever)
