# Bye JSON 👋

A collection of Python utilities for extracting and transforming text from JSON data. Perfect for cleaning up LLM outputs, processing structured data, or converting JSON-formatted content into human-readable documents.

## 🛠️ Scripts

### `json_text_extractor.py`
Extract all text content from JSON files, stripping away structural elements.

```bash
python json_text_extractor.py input.json
```

**Example:**
```json
{"name": "John", "skills": ["Python", "Go"]}
```
→ `name John skills Python Go`

---

### `json_cleaner.py`
Interactive plugin that cleans JSON on-the-fly within a chat session.

```bash
python json_cleaner.py
> >> clean json {"key": "value", "items": [1, 2, 3]}
[Cleaned JSON]
key value items 1 2 3
```

---

### `json_to_cover_letter.py`
Convert structured JSON job application data into formatted cover letters.

```bash
python json_to_cover_letter.py application.json --name "Your Name" --output letter.txt
```

**Arguments:**
| Flag | Description | Default |
|------|-------------|---------|
| `input` | Input JSON or text file | Required |
| `-o, --output` | Output file path | stdout |
| `-n, --name` | Applicant name | `[Your Name]` |

## 📦 Installation

No external dependencies required—just Python 3.6+.

```bash
git clone https://github.com/YOUR_USERNAME/bye-json.git
cd bye-json
```

## 🚀 Quick Start

```bash
# Extract text from JSON
python json_text_extractor.py data.json > extracted.txt

# Generate a cover letter
python json_to_cover_letter.py job_response.json -n "Cameron Brooks" -o cover_letter.txt
```

## 📄 License

[MIT](LICENSE) © Cameron Brooks

## 🤝 Contributing

Pull requests welcome! Feel free to open an issue for bugs or feature requests.
