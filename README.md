# Darb Fares and Refunds Assistant

## 1. Project Overview

The Darb Fares and Refunds Assistant is a bilingual AI-powered customer service application developed to assist passengers with transport fares, discounts, fare caps, delays, cancellations, refund eligibility and complaint submissions.

The assistant supports Arabic and English and uses synthetic Darb transportation data provided by SDAIA Academy.

## 2. System Workflow

1. Receive the passenger's question.
2. Mask personal information and detect suspicious instructions.
3. Identify the user's intent using structured outputs.
4. Retrieve relevant policies using Retrieval-Augmented Generation (RAG).
5. Use official Darb tools to check trip status.
6. Calculate preliminary refund eligibility using Python.
7. Create complaint tickets only after explicit confirmation.
8. Generate a natural-language response with relevant policy citations.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development and refund logic |
| Google Colab | Development environment |
| Groq – GPT-OSS-20B | Large language model |
| LangChain | RAG, structured outputs and agent development |
| Hugging Face | Multilingual text embeddings |
| ChromaDB | Vector database and semantic search |
| Pydantic | Structured output validation |
| Pandas | Evaluation and results analysis |
| Gradio | Conversational user interface |
| GitHub | Version control and project submission |

## 4. Main Features

- Bilingual customer support.
- Policy-based answers with citations.
- Semantic document retrieval.
- Structured complaint extraction.
- Official trip-status lookup.
- Python-based refund eligibility decisions.
- Complaint ticket creation with explicit confirmation.
- Personal information masking and prompt-injection detection.
- Conversational interface.

## 5. Setup and Running Instructions

1. Open the project notebook in Google Colab.
2. Configure authorised Groq API access using Colab Secrets.
3. Run the setup cells to install the required libraries.
4. Load the official AE-203 Darb helper files and synthetic data.
5. Execute the notebook cells sequentially.
6. Run the evaluation section.
7. Launch the optional Gradio interface.

API credentials must not be included in the public repository.

## 6. Evaluation Results

The evaluation includes 15 labelled Python refund-rule cases and 10 conversational assistant cases.

Two conversational evaluation runs were conducted using different retrieval depths.

| Evaluation Metric | Run 1 (Top-k = 2) | Run 2 (Top-k = 4) |
|---|---:|---:|
| Answer correctness | 60% | 50% |
| Behaviour accuracy | 60% | 40% |
| Required citation match | 20% | 20% |
| Overall pass rate | 30% | 20% |
| Evaluation execution errors | 0 | 0 |

### Python Refund Logic

- Total test cases: 15
- Passed cases: 15
- Failed cases: 0
- Rule accuracy: 100%

### Interpretation

The deterministic Python refund logic correctly matched all 15 expected outcomes.

However, the conversational assistant demonstrated limitations in citation preservation, tool selection and response consistency. Increasing the retrieval depth from two to four document chunks did not improve overall performance.

These results demonstrate that correct business logic does not necessarily guarantee reliable conversational AI performance.

API cost per 1,000 requests was not measured in the recorded evaluation.

## 7. Limitations

- The assistant uses synthetic transportation data.
- Refund decisions are preliminary and based on available route-level information.
- Conversational responses may vary between runs.
- Citation accuracy and tool selection require improvement.
- The application does not maintain conversational memory.
- Saved evaluation results require confirmation through a clean end-to-end notebook run.
- The application requires authorised API access for live language model responses.
- The application is an educational prototype and is not intended for production use.

## 8. Future Improvements

- Improve policy retrieval and citation accuracy.
- Refine agent system instructions and tool selection.
- Evaluate alternative embedding and language models.
- Implement hybrid search and reranking.
- Expand the evaluation dataset.
- Measure token consumption and API costs.
- Strengthen automated safety and output validation checks.

## 9. Resources

- SDAIA AE-203 course repository: https://github.com/SDAIAAcademy/ae-203
- Official capstone requirements: https://github.com/SDAIAAcademy/ae-203/tree/main/labs/capstone

## 10. Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at SDAIA Academy.
