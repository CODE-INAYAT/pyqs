# First-Year Engineering PYQs Portal

> **Making exam preparation easier for first-year engineering students by bringing organized, year-wise Previous Year Question Papers together in one accessible platform.**

[![Live Platform](https://img.shields.io/badge/Live%20Site-pyqs--isk.pages.dev-2563eb?style=flat-square)](https://pyqs-isk.pages.dev)
[![Target Audience](https://img.shields.io/badge/Students-First--Year%20Engineering-10b981?style=flat-square)](#available-subjects-and-academic-groups)
[![Built With](https://img.shields.io/badge/Stack-HTML%20%7C%20Tailwind%20CSS%20%7C%20JavaScript%20%7C%20Firebase-6366f1?style=flat-square)](#tech-stack)

---

## About the Project

The **First-Year Engineering PYQs Portal** is a centralized, student-friendly web platform created to give first-year engineering students quick and structured access to Previous Year Question Papers (PYQs).

Instead of digging through scattered folders, forwarded messages, or broken links right before exams, students can visit one clean portal, pick their academic group, and download the exact papers they need in seconds.

---

## Problem It Solves

First-year engineering students often waste valuable study time trying to track down past question papers:

- **Scattered resources:** Papers are typically shared across random WhatsApp groups, personal drives, and senior contacts.
- **Poor organization:** Files are rarely sorted by academic group, year, semester, or exam type.
- **Inconsistent availability:** Students in different engineering branches follow different first-year subject groupings (Group I vs. Group II), making it confusing to know which papers apply to them.
- **Exam-time stress:** Searching for reliable materials right before internal or end-semester exams adds unnecessary friction to preparation.

This platform solves those challenges with a single, clean, and systematically organized hub tailored specifically to the first-year curriculum.

---

## Key Features

- **Group-Based Organization:** Separates papers cleanly into **Group I** and **Group II** so students only see subjects relevant to their current academic cycle.
- **Year-Wise & Exam-Wise Breakdown:** Collapsible year-wise sections (`2025-26`, `2024-25`, `2023-24`, `2022-23`) organized by semester (**Odd Sem** & **Even Sem**) and exam type (**ISE 1**, **ISE 2**, and **ESE**), including subject-wise bundles where available.
- **One-Time Registration ("Register Once, Access Anytime"):** Students register once with their name, email, branch, and year to receive an access key stored in their browser for seamless return visits.
- **One-Click Downloads with Visual Feedback:** Clicking any paper shows a clear download preparation indicator and confirmation prompt so students know their download has started.
- **Time-Aware Day/Night Theme:** Automatically switches between light mode during the day (8 AM – 6 PM) and dark mode in the evening for comfortable late-night study sessions.
- **Platform & Upload Switcher:** Includes a quick footer switcher to navigate to the 2nd–4th Year PYQs & Resources portal or contribute papers through the student upload portals.
- **Responsive Design & Support:** Works smoothly across mobile phones and desktops, with a built-in bug-reporting option in the footer.

---

## How It Helps Students

- **Saves Study Time:** Eliminates the hassle of asking around or hunting through chat histories for past papers.
- **Supports Exam Pattern Familiarity:** Having **ISE 1**, **ISE 2**, and **ESE** papers side by side across multiple years helps students spot recurring topics, question formats, and mark distributions.
- **Reduces Pre-Exam Anxiety:** A predictable, distraction-free interface lets students focus on solving papers rather than searching for them.
- **Encourages Peer Contribution:** Integrated links to PYQ upload portals allow students to help future batches by sharing newer papers.

---

## Available Subjects and Academic Groups

First-year engineering courses are organized into two academic groups. Students can choose their group directly from the home screen:

### Group I
- Physics
- Mathematics
- Basic Electrical Engineering (BEE)
- Engineering Graphics & Design
- English for General & Professional Communication

### Group II
- Chemistry
- Programming for Problem Solving
- Mathematics
- Engineering Mechanics
- Introduction to Indian Knowledge System (IKS)

### Exam Categories Covered
Within each academic year, papers are categorized by semester (**Odd** / **Even**) and examination stage:
- **In-Semester Examination (ISE) 1**
- **In-Semester Examination (ISE) 2**
- **End-Semester Examination (ESE)**

---

## How to Use

1. **Open the Portal:** Visit the [live platform](https://pyqs-isk.pages.dev) (or run it locally).
2. **Complete Quick Registration (First Visit Only):** Enter your name, email, and engineering branch on the registration page to generate your personal access key. Returning students are taken straight to the portal.
3. **Select Your Academic Group:** Choose **Group I** or **Group II** based on your current semester's subjects.
4. **Browse by Year & Exam:** Expand the academic year you want to practice and locate **ISE I**, **ISE II**, or **ESE** (Odd/Even semester).
5. **Download & Prepare:** Click any paper button to download the file directly to your device.

---

## Tech Stack

Built to be lightweight, fast, and easy to maintain without heavy infrastructure:

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **UI & Styling:** Tailwind CSS, Flowbite components, Lottie animations
- **Access & Data:** Firebase Realtime Database (access verification), Google Apps Script / Google Sheets (registration backup), Google Drive (paper hosting)
- **Hosting:** Static web deployment (Cloudflare Pages)

---

## Getting Started

Because the portal is a static web application, no build tools or package installations are required to run it locally.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/CODE-INAYAT/pyqs.git
   cd pyqs
   ```

2. **Serve the files with a local web server:**
   *(A local server is required because the project uses ES modules, which browsers restrict over `file://` URLs.)*
   - Using **VS Code**: Open the folder and click **Go Live** with the *Live Server* extension.
   - Or using **Python**:
     ```bash
     python -m http.server 5500
     ```

3. **Open in your browser:**
   Navigate to `http://localhost:5500` (or the port shown by your local server).

---

## Future Improvements

- **Full 2025-26 Coverage for Both Groups:** Expand the `2025-26` paper collection (currently available in Group II) to include Group I as well.
- **Subject-Wise Filtering & Search:** Add quick search and subject-level filtering across all years and exam types.
- **In-Browser PDF Preview:** Allow students to view question papers directly in the browser before downloading.
- **Dynamic Paper Management:** Move the paper catalog from static data files to a database-backed admin workflow for faster updates after each exam cycle.

---

## Conclusion

The **First-Year Engineering PYQs Portal** was built with a practical student-first goal: removing friction from exam preparation. By combining clean navigation, group-based categorization, and quick one-click downloads in an accessible web interface, it helps first-year engineering students spend less time searching for study material and more time mastering their coursework.

---

<p align="center">
  Made with <svg class="mx-1 inline-block" style="display:inline-block;height:18px;width:18px;vertical-align:-3.5px;margin:0 2px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2 9.1371C2 14 6.01943 16.5914 8.96173 18.9109C10 19.7294 11 20.5 12 20.5C13 20.5 14 19.7294 15.0383 18.9109C17.9806 16.5914 22 14 22 9.1371C22 4.27416 16.4998 0.825464 12 5.50063C7.50016 0.825464 2 4.27416 2 9.1371Z" fill="#e24040"></path></svg> by Inayat Shaikh
</p>
