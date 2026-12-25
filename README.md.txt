# Sentiment Analysis and Text Generation Using Python

## Project Overview
This project demonstrates Natural Language Processing (NLP) tasks using the Hugging Face Transformers library. It uses pre-trained models to classify customer reviews, generate text and answer simple questions.

## Features

- Sentiment Analysis: Classifies customer reviews as positive or negative.
- Text Generation: Generates additional text based on a given prompt using DistilGPT-2.
- Question Answering: Uses Qwen2.5-1.5B-Instruct to respond to general questions.
- Multiple Prompts: Processes different questions using a loop.

## Technologies Used
- Python
- Hugging Face Transformers
- Pre-trained NLP models
- DistilGPT-2
- Qwen2.5-1.5B-Instruct

## Models Used

| Model | Purpose |
|---|---|
| Default sentiment-analysis model | Sentiment classification |
| DistilGPT-2 | Text generation |
| Qwen2.5-1.5B-Instruct | Text generation and question responses |

## Project Workflow

1. Import the Transformers library and pipeline.
2. Load a pre-trained sentiment analysis model.
3. Provide four customer reviews with different delivery and product-quality statements.
4. Classify each review and display the sentiment results.
5. Load DistilGPT-2 to generate text from a customer-service prompt.
6. Load Qwen2.5-1.5B-Instruct to generate responses to questions.
7. Display the generated outputs.

## Installation

Install the required library:

bash
pip install transformers torch


## How to Run

1. Open the Python notebook in Google Colab or a suitable Python environment.
2. Install the required dependencies.
3. Run the code cells.
4. View the sentiment classification results and generated text.

## Sample Inputs
Sentiment Analysis:
- The delivery was on time and the product quality is excellent.
- The delivery was not on time and the product quality is excellent.
- The delivery was on time and the product quality is worst.
- The delivery was not on time and the product quality is worst.

Text Generation:
- Customer-service response prompt.

Question Responses:
- What is AI?
- Give the information about Codegnan placements.
- Why do you choose Codegnan instead of other training centers?

## Learning Outcomes

- Understanding basic NLP concepts.
- Using pre-trained models through Hugging Face pipelines.
- Performing sentiment classification.
- Generating text using language models.
- Experimenting with instruction-based models.

## Future Enhancements

- Analyze reviews from uploaded files.
- Generate more personalized customer-service responses.
- Improve question answering with relevant reference information.
- Build an interactive web interface using Gradio or Flask.

## Author
Uma Maheswari Sanagasetty