
# Insight Bridge🌉

*A smart bridge between raw text and clear understanding*

---

## Quick Overview🔍 

**Insight Bridge** is a Python-based NLP tool that automatically identifies the type of user input text and then performs the most suitable action — either **text summarization** or **grammar correction**.

The system classifies the input as **Blog, News, Survey, or General text** and:

* generates a short summary for blogs and news, and
* corrects grammar for survey and general content.

This project demonstrates how multiple NLP libraries can be integrated into one simple and intelligent workflow.

---

## About Insight Bridge✨

Insight Bridge is a small but practical Python project that helps us understand text automatically.
Instead of asking the user what they want to do, the tool first **understands the content** and then decides whether the text should be summarized or grammar-checked.

In simple words:

> **One input → automatic understanding → correct processing → useful output.**

The goal of Insight Bridge is to build a clear bridge between unstructured text and meaningful insight.

---

##  Why the name *Insight Bridge*❔

Because this tool connects:

* raw and unstructured text
  to
* clear, readable and meaningful information.

It literally builds a bridge between text and understanding.

---

## Features🚀

* Automatic content classification
* Blog and News summarization (LSA based)
* Grammar correction for survey and general text
* Simple command-line interaction
* Lightweight and easy to extend

---

## Technologies and libraries used🔧

* Python
* NLP Toolkit (NLTK)
* Sumy (LSA summarizer)
* language-tool-python
* langdetect
* OpenJDK 17 (required for LanguageTool)

---

## Installation and setup⚙️

Install Java (required for grammar checking):

```bash
!apt-get install openjdk-17-jdk -y
```

Set the Java path:

```python
import os
os.environ["JAVA_HOME"] = "/usr/lib/jvm/java-17-openjdk-amd64"
```

Install the required Python libraries:

```bash
!pip install sumy nltk langdetect language-tool-python
```

Download tokenizer data for NLTK:

```python
import nltk
nltk.download('punkt', download_dir='/usr/local/nltk_data')
nltk.data.path.append('/usr/local/nltk_data')
```

---

##  How to run the project▶️

After running the script, you will be asked:

```
Enter your content here:
```

Paste any text such as a blog, article, feedback, report, or short response.

The system will automatically:

1. detect the content type
2. decide the suitable operation
3. display the output (summary or corrected text)

---

## Working flow of Insight Bridge🔄

```
User Input
     ↓
Content Classification
     ↓
Decision Engine
     ↓
Summary OR Grammar Correction
     ↓
Final Output
```

---

## Main components of the code🧩

### classify_content(text)

This function checks the input text and classifies it into:

* Survey
* News
* Blog
* General

It uses simple keyword rules and also considers the length of the text to identify blog-type content.

---

### summarize_text(text)

This function:

* parses the text using PlaintextParser
* tokenizes sentences using the English tokenizer
* applies LSA summarization
* returns the most important three sentences

---

### correct_text(text)

This function:

* checks grammar and style using LanguageTool
* produces a corrected version of the text
* also returns the list of detected issues

---

## Output behaviour📌

| Detected content type | Action performed   |
| --------------------- | ------------------ |
| Blog                  | Summary            |
| News                  | Summary            |
| Survey                | Grammar correction |
| General               | Grammar correction |

---

## Example🧪

Input:

```
I had a very good experience in the workshop and i learned many thing about ai.
```

Detected type: General
Output: Corrected sentence with grammar improvements.

---

## Why this project is useful❔

Insight Bridge can be used for:

* quickly understanding long articles
* summarising blogs and news reports
* cleaning survey and feedback responses
* learning and experimenting with NLP libraries
* academic and mini-project demonstrations

---

## Important notes⚠️

* The content classification is rule-based and not machine-learning based.
* Summarization quality depends on the structure and clarity of the input text.
* Grammar checking requires Java to be properly installed and configured.

---

## Future scope🌱

* Machine-learning based content classification
* User-controlled summary length
* Multi-language support
* Simple web or GUI interface
* Exporting results to files

---

## Final note✅

**Insight Bridge** is a simple yet meaningful NLP project that shows how text understanding, classification, summarization and grammar correction can be combined into a single intelligent pipeline.

The main idea behind this project is:

> *Let the system understand the text first — and then decide what to do with it.*
