# **Modular LaTeX Resume Builder**

A React-based Single Page Application (SPA) designed to modularize monolithic LaTeX resumes. This tool allows users to import their existing Overleaf/LaTeX code, break it down into reusable "blocks" (snippets), and drag-and-drop them to create tailored resumes for specific job applications.

## **🚀 Key Features**

* **LaTeX Ingestion Engine:** Paste your full .tex file; the app automatically extracts the preamble (global settings) and splits the body into distinct sections (Experience, Education, Projects) using Regex parsing.  
* **Drag-and-Drop Builder:** Intuitively organize your resume sections. Reorder your experience or swap projects based on the job description.  
* **Local Persistence:** Never lose your progress. The app uses localStorage to auto-save your snippet library and active draft layout instantly.  
* **Live Code Generation:** See the raw LaTeX code update in real-time as you manipulate the visual blocks.  
* **One-Click Export:** Download a .tex file ready to be uploaded back to Overleaf or compiled locally.

## **🛠️ Tech Stack**

* **Framework:** React (Vite)  
* **Styling:** Tailwind CSS  
* **Icons:** Lucide-React  
* **State Management:** React useState / LocalStorage  
* **Parsing:** Custom Regex-based LaTeX tokenizer

## **📦 Installation & Setup**

1. **Clone the repository**  
   git clone \[https://github.com/yourusername/latex-resume-builder.git\](https://github.com/yourusername/latex-resume-builder.git)  
   cd latex-resume-builder

2. **Install dependencies**  
   npm install

   *Note: Ensure you have Node.js installed.*  
3. **Run the development server**  
   npm run dev

4. Open in Browser  
   Navigate to http://localhost:5173 (or the port shown in your terminal).

## **📖 How to Use**

### **1\. Import Your Master Resume**

1. Open your existing resume in **Overleaf**.  
2. Copy the entire content of your main .tex file.  
3. In the app, click the **Import** button in the left panel.  
4. Paste the code and click **Parse & Import**.  
   * *The app will automatically detect your Preamble (packages/settings) and separate your \\section{...} blocks.*

### **2\. Build a Tailored Draft**

1. Your imported sections will appear in the **Snippet Library** (Left Panel).  
2. Click the **(+)** button on any snippet to add it to your **Active Canvas** (Right Panel).  
3. Use the **Up/Down arrows** to reorder sections (e.g., move "Education" below "Experience").  
4. Remove irrelevant sections (e.g., "Old Internship") using the trash icon.

### **3\. Edit Global Settings**

1. If you need to change fonts or packages, edit the **Global Settings (Preamble)** box at the top of the canvas.  
2. This changes the headers for the final export without altering your content blocks.

### **4\. Export**

1. Click **Export .tex** in the top right.  
2. Upload the downloaded file to Overleaf to generate your PDF.

## **🏗️ Project Structure**

src/  
├── components/  
│   └── ResumeBuilder.jsx  \# Main application logic  
├── App.jsx                \# Entry point  
└── main.jsx               \# React DOM rendering

## **🧩 Data Structure**

The app manages data using the following JSON structure in LocalStorage:

**Snippet:**

{  
  "id": "unique-id",  
  "type": "experience",  
  "title": "Senior Developer Role",  
  "content": "\\\\section{Experience}...",  
  "tags": \["react", "leadership"\]  
}

## **⚠️ Limitations (MVP)**

* **Parsing Logic:** The current parser splits primarily by \\section{} tags. Complex nested structures or heavily customized commands might require manual adjustment in the library after importing.  
* **Compiler:** The app does not compile PDF files directly (as that requires a heavy TeX engine); it generates the source code for you to compile elsewhere.

## **🤝 Contributing**

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## **📄 License**

[MIT](https://choosealicense.com/licenses/mit/)
