# Scribe Assistant

**Scribe Assistant** is an advanced AI-powered writing and productivity assistant designed to help users with content creation, document management, and intelligent text processing. Built with cutting-edge language models and a modular architecture, Scribe Assistant combines the power of GPT-4, Groq, Ollama, and other LLMs to provide a comprehensive writing and research companion.

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## 📚 Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
  - [Main Configuration](#main-configuration)
  - [API Keys](#api-keys)
  - [Database Configuration](#database-configuration)
- [Usage](#usage)
  - [Basic Commands](#basic-commands)
  - [Module Commands](#module-commands)
- [Modules](#modules)
  - [Document Generator](#document-generator)
  - [Research Assistant](#research-assistant)
  - [Content Summarizer](#content-summarizer)
  - [Multi-modal Interactions](#multi-modal-interactions)
- [Extending Scribe Assistant](#extending-scribe-assistant)
  - [Adding Existing Extensions](#adding-existing-extensions)
  - [Developing New Extensions](#developing-new-extensions)
- [Advanced Features](#advanced-features)
  - [Natural Language Understanding](#natural-language-understanding)
  - [Real-time Content Analysis](#real-time-content-analysis)
  - [Task Automation](#task-automation)
- [Performance Optimization](#performance-optimization)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
  - [Code Style](#code-style)
  - [Testing](#testing)
- [Roadmap](#roadmap)
- [FAQ](#faq)
- [License](#license)
- [Contact](#contact)
- [Acknowledgements](#acknowledgements)

---

## ✨ Features

Scribe Assistant offers a comprehensive suite of features for modern content creation:

- **🤖 AI-Powered Writing**: Leverage GPT-4, Groq, and Ollama for intelligent content generation
- **📄 Document Generator**: Create professional documents, reports, and presentations automatically
- **🔍 Intelligent Research**: Context-aware information retrieval and citation management
- **✍️ Content Summarizer**: Condense long documents while preserving key information
- **🎨 Multi-modal Interactions**: Support for text, speech, and image-based inputs
- **🔌 Extensible Architecture**: Easily add new modules or customize existing ones
- **🧠 Advanced NLP**: Sophisticated natural language processing and understanding
- **📊 Real-time Analysis**: Analyze and visualize content metrics and patterns
- **🎙️ Voice Recognition**: Seamless voice-to-text and text-to-speech capabilities
- **🌐 Cross-platform**: Runs on Windows, macOS, and Linux
- **🔗 API Integration**: Connect with third-party services and tools
- **💾 Persistent Storage**: PostgreSQL database for conversation history and documents

---

## 🚀 Installation

### Prerequisites

Ensure you have **Python 3.8 or higher** installed:

```bash
python --version
```

### Step-by-Step Installation

1. **Clone the repository:**

```bash
git clone https://github.com/screensho177/scribe-assistant.git
cd scribe-assistant
```

2. **Create and activate a virtual environment:**

**On Linux/macOS:**
```bash
python -m venv venv
source venv/bin/activate
```

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

3. **Install dependencies:**

```bash
pip install -r requirements.txt
```

4. **Configure settings:**

Set up your configuration files as described in the [Configuration](#configuration) section below.

5. **(Optional) Install additional features:**

For extended functionality, install extra dependencies:

```bash
pip install -r requirements-extra.txt
```

---

## ⚙️ Configuration

### Main Configuration

The core configuration file is `config.json`, located in the `config` directory. Customize it based on your requirements.

**Example `config.json` structure:**

```json
{
    "OCR_LINK": "http://your-ocr-service.com/api",
    "GROQ_API": "YOUR_GROQ_API_KEY",
    "DEFAULT_MODEL": "gpt-4",
    "VOICE_ENABLED": true
}
```

Update the values according to your setup:
- `OCR_LINK`: Your OCR service endpoint
- `GROQ_API`: Your Groq API key
- `DEFAULT_MODEL`: Preferred LLM model
- `VOICE_ENABLED`: Enable/disable voice features

### API Keys

Scribe Assistant supports multiple AI providers. You'll need API keys for the services you want to use:

- **OpenAI**: Sign up at https://platform.openai.com
- **Groq**: Get your key at https://console.groq.com
- **Anthropic**: Register at https://console.anthropic.com

**Setting up API keys:**

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
```

Or add them directly to `config.json`:

```json
{
    "API_KEYS": {
        "OPENAI": "your_openai_api_key",
        "GROQ": "your_groq_api_key",
        "ANTHROPIC": "your_anthropic_api_key"
    }
}
```

### Database Configuration

Scribe Assistant uses **PostgreSQL** to store conversation history and documents persistently.

#### PostgreSQL Setup

1. **Install PostgreSQL:**

Make sure PostgreSQL is installed and running on your system.

2. **Create a database:**

```bash
createdb scribe_assistant
```

3. **Set up credentials:**

Default credentials:
- **Username:** `admin`
- **Password:** `admin`
- **Database:** `scribe_assistant`

4. **Configure database connection:**

Update the database parameters in `backend/modules/database.py` or set environment variables:

```env
DB_NAME=scribe_assistant
DB_USER=admin
DB_PASSWORD=admin
DB_HOST=localhost
DB_PORT=5432
```

---

## 🎯 Usage

Once installed and configured, start Scribe Assistant:

```bash
python scribe.py
```

### Basic Commands

Here are some basic commands to get started:

- **Generate Content**: `Write an article about [topic]`
- **Summarize**: `Summarize this document: [text or file path]`
- **Research**: `Research information about [query]`
- **Create Document**: `Create a report on [subject]`
- **Voice Input**: `Enable voice input` or `Disable voice input`

### Module Commands

Each module has specialized commands:

#### Document Generator
```
Create a business proposal for [project]
Generate a resume for [job position]
Write a technical documentation for [feature]
```

#### Research Assistant
```
Find sources about [topic]
Get recent papers on [subject]
Summarize findings on [query]
```

#### Content Summarizer
```
Summarize this article: [URL]
Condense this document: [file path]
Extract key points from [text]
```

---

## 🧩 Modules

### Document Generator

Automatically creates professional documents based on natural language prompts.

**Key Features:**
- Multiple document formats (reports, proposals, presentations)
- Customizable templates and styles
- Automatic formatting and structure
- Citation management

**Usage:**
```python
from modules.document_generator import generate_document

doc = generate_document(
    prompt="Create a quarterly sales report",
    format="pdf",
    template="corporate"
)
```

### Research Assistant

Intelligent research tool with context-aware information retrieval.

**Key Features:**
- Semantic search across multiple sources
- Automatic citation generation
- Source credibility assessment
- Knowledge graph integration

**Configuration:**
```json
{
    "RESEARCH": {
        "MAX_SOURCES": 10,
        "SEARCH_DEPTH": "comprehensive",
        "CITATION_STYLE": "APA"
    }
}
```

### Content Summarizer

Condenses long-form content while preserving essential information.

**Key Features:**
- Extractive and abstractive summarization
- Customizable summary length
- Key point extraction
- Multi-document summarization

**Usage:**
```
Summarize this 10-page document to 500 words
Extract 5 key points from this article
Create an executive summary
```

### Multi-modal Interactions

Support for diverse input and output formats:

- **Text**: Traditional text-based queries
- **Voice**: Speech-to-text and text-to-speech
- **Images**: OCR and image analysis
- **Files**: Process PDFs, DOCX, TXT files

Configure modalities in `config.json`:
```json
{
    "MODALITIES": {
        "voice": true,
        "ocr": true,
        "file_processing": true
    }
}
```

---

## 🔧 Extending Scribe Assistant

### Adding Existing Extensions

1. Navigate to the `extensions` directory
2. Clone the extension repository:
   ```bash
   git clone [extension-repo-url]
   ```
3. Install extension dependencies:
   ```bash
   pip install -r extensions/[extension-name]/requirements.txt
   ```
4. Register the extension in `config.json`:
   ```json
   {
       "EXTENSIONS": [
           "extension-name"
       ]
   }
   ```

### Developing New Extensions

Create your own extension:

1. **Create extension directory:**
   ```bash
   mkdir extensions/my_extension
   ```

2. **Create `__init__.py`:**
   ```python
   class MyExtension:
       def __init__(self, config):
           self.config = config
       
       def process(self, input_data):
           # Your extension logic
           return result
   ```

3. **Add to configuration:**
   ```json
   {
       "EXTENSIONS": [
           "my_extension"
       ]
   }
   ```

4. **Document your extension:**
   Create a `README.md` in your extension directory

For detailed guidance, see the [Extensions Developer Guide](docs/EXTENSIONS.md).

---

## 🚀 Advanced Features

### Natural Language Understanding

Scribe Assistant uses advanced NLU to interpret complex queries:

- Intent classification
- Entity extraction
- Context management
- Sentiment analysis

**Powered by:**
- GPT-4 for complex reasoning
- Fine-tuned BERT models for classification
- Custom NLP pipelines for domain-specific tasks

### Real-time Content Analysis

Analyze content as you write:

- Grammar and style checking
- Readability scoring
- Tone analysis
- Plagiarism detection

**Visualization:**
```python
from modules.analysis import ContentAnalyzer

analyzer = ContentAnalyzer()
metrics = analyzer.analyze_text(document)
analyzer.visualize_metrics(metrics)
```

### Task Automation

Automate repetitive writing tasks:

- Scheduled content generation
- Template-based document creation
- Batch processing
- Workflow integration

**Example automation:**
```json
{
    "AUTOMATION": {
        "daily_summary": {
            "enabled": true,
            "time": "09:00",
            "template": "daily_brief"
        }
    }
}
```

---

## ⚡ Performance Optimization

Improve Scribe Assistant's performance:

1. **GPU Acceleration:**
   ```json
   {
       "USE_GPU": true,
       "GPU_DEVICE": 0
   }
   ```

2. **Caching:**
   ```json
   {
       "CACHE": {
           "enabled": true,
           "ttl": 3600
       }
   }
   ```

3. **Rate Limiting:**
   ```json
   {
       "API_RATE_LIMIT": {
           "requests_per_minute": 60
       }
   }
   ```

4. **Model Selection:**
   - Use `llama-3.1-8b-instant` for faster responses
   - Use `gpt-4` for highest quality
   - Use Ollama for local, unlimited processing

---

## 🔒 Security Considerations

Protect your Scribe Assistant installation:

### Best Practices

1. **Secure API Keys:**
   - Store in environment variables
   - Never commit to version control
   - Rotate keys regularly

2. **Enable SSL:**
   ```json
   {
       "SSL": {
           "enabled": true,
           "cert_path": "/path/to/cert.pem"
       }
   }
   ```

3. **Authentication:**
   ```json
   {
       "AUTH": {
           "enabled": true,
           "method": "token"
       }
   }
   ```

4. **Data Encryption:**
   - Encrypt sensitive documents in database
   - Use HTTPS for all external API calls

---

## 🐛 Troubleshooting

### Common Issues

#### API Connection Errors
**Problem:** Failed to connect to API  
**Solution:** 
- Check API key validity
- Verify internet connection
- Confirm API endpoint in config

#### Database Connection Failed
**Problem:** Cannot connect to PostgreSQL  
**Solution:**
- Ensure PostgreSQL is running
- Verify credentials in config
- Check database exists

#### Import Errors
**Problem:** Module not found  
**Solution:**
```bash
pip install -r requirements.txt
pip install -r requirements-extra.txt
```

#### Slow Performance
**Problem:** Responses are taking too long  
**Solution:**
- Switch to faster model (e.g., `groq/llama-3.1-8b-instant`)
- Enable caching
- Use local Ollama for unlimited processing

For more issues, see the [Troubleshooting Guide](docs/TROUBLESHOOTING.md).

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### Code Style

- Follow **PEP 8** guidelines for Python code
- Use descriptive variable and function names
- Add docstrings to all functions and classes
- Lint your code before committing:
  ```bash
  pylint scribe.py
  ```

### Testing

Run tests using **pytest**:

```bash
pytest tests/
```

Include unit tests for any new modules or features.

### Pull Request Process

1. Fork the repository
2. Create a feature branch:
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. Commit your changes:
   ```bash
   git commit -m 'Add amazing feature'
   ```
4. Push to the branch:
   ```bash
   git push origin feature/amazing-feature
   ```
5. Open a Pull Request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## 🗺️ Roadmap

Future plans for Scribe Assistant:

- [ ] **Mobile App Integration** - iOS and Android apps
- [ ] **Enhanced Multi-modal** - Video processing and generation
- [ ] **Additional LLMs** - Support for more AI providers
- [ ] **Real-time Collaboration** - Multi-user document editing
- [ ] **Advanced Analytics** - Content performance tracking
- [ ] **Plugin Marketplace** - Community extensions repository
- [ ] **Cloud Sync** - Cross-device document synchronization
- [ ] **Offline Mode** - Full functionality without internet
- [ ] **Custom Model Fine-tuning** - Domain-specific model training

---

## ❓ FAQ

**Q: Can I use Scribe Assistant offline?**  
A: Yes! Use Ollama for local AI processing. Some features requiring external APIs will need internet.

**Q: Which AI model should I use?**  
A: 
- For speed: `groq/llama-3.1-8b-instant`
- For quality: `gpt-4` or `claude-3-opus`
- For privacy/cost: Ollama with `llama2` or `mistral`

**Q: How much does it cost?**  
A: Scribe Assistant is free and open-source. You only pay for AI API usage (OpenAI, Groq, etc.). Use Ollama for completely free operation.

**Q: Can I use my own AI models?**  
A: Yes! Ollama supports custom models, and you can add support for other providers via extensions.

**Q: Is my data secure?**  
A: When using Ollama, all processing happens locally. For cloud APIs, data is sent to respective providers. Always review their privacy policies.

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 screensho177

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 📧 Contact

**Maintainer:** screensho177  
**Email:** manjuj276@gmail.com  
**GitHub:** [@screensho177](https://github.com/screensho177)

- **Report Bugs:** [GitHub Issues](https://github.com/screensho177/scribe-assistant/issues)
- **Feature Requests:** [Discussions](https://github.com/screensho177/scribe-assistant/discussions)
- **Pull Requests:** [Contributing Guidelines](CONTRIBUTING.md)

---

## 🙏 Acknowledgements

Special thanks to:

- **OpenAI** - For GPT models and API
- **Groq** - For ultra-fast inference
- **Anthropic** - For Claude models
- **Ollama** - For local LLM deployment
- **PostgreSQL** - For robust database solutions
- **Python Community** - For amazing libraries and tools

And all contributors who helped build and improve Scribe Assistant!

---

**Built with ❤️ by screensho177**

**⭐ If you find Scribe Assistant useful, please give it a star on GitHub!**