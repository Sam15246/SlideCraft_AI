# 🪄 SlideCraft AI: AI-Powered Presentation Generator

**Transform your raw text into beautifully styled PowerPoint presentations in seconds.**

SlideCraft AI is a smart web application that takes your notes, markdown, or any long-form text and automatically converts it into a professional PowerPoint deck. By leveraging your own PowerPoint template and the power of large language models (LLMs), it intelligently structures content and applies your unique branding, saving you hours of manual work.

---

## ✨ Core Features

*   📝 **Flexible Input**: Accepts raw text, markdown, or detailed prose.
*   🎯 **Custom Guidance**: Steer the AI with simple instructions like “create a sales pitch” or “summarize for a technical audience.”
*   🔑 **Use Your Own API Key**: Integrates with major LLM providers like OpenAI, Anthropic, and Gemini. Your keys are used for on-the-fly processing and are never stored.
*   🎨 **Template-Driven Styling**: Upload any `.pptx` or `.potx` file to have the AI adopt its colors, fonts, and layouts.
*   🖼️ **Intelligent Image Reuse**: Automatically incorporates images from your template into the generated slides.
*   📥 **Instant Download**: Generates and delivers a ready-to-use `.pptx` file directly in your browser.
*   🧠 **Smart Content Structuring**: The AI analyzes your text to determine the optimal number of slides and how to best split the content.
*   🔒 **Privacy-Focused**: All user-provided text, API keys, and files are processed in memory and never logged.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/slidecraft-ai.git
cd slidecraft-ai
```

### 2. Install Dependencies

```bash
# Install the required Python packages
pip install -r requirements.txt
```

### 3. Run the Application Locally

```bash
uvicorn app:app --reload
```

Navigate to `http://localhost:8000` in your web browser to start using the app.

### 4. Deploy to the Cloud

This application is ready for deployment on platforms like Vercel, Railway, or Heroku. Simply connect your Git repository and follow their deployment instructions.

---

## 🖥️ How to Use

1.  Paste your content into the text area.
2.  (Optional) Provide a one-line instruction to guide the AI.
3.  Select your LLM provider and paste in your API key.
4.  (Optional) Upload your company's `.pptx` or `.potx` template for custom styling.
5.  Click **Generate .pptx** and download your new presentation!

---

## 🛠️ Technical Architecture

*   **Frontend**:
    *   A responsive, single-page interface built with **HTML, CSS, and vanilla JavaScript**.
    *   Manages user inputs, file uploads, and client-side state (like generation history).
    *   Provides real-time feedback through status messages and notifications.

*   **Backend (FastAPI)**:
    *   A robust Python server that orchestrates the presentation generation.
    *   Interfaces with the selected LLM to structure the user's text into a slide plan.
    *   Uses the `python-pptx` library to build the `.pptx` file, applying styles and content as directed by the AI.

---

## 🌟 Potential Enhancements

*   **Automated Speaker Notes**: Use the LLM to generate speaker notes for each slide.
*   **Guidance Templates**: Offer pre-defined templates for common use cases like "business review" or "academic lecture."
*   **Live Slide Preview**: Show a preview of the generated slides before the user downloads the file.
*   **Robust Error Handling**: Implement more sophisticated API retry logic and user-facing error messages.

---

## 📄 License

This project is released under the MIT License. Feel free to use, modify, and distribute it.

