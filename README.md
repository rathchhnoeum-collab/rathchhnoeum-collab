# Hi, I'm Rath Chhnoeum 👋

**Data Scientist & AI Engineer** · Computer Vision · Khmer OCR

I build tools that turn scanned Khmer documents into structured data. My work combines object detection, optical character recognition (OCR), and human review.

[Try the OCR challenge](#khmer-ocr-challenge) · [Job Recommendation](#job-recommendation) · [Skincare Analysis](#skincare-analysis) · [Explore my toolkit](#technical-skills) · [Public repositories](https://github.com/rathchhnoeum-collab?tab=repositories)

## Khmer OCR challenge

**Can you spot the error?** In this fictional receipt, the source line reads **សៀវភៅ × ៣** (books × 3). The OCR system extracted this row.

| Item | Quantity | Unit price | Total |
| :--- | ---: | ---: | ---: |
| សៀវភៅ | ៨ | 2,000 ៛ | 6,000 ៛ |

<details>
<summary><b>Show a hint</b></summary>

Divide the total by the unit price. Does the result match the digit in the quantity column?

</details>

<details>
<summary><b>Reveal the corrected row</b></summary>

The quantity should be **៣ (3)**. The extracted digit **៨ (8)** would give a total of 16,000 ៛.

| Item | Quantity | Unit price | Total |
| :--- | ---: | ---: | ---: |
| សៀវភៅ | **៣** | 2,000 ៛ | 6,000 ៛ |

</details>

<details>
<summary><b>How would I catch this in a real document?</b></summary>

1. **Detect** the table and locate each cell on the scanned page.
2. **Recognize** the text and convert Khmer digits into numbers for calculation.
3. **Check** whether quantity × unit price matches the total.
4. **Review** flagged cells alongside the scan before exporting to Excel. Discounts and rounding can also explain a mismatch.

</details>

## Job Recommendation

[Explore the project](https://github.com/rathchhnoeum-collab/Job-Recommendation) · Python · Flask · Sentence Transformers

Upload a PDF or DOCX resume to see which job listings match your experience. The app extracts skills and compares the resume with job descriptions to rank potential matches.

<details>
<summary><b>How does the app compare different wording?</b></summary>

Sentence Transformers converts the resume and job descriptions into numerical vectors. Comparing those vectors helps the app recognize related phrases, such as "building dashboards" and "data visualization", even when the words differ.

</details>

## Skincare Analysis

[Cosmetics API](https://github.com/rathchhnoeum-collab/Project-skincareAnalysis/tree/main/cosmetics-api) · Private repository, access required

## Technical skills

| Area | Tools |
| :--- | :--- |
| Computer vision & OCR | Python, YOLO, ONNX Runtime |
| Data science & machine learning | Python, Jupyter Notebook |
| APIs & web development | FastAPI, JavaScript, React, Next.js, PHP |
| Version control | Git, GitHub |
