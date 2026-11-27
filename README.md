# CampusFill — Smart Campus Placement Autofill Extension

> Fill college placement forms & Google Forms in seconds — **100% locally stored on your device**, with optional AI fallback for unique HR/custom questions.

👉 **[Download Latest Extension ZIP (For Chrome & Edge)](https://github.com/Raj143verma/CampusFill/releases/latest)**

*(No coding, Node.js, or terminal needed! Just download, unzip, and load into Chrome or Edge in 2 minutes.)*

---

## Quick Install Guide (Step-by-Step)

### Step 1: Download & Unzip (Important!)

1. Open the **[Releases page](https://github.com/Raj143verma/CampusFill/releases/latest)** on GitHub.
2. Under **Assets**, click **`CampusFill-extension.zip`** to download it.
3. **Right-click** the downloaded `.zip` file → click **Extract All...** (Windows) / double-click to unzip (Mac).
4. Keep the extracted folder somewhere safe (for example, inside `Documents\CampusFill`) — **do not delete this folder** after installing, because Chrome/Edge reads the extension from here.

> **Important:** Open the extracted folder once to verify you see files like `manifest.json`, `popup.html`, and `options.html` directly inside it.

---

### Step 2: Install in Chrome or Microsoft Edge

#### In Google Chrome
1. Open a new tab, type `chrome://extensions` in the address bar, and press **Enter**.
2. Turn **ON** the **Developer mode** switch (top-right corner).
3. Click **Load unpacked** (top-left).
4. Select the **extracted `CampusFill-extension` folder** (the folder containing `manifest.json`).
5. Click the **Puzzle (Extensions) icon** in Chrome's top toolbar and **Pin** **CampusFill** so it's always easy to reach.

#### In Microsoft Edge
1. Open a new tab, type `edge://extensions` in the address bar, and press **Enter**.
2. Turn **ON** the **Developer mode** toggle (left sidebar).
3. Click **Load unpacked** near the top.
4. Select the **extracted `CampusFill-extension` folder** (the folder containing `manifest.json`).
5. Click the **Extensions (Puzzle) icon** on Edge's toolbar and click the **Eye / Show in toolbar** icon next to **CampusFill**.

---

### Step 3: Save Your Profile (One-Time Setup)

1. Click the **CampusFill** icon in your browser toolbar → click **Profile Manager**.
2. Fill in your details section by section:
   - **Personal Details:** Full Name, DOB, Gender, Nationality, Email (Personal + College), Phone, WhatsApp, Aadhaar (optional), LinkedIn/GitHub/Portfolio/LeetCode/HackerRank/CodeChef links.
   - **Addresses:** Current Address & Permanent Address (or tick *"Same as Current Address"*).
   - **Academic Details:** College Name, Institute City / Location, Institute State, University, Degree, Branch, Graduation Year, CGPA, UG / B.Tech Aggregate & Semester %, Active Backlogs, History of Backlogs, Gap Years, 10th, and 12th / Diploma / PG details.
   - **Skills, Projects & Internships:** Technical skills, top projects, internship entries (or fresher toggle).
   - **Family, Languages & Consent:** Father/Mother details, Monthly Family Income, Language Competencies (`Read / Write / Speak / Don't Know`), PAN India relocation, Service Agreement/Bond, Night Shifts, Laptop availability, Passport Yes/No availability, Preferred Locations/Roles, Declaration.
   - **Resume Management:** Upload PDFs for **Resume Without Photo** & **Resume With Photo**, plus Google Drive links if companies ask for URLs.
3. Click **Save Changes**.

---

### Step 4: Autofill Placement Forms Automatically

- **Auto Floating Popup:** Whenever you open a Google Form or campus placement registration portal, a compact **CampusFill card** automatically pops up in the top-right corner of the page.
- Click **`Autofill`** to fill matching text inputs, dropdowns, dates, radio buttons, and checkboxes in one click!
- **Google Forms "Add File":** Google Forms blocks websites from auto-attaching local PDFs automatically — CampusFill will remind you when you need to click *"Add File"* manually.
- **Full Toolbar Popup Anytime:** Press **`Alt + Shift + F`** (or click the CampusFill icon) to open the full view with **Needs Review**, **Quick Copy chips**, and **Undo Autofill**.
- **Safety Guarantee:** CampusFill **never clicks Submit automatically**, ignores Passwords / OTP / CAPTCHA / PAN / Salary fields, and saves everything locally in your browser.

---

### Step 5: Optional — Enable Free AI Fallback (For Unique / Custom Questions)

Want CampusFill to handle tricky dropdown wording or open-ended questions like *"Why should we hire you?"*?

1. Get your own free Google Gemini API key from **[Google AI Studio — API Keys](https://aistudio.google.com/apikey)** (Sign in → **Create API key** → Copy).
2. Open **CampusFill → Profile Manager → Preferences & Backup**.
3. Under **AI Fallback Assistant**:
   - Tick **Enable AI Assistant fallback**.
   - Keep **Google Gemini API** and model `gemini-2.5-flash`.
   - Paste your API key and click **Save & Test AI Connection**.
4. Now you can click **`Ask AI`** on any form (or enable *Auto-run AI right after scanning*).

> **Note:** Each student should create and use their own free API key — never share API keys with others. Sensitive IDs (Aadhaar, PAN, Password, OTP, Passport Number, Salary/CTC) are **never** sent to AI.

---

## How to Update CampusFill Later

1. Download the new **`CampusFill-extension.zip`** from **[Releases](https://github.com/Raj143verma/CampusFill/releases/latest)** and extract it into the same folder (replacing old files).
2. Open `chrome://extensions` (or `edge://extensions`) and click the **Reload (`↻`)** icon on CampusFill.
3. Your saved profile and resume stay safe!

---

## Troubleshooting

- **"Manifest file is missing or unreadable" when loading:** You likely tried loading the `.zip` file directly or an outer folder. Unzip first and select the folder that directly contains `manifest.json`.
- **0 fields detected on an open tab:** Refresh the form page (`Ctrl + R`) once after reloading/installing the extension.
- **Opening a saved `.html` file from your PC (`file://`):** Go to Extensions → CampusFill **Details** → turn ON **Allow access to file URLs**.
- **Want to disable the automatic corner popup?** Go to **Profile Manager → Preferences & Backup** and uncheck *"Automatically show the floating CampusFill popup card"*.

---

<details>
<summary><strong>For Developers: Build from Source</strong></summary>

Requirements: Node.js 18+

```bash
git clone https://github.com/Raj143verma/CampusFill.git
cd CampusFill
npm install
npm test
npm run build
```

Then load the generated `dist/` folder via **Load unpacked** in `chrome://extensions` or `edge://extensions`.

</details>
