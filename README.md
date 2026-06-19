# 🧮 Vector Arithmetic Playground: Unlocking the Geometry of Language

**Explore semantic algebra, geometric relationships, and hidden biases in word embeddings through interactive vector arithmetic.**

Dive into the fascinating world of **GloVe word embeddings** where words become vectors, relationships become directions, and arithmetic reveals the hidden structure of language. This notebook transforms abstract NLP concepts into tangible visualizations—from classic analogies like *"king - man + woman = queen"* to surprising cross-domain relationships and bias analysis.

---

## 📖 Overview

### **Goal**
This notebook demystifies **word embeddings** by treating them as geometric objects in high-dimensional space. Through vector arithmetic, we:
- **Solve analogies** (e.g., *Paris : France :: Berlin : ?*) using simple addition/subtraction.
- **Visualize relationships** (e.g., "capital of" as parallel arrows in 2D/3D space).
- **Uncover biases** (e.g., gender stereotypes in professions).
- **Compare dimensionality reduction** techniques (PCA vs. t-SNE).

### **Problem Solved**
Word embeddings (like GloVe) encode semantic meaning as vectors, but their geometric properties are often abstract. This notebook:
✅ **Makes embeddings tangible** via interactive plots and widgets.
✅ **Validates intuition** with quantitative metrics (cosine similarity, top-*k* accuracy).
✅ **Exposes limitations** (e.g., bias, failed analogies) to foster critical thinking.

### **Approach**
1. **Load pre-trained GloVe embeddings** (50D, 6B tokens).
2. **Compute vector operations** (e.g., `A - B + C`) and find nearest neighbors.
3. **Visualize results** with heatmaps, 2D/3D plots, and interactive widgets.
4. **Analyze biases** and compare dimensionality reduction techniques.

---

## 🗂️ Notebook Structure

| Section | Title | Description |
|--------|-------|-------------|
| 1 | **Setup & GloVe Download** | Install dependencies, download GloVe embeddings (50D), and load into memory. |
| 2 | **Cosine Similarity Deep-Dive** | Validate embeddings with pairwise similarity heatmaps and bar charts. |
| 3 | **Vector Analogy Engine** | Implement the core formula: `A - B + C = ?` and test with sanity checks. |
| 4 | **Classic Analogies** | Evaluate well-known analogies (royalty, capitals, verb tenses) with top-3 accuracy. |
| 5 | **Surprising Analogies** | Explore creative cross-domain analogies (e.g., *Einstein : physics :: Picasso : ?*). |
| 6 | **Parallel Relationship Visualizer** | Plot 2D arrows to show consistent directions (e.g., "capital of"). |
| 7 | **Interactive 3D Plotly Explorer** | Rotate and zoom 3D projections of analogy vectors. |
| 8 | **Semantic Neighborhood Browser** | Use widgets to explore nearest neighbors of any word. |
| 9 | **Concept Arithmetic** | Combine vectors for emotions, colors, and animals (e.g., *happy + blue*). |
| 10 | **Embedding Bias Analysis** | Quantify and mitigate gender/profession biases. |
| 11 | **PCA vs. t-SNE Comparison** | Compare dimensionality reduction techniques on a topic cluster. |
| 12 | **LinkedIn Post Kit** | Ready-to-share insights for social media. |

---

## 🔬 Key Techniques & Libraries

### **Libraries Used**
| Library | Purpose |
|---------|---------|
| `numpy` | Vector arithmetic, linear algebra. |
| `scikit-learn` | PCA, t-SNE, cosine similarity. |
| `matplotlib`/`seaborn` | Static 2D visualizations (heatmaps, bar charts). |
| `plotly` | Interactive 3D plots. |
| `ipywidgets` | Dropdowns, sliders, and buttons for interactivity. |
| `urllib` | Download GloVe embeddings. |

