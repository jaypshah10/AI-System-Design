# AI System Design
This repository contains the notebooks and results for the AI System Design Bootcamp.
## Week 1: LevelUp Air support assistant
The Week 1 notebook compares open-weight Qwen3 models for a flight-support drafting assistant. Use the assignment or the completed submission:
- [Assignment notebook](Week1/AI_System_Design_Bootcamp_·_Week_1_Assignment.ipynb)
- [Completed Week 1 submission](Week1/My_AI_System_Design_Bootcamp_·_Week_1_Assignment.ipynb)
- [Launch memo and findings](Week1/README.md)
- [Recorded evaluation data](Week1/results.csv)
Open either notebook in Google Colab. The setup cell requires a T4 GPU, a Hugging Face account, and an `HF_TOKEN` Colab secret. It loads `Qwen/Qwen3-1.7B` and, for the final comparison, `Qwen/Qwen3-4B` from Hugging Face.
Run the setup cell first, select a T4 GPU under **Runtime > Change runtime type**, and add the Hugging Face token to Colab Secrets. The notebook will upgrade `transformers` to 4.56 or newer if needed.
