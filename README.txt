CV Creator
This project is a simple web-based CV Builder and Preview Tool that allows users to create, preview, and download their resumes in different formats.
📂 Project Structure
    • Front.html
Acts as the landing page for the CV Creator.
        ◦ Provides multiple CV type options:
            ▪ Business CV
            ▪ Freelance CV
            ▪ Student CV
            ▪ Other CV
        ◦ Each option links to a corresponding CV form page where users can fill details and generate their CV.
    • preview_cv.html
A preview template for a CV.
        ◦ Displays Contact Information, Career Objective, Professional Summary, Key Achievements, and Professional Affiliations.
        ◦ Data is dynamically filled via query parameters (data in JSON format).
        ◦ Allows users to download the CV as PDF using the browser print feature.
    • preview_cv_f.html
An alternative preview template for a CV.
        ◦ Displays additional fields compared to preview_cv.html:
            ▪ Desired Job Title
            ▪ Years of Experience
            ▪ Key Achievements (single text field instead of list)
            ▪ Professional Affiliations (single text field instead of list)
        ◦ Includes similar styling and a download as PDF button.
🚀 Features
    • Responsive and print-friendly CV templates.
    • Dynamic population of CV fields using JavaScript.
    • Download CV as PDF directly from the browser.
    • Modern UI with left sidebar for profile & skills and right section for details.
    • Multiple CV templates to choose from.
🔧 How It Works
    1. Open Front.html in a browser.
    2. Select a CV type (Business, Freelance, Student, Other).
    3. Fill in the form (not included in uploaded files, but linked in Front.html).
    4. The form redirects to a preview page (preview_cv.html or preview_cv_f.html) with details passed in the URL.
    5. Review the CV and click Download as PDF to save.
🖼️ Preview
Each preview page is designed to fit A4 paper size, making it ready for professional printing or sharing.
📌 Notes
    • The form pages (business_cv_form.html, freelance_cv_form.html, student_cv_form.html, other_cv_form.html) are referenced in Front.html but are not included in the current files.
    • You can extend these forms to collect user input and redirect to the preview pages with structured JSON data.