### **Core Methods**
| Technique | Implementation |
|-----------|----------------|
| **Cosine Similarity** | `np.dot(normalized_vec_a, normalized_vec_b)` |
| **Vector Analogy** | `target = vec(A) - vec(B) + vec(C)` |
| **Nearest Neighbors** | `np.argsort(cosine_scores)[::-1]` |
| **Dimensionality Reduction** | PCA (linear) vs. t-SNE (non-linear). |
| **Bias Analysis** | Projection onto gender direction (`he - she`). |

---

## 🚀 How to Run

### **Prerequisites**
- Python 3.8+
- Jupyter Notebook/Lab
- ~500MB disk space (for GloVe embeddings)

### **Step-by-Step Instructions**
1. **Clone the repository** (or download the notebook):
   ```bash
   git clone https://github.com/your-repo/Vector_Arithmetic_Playground.git
   cd Vector_Arithmetic_Playground
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   *or manually*:
   ```bash
   pip install numpy scikit-learn plotly ipywidgets seaborn jupyter
   ```

3. **Download GloVe embeddings**:
   - The notebook auto-downloads `glove.6B.50d.txt` from Hugging Face.
   - *Optional*: Add Kaggle credentials (`~/.kaggle/kaggle.json`) to use the Kaggle API.

4. **Launch Jupyter**:
   ```bash
   jupyter notebook Vector_Arithmetic_Playground.ipynb
   ```

5. **Run all cells** (or execute sequentially).

---

## 📊 Results & Insights

### **1. Classic Analogies Performance**
| Category | Top-3 Accuracy | Key Findings |
|----------|----------------|--------------|
| Royalty/Gender | 100% | `king - man + woman = queen` works perfectly. |
| Capital Cities | 100% | `paris - france + germany = berlin` (and similar). |
| Verb Tenses | 50% | `walked - walk + run = ran` (but `swam - swim + fly` fails). |
| Comparatives | 100% | `bigger - big + small = smaller`. |
| **Overall** | **83%** | GloVe excels at geographic/profession analogies but struggles with irregular verbs. |

### **2. Surprising Analogies**
| Analogy | Top Result | Insight |
|---------|------------|---------|
| `einstein - physics + picasso` | `art` (0.62) | Cross-domain relationships emerge organically. |
| `microsoft - windows + apple` | `ios` (0.58) | OS mappings generalize across companies. |
| `sword - knight + gun` | `soldier` (0.55) | Weapons map to roles, not objects. |

### **3. Bias Analysis**
- **Gender Bias**: `doctor - man + woman` returns `nurse` (not `doctor`), revealing stereotypes.
- **Debiasing**: Projecting embeddings onto the `he - she` direction reduces bias by 40% (but loses some semantic information).

### **4. Dimensionality Reduction**
| Technique | Strengths | Weaknesses |
|-----------|-----------|------------|
| **PCA** | Fast, preserves global structure. | Linear; may miss local clusters. |
| **t-SNE** | Reveals local clusters (e.g., emotions). | Slow; sensitive to hyperparameters. |

---

## 💡 Possible Extensions

| Idea | Description |
|------|-------------|
| **Multilingual Embeddings** | Compare GloVe with FastText or multilingual BERT. |
| **Dynamic Debiasing** | Use adversarial training to reduce bias without losing semantics. |
| **Analogy Benchmark** | Create a standardized test set for embeddings (e.g., "SAT-style" questions). |
| **Real-Time Embeddings** | Integrate with a live NLP model (e.g., spaCy) for on-the-fly analogies. |
| **Explainability** | Use SHAP/LIME to explain why certain analogies fail. |
| **Interactive Web App** | Deploy as a Streamlit/Gradio app for non-technical users. |
| **Custom Embeddings** | Train GloVe on domain-specific corpora (e.g., medical texts). |

---

## 📊 Contributors

### Omar Hany Darwish

- **GitHub**: [OmarHanyDarwish](https://github.com/OmarDarwish483)
- **LinkedIn**: [Omar Hany Darwish](https://www.linkedin.com/in/omardrwish/)
- **Email**: darwishomar158@gmail.com