# Real Estate AI Agent: Multimodal Property Matching

## Project Description
This project features an advanced Artificial Intelligence agent designed to transform the real estate search experience. By leveraging a **Retrieval-Augmented Generation (RAG)** architecture, the system maps complex buyer preferences to existing property listings, generating highly personalized descriptions and recommendations.

A standout feature is the integration of **CLIP (Contrastive Language-Image Pre-training)**, which enables multimodal search capabilities. This allows the system to find properties based on both textual requirements and visual similarity, significantly improving the discoverability of listings compared to traditional keyword-based filters.



## Technical Features
* **RAG Pipeline**: Utilizes Large Language Models (LLMs) to process user queries and augment real estate data with personalized context.
* **Vector Database & Embeddings**: Efficiently stores and queries property listings using semantic embeddings for high-precision retrieval.
* **Multimodal Search (CLIP)**: Implements OpenAI's CLIP model to align image and text representations, enabling "search by style" or "search by visual feel."
* **User Persona Matching**: Analyzes free-text inputs to categorize users into specific personas, tailoring the output to match individual expectations.
* **LLM Chains**: Orchestrates the workflow between preference extraction, database querying, and final natural language generation.

## Repository Structure
* `HomeMatch.py`: The core script managing the application logic and matching engine.
* `Personalized Real Estate Agent.ipynb`: Comprehensive development notebook documenting the pipeline from EDA to model implementation.
* `listings.json` / `listings.txt`: Structured and unstructured datasets containing property details.
* `requirements.txt`: Configuration file listing all necessary Python libraries and dependencies.

## Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/StefanoBlando/real-estate-ai-agent.git](https://github.com/StefanoBlando/real-estate-ai-agent.git)

   nstall the required packages:
Bash
2. stall the required packages:
```bash
    pip install -r requirements.txt

License

This project is licensed under the GNU General Public License v3.0. See the LICENSE file for more details.
