# KIT College Enquiry Chatbot

A hybrid chatbot (rule-based AI + machine learning) that answers common questions about **Kalaignar Karunanidhi Institute of Technology (KIT), Coimbatore**: courses, seats, admission, fees, hostel, placement and more. Built in Python for Google Colab.

## How it works

```
Question
   |
   v
1. Rule-based  : keyword match (handles spelling mistakes)  --> answer
   | no keyword
   v
2. ML model    : TF-IDF + Logistic Regression guesses the topic --> answer
   | not sure / not about the college
   v
3. "Sorry, I don't know that"
```

- **Rule-based part:** `re` extracts words, `difflib.get_close_matches` matches them with keywords, so `hostal` still finds `hostel`.
- **ML part:** `scikit-learn` trains a small classifier on example questions at start-up (no dataset download). It understands rephrased questions like *"where can i live"*.
- **Safety:** a set of non-college questions teaches the model to refuse unrelated questions, and a confidence limit avoids wrong answers.

## Topics covered

Courses, PG, seats, admission, TNEA code, fees, hostel, transport, placement, lateral entry, scholarship, timings, library, facilities, contact.

## Run on Google Colab

1. Open [colab.research.google.com](https://colab.research.google.com) and create a new notebook.
2. Paste the full content of `kit_chatbot_final.py` into a cell.
3. Run the cell and type your questions. Type `bye` to exit.

scikit-learn is already available in Colab.

## Run on your computer

```bash
pip install -r requirements.txt
python kit_chatbot_final.py
```

## Example

```
Bot: Welcome to KIT! Type 'bye' to exit.
You: hostal fees
Bot: KIT has a Smart Hostel: modern, clean and secure.
For fee details, call 99655 90056.
You: where can i live
Bot: KIT has a Smart Hostel: modern, clean and secure.
You: who will win the world cup
Bot: Sorry, I don't know that. Try: courses, seats, admission, fees, hostel, placement.
```

## Project files

| File | Description |
|---|---|
| `kit_chatbot_final.py` | Main chatbot (rule-based + ML) |
| `kit_chatbot_pretrained.py` | Optional version using a pre-trained model (`sentence-transformers`, needs internet for the first download) |
| `requirements.txt` | Python libraries |
| `KIT_Chatbot_Project_Report.pdf` | Project report |

## Data

Collected manually from the college website ([home](https://kitcbe.com/) and [admission](https://kitcbe.com/online-admission) pages). Timings, fees and bus routes were not found on those pages, so the bot gives the college phone numbers. Please check details with the college before relying on them.

## Add a new topic

Add one block inside the `topics` dictionary:

```python
"library": {
    "keywords": ["library", "books"],
    "answer": "KIT has a resource-rich library and an E-Library.",
    "examples": ["can i borrow books", "is there a reading room"]},
```

## Limitations

- Answers only the stored topics, in English.
- Small training data (4 examples per topic), so the ML part can make mistakes.
- Data is typed by hand and must be updated manually.

## Future scope

More training examples, a pre-trained language model, Tamil support, a web or mobile interface, voice input.

## Author

Kalaiyarasu, B.Tech AI & Data Science (First Year), KIT, Coimbatore.
