<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rounded&color=0:4facfe,100:00f2fe&height=170&section=header&text=Automated%20Blog%20Generator&fontSize=42&fontColor=ffffff&fontAlignY=42&desc=Topic%20in%20%E2%86%92%20polished%20blog%20post%20out%20%E2%9C%8D%EF%B8%8F&descAlignY=68&descSize=18&animation=fadeIn" width="100%" alt="Automated Blog Generator" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2600&pause=800&color=2575FC&center=true&vCenter=true&width=620&lines=Type+a+topic.+Get+a+full+blog+post.;Powered+by+Llama+3.3+70B+on+Groq+%E2%9A%A1;Export+to+PDF+or+Word+in+one+click+%F0%9F%93%84" alt="Typing SVG" />

<p>
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-0.110-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Groq-Llama_3.3_70B-F55036?style=for-the-badge&logo=meta&logoColor=white" />
  <img src="https://img.shields.io/badge/Jinja2-Templates-B41717?style=for-the-badge&logo=jinja&logoColor=white" />
</p>
<p>
  <img src="https://img.shields.io/badge/license-MIT-2575fc?style=flat-square" />
  <img src="https://img.shields.io/badge/export-PDF_%7C_Word-00b4d8?style=flat-square" />
  <img src="https://img.shields.io/badge/theme-light_%2F_dark-334155?style=flat-square" />
  <img src="https://img.shields.io/github/last-commit/niralfirke26/Automated-Blog-Generator?style=flat-square&color=4facfe" />
</p>

