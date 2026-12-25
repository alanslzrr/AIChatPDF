# AIChatPDF

**Ask one question to several PDF files at once.**

AIChatPDF comes from the need to find information that is spread over several documents without reading them one by one. Its main value is a chat that answers from the content of the uploaded files and remembers the conversation, so that each question can build on the previous one.

The application is built with Streamlit. It is a learning exercise in retrieval-augmented generation (RAG) that follows the public tutorial [Chat with Multiple PDFs](https://youtu.be/dXxQ0LR-3Hg) by Alejandro AO; the original code is in [alejandro-ao/ask-multiple-pdfs](https://github.com/alejandro-ao/ask-multiple-pdfs).

**Technologies:** Python, Streamlit, LangChain, OpenAI API, FAISS, PyPDF2.

## How it works

1. PyPDF2 extracts the text of all uploaded files and joins it into one string.
2. `CharacterTextSplitter` divides the text at line breaks into chunks of up to 1,000 characters with an overlap of 200.
3. `OpenAIEmbeddings` computes a vector for each chunk, and FAISS indexes the vectors in memory.
4. For each question, `ConversationalRetrievalChain` retrieves the closest chunks and sends them to the chat model. Follow-up questions are first rewritten with the chat history.
5. The interface shows the conversation, which is kept in the Streamlit session.

The diagram in `docs/` also comes from the tutorial. It shows Pinecone as the vector store, whereas the code uses FAISS.

## Getting started

Python 3.9 and an OpenAI API key are required. The dependencies are pinned to versions from 2023. The default model must be replaced before the application can answer; see [Limitations](#limitations).

```bash
git clone https://github.com/alanslzrr/AIChatPDF.git
cd AIChatPDF
python3.9 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
echo "OPENAI_API_KEY=your_key" > .env
streamlit run app.py
```

Upload the files in the sidebar, select **Process** and then write a question.

## Limitations

- **Default model retired.** `ChatOpenAI()` in the pinned LangChain version requests `gpt-3.5-turbo`, which OpenAI [shut down on 23 October 2026](https://developers.openai.com/api/docs/deprecations). To obtain answers, a current model has to be set in `get_conversation_chain`, for example `ChatOpenAI(model_name="...", temperature=1)`. This LangChain version otherwise sends a temperature of 0.7, which current reasoning models may reject. The change has not been tested with the current OpenAI API.
- The text of the documents is sent to OpenAI to compute embeddings and to generate answers.
- The index is lost when the session ends, and every use of **Process** builds it again.
- Answers do not cite the source file or page.
- Scanned PDFs are not supported, because there is no optical character recognition.
- A question sent before processing any file raises an error.
- The quality of retrieval and answers has not been evaluated.

## Authorship

The application code is the work of Alejandro AO. `app.py`, `htmlTemplates.py` and the diagram are identical to the original repository, and `requirements.txt` only omits its commented optional packages. This copy adds the present documentation.

The original README states that the project is released under the MIT Licence. This repository does not add a licence of its own.