[**Demo**](#-demo) · [**Features**](#-features) · [**How it works**](#%EF%B8%8F-how-it-works) · [**Quick start**](#-quick-start) · [**API**](#-api-endpoints) · [**Roadmap**](#%EF%B8%8F-roadmap)

</div>

---

## 💡 About

Writing a good blog post takes time: research, structure, headings, clean paragraphs. **Automated Blog Generator** does the first draft for you. Enter a topic or prompt in a simple web page and get back a **detailed, well-structured, formal blog post** in seconds, ready to edit, export and publish.

It runs **Llama 3.3 70B** through the **Groq API**, which is known for very fast responses, behind a lightweight **FastAPI** backend.

---

## 🎬 Demo

<div align="center">

<img src="https://github.com/user-attachments/assets/2eaefa66-3aa5-45d5-bf40-e1f909930313" width="85%" alt="Blog generator home page" />

<details>
<summary><b>🖼️ Click to see a generated blog post</b></summary>
<br/>
<img src="https://github.com/user-attachments/assets/6fe4270c-e0c5-47e8-8cf7-1fccb19fecde" width="85%" alt="Generated blog output" />
</details>

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### ✍️ Any topic, any prompt
Type a short topic ("Benefits of morning walks") or a detailed brief. The model follows it.

### 🧠 Professional writing style
A tuned system prompt asks for **formal language, headings and paragraphs**, with no dialogue or script format.

### ⚡ Fast generation
Groq's inference engine returns a full post in seconds.

</td>
<td width="50%" valign="top">

### 📄 One-click export
Download the post as **PDF** (html2pdf.js) or as a **Word document**, with consistent fonts and formatting.

### 🌗 Light / dark mode
A theme toggle with your choice remembered across visits.

### 🛟 Friendly errors
Clear error page and detailed terminal logs if the API key or network fails.

</td>
</tr>
</table>

---

## ⚙️ How it works

```mermaid
flowchart LR
    A([🧑 User enters topic]) --> B[📝 HTML form<br/>POST /]
    B --> C[⚙️ FastAPI<br/>main.py]
    C --> D[🧩 System prompt +<br/>user prompt]
    D --> E[[⚡ Groq API<br/>llama-3.3-70b-versatile]]
    E --> F[📰 Blog text]
    F --> G[🎨 Jinja2 renders<br/>index.html]
    G --> H([📄 Read · Export PDF · Export Word])
```

<details>
<summary><b>🔍 Click to see the request step by step</b></summary>

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant UI as Web page
    participant API as FastAPI
    participant G as Groq (Llama 3.3 70B)
    U->>UI: Types a topic, clicks "Generate Blog"
    UI->>API: POST / (prompt)
    API->>G: system prompt + user prompt<br/>max_tokens 800 · temperature 0.7
    alt success
        G-->>API: blog post text
        API-->>UI: index.html with the post
        UI-->>U: Shows post + Export buttons
    else API error
        API-->>UI: error.html with the message
    end
```

</details>

<details>
<summary><b>🧩 Click to see the generation settings</b></summary>

| Setting | Value | Why |
|---|---|---|
| Model | `llama-3.3-70b-versatile` | Strong long-form writing quality |
| `max_tokens` | `800` | Roughly a 500–600 word post |
| `temperature` | `0.7` | Creative but still focused |
| `top_p` | `1` | Full vocabulary sampling |
| System prompt | *"You are a professional blog writer…"* | Forces structure, headings and formal tone |

All of these live in `main.py` and are easy to change.

</details>

---

## 🧰 Tech stack

| Layer | Tools |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| AI | Groq API, Llama 3.3 70B |
| Frontend | HTML5, CSS3 (light/dark theme), JavaScript, Jinja2 |
| Export | html2pdf.js (PDF), HTML-to-Word download |
| Config | python-dotenv |

---

## 🚀 Quick start

> [!TIP]
> You only need Python and a free Groq API key. The whole setup takes about 3 minutes.

<details open>
<summary><b>1️⃣ Clone the repo</b></summary>

```bash
git clone https://github.com/niralfirke26/Automated-Blog-Generator.git
cd Automated-Blog-Generator
```

</details>

<details open>
<summary><b>2️⃣ Create a virtual environment and install</b></summary>

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

</details>

<details open>
<summary><b>3️⃣ Add your Groq API key</b></summary>

Get a free key at **[console.groq.com/keys](https://console.groq.com/keys)**, then:

```bash
# Windows
copy .env.example .env
# macOS / Linux
cp .env.example .env
```

Open `.env` and paste your key:

```env
GROQ_API_KEY=your-groq-api-key-here
```

</details>

<details open>
<summary><b>4️⃣ Run</b></summary>

```bash
uvicorn main:app --reload
```

Open **http://127.0.0.1:8000**, type a topic and click **Generate Blog**. 🎉

</details>

> [!CAUTION]
> Never commit your real `.env` file. It is listed in `.gitignore`.

---

## 🔌 API endpoints

| Endpoint | Method | Body | Returns |
|---|---|---|---|
| `/` | `GET` | none | Main page with the prompt form |
| `/` | `POST` | form field `prompt` | Page with the generated blog post (or the error page) |

---

## 🗂️ Project structure

```text
Automated-Blog-Generator/
├── main.py                  # FastAPI app: routes + Groq call
├── app/
│   ├── templates/
│   │   ├── index.html       # Form, result, theme toggle, PDF/Word export
│   │   └── error.html       # Error page
│   └── static/
│       ├── style.css        # Light & dark themes
│       └── background.png   # Dark-mode background
├── requirements.txt
├── .env.example             # Copy to .env and add your key
└── LICENSE                  # MIT
```

---

## 🛠️ Troubleshooting

<details>
<summary><b>❌ "Could not initialize Groq client" on startup</b></summary>
<br/>
The app can't find your key. Check that a file named exactly <code>.env</code> is in the project folder (next to <code>main.py</code>) and contains <code>GROQ_API_KEY=...</code> with no spaces or quotes.
</details>

<details>
<summary><b>❌ "Form data requires python-multipart"</b></summary>
<br/>
Run <code>pip install python-multipart</code>. FastAPI needs it to read the form. It is included in <code>requirements.txt</code>.
</details>

<details>
<summary><b>❌ Blog not generated / error page appears</b></summary>
<br/>
Usually an invalid or expired API key, a Groq rate limit, or no internet connection. The terminal shows the exact error message.
</details>

<details>
<summary><b>❌ Page loads without styles</b></summary>
<br/>
Start the server from the project folder (where <code>main.py</code> is) so the <code>app/static</code> path is found.
</details>

---

## 🗺️ Roadmap

- [x] Blog generation with Llama 3.3 70B on Groq
- [x] Light / dark mode
- [x] Export as PDF and Word
- [ ] Render Markdown output (headings, lists, bold) as formatted HTML
- [ ] Tone and length options (casual, technical, short, long-form)
- [ ] Multi-language generation
- [ ] Saved drafts and a history panel
- [ ] SEO helpers: title ideas, meta description, keywords

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit: `git commit -m "Add your feature"`
4. Push: `git push origin feature/your-feature`
5. Open a pull request

---

## 📜 License

Released under the [MIT License](LICENSE).

<div align="center">
<br/>

Made with ❤️ by **[Niral Firke](https://github.com/niralfirke26)**

⭐ **If this project helped you, give it a star!** ⭐

</div>
