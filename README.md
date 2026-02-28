# Chia-Ying-Wu-QA-Technical-Challenge

## 1. What are some technology stacks you work with?

In my **5 years as a Software Engineer**, my core stack consisted of **C++ (70%)** and **SQL Server (10%)**. I also gained significant experience in **System Integration and Networking (15%)**, where I managed software deployment on client-server hardware and ensured stable intranet communication. In this role, we utilized **Trello** to collaborate closely between engineers and QA testers, ensuring seamless tracking of feature updates, bug reports, and overall project progress.

During my **M.S. in Computer Science** (graduated Dec 2025), I expanded my toolkit with **Python** for data-intensive projects and **LaTeX** for professional technical documentation. Most recently, I have been incorporating **Jira** into my workflow to align with **Agile methodologies**, ensuring a seamless transition into modern QA and development environments.

## 2. How many years of testing experience do you have?

I have **5 years of experience** in a development environment where quality assurance was a core part of the lifecycle. Specifically, about **25% of my tenure** was dedicated to hands-on testing, including **System Integration and Networking** (verifying hardware-server connectivity and database integrity) and **Functional Testing** (collaborating with QA to define **edge cases** and verify logic fixes). 

My academic background also included **Data Validation** for large-scale pipelines. For instance, when analyzing **1.8 billion Wikipedia records**, I utilized **synthetic datasets** to perform systematic logic verification, ensuring that the algorithms functioned as expected before processing the 
full dataset on a cluster.

## 3. QA / Testing Challenge - Random Date Generator

### 1. Test Overview
* **Target:** Random Date Generator (https://codebeautify.org/generate-random-date)
* **Environment:** Windows 11 / Chrome Browser
* **Testing Scope & Methodology:**
    * **Performance & Stress Testing:** Evaluated system stability under high-volume data generation (up to 10M records).
    * **Logic & Integrity Validation:** Verified chronological constraints (Start vs. End), leap year rules, and Gregorian calendar accuracy.
    * **Boundary Value Analysis (BVA):** Explored environmental limits (JavaScript Date object boundaries) and historical year formatting (Year 0001-0099).
    * **UI/UX Consistency:** Audited the alignment between the parsing engine's output and front-end dropdown menu labels.
* **Key Findings:** Identified **8 bugs** (ranging from Critical browser crashes to Minor UI mismatches) and **1 strategic improvement** for data ambiguity.

### 2. Bug Report:
#### `[BUG-01]` **System Crash on Large Input**
* **Severity:** **Critical** (Blocks UI & Crashes Browser)
* **Summary:** The application fails to handle high-volume generation requests, leading to a "Page Unresponsive" error.

| Category | Details |
| :--- | :--- |
| **Description** | Inputting values over 10,000,000 in the "How many dates" field causes the main thread to hang due to lack of input validation or asynchronous processing. |
| **Steps** | 1. Go to the generator page. <br> 2. Input `10,000,000` in the "How many dates to generate" field.
| **Actual Result** | The browser's main thread becomes completely blocked. The output display area freezes, and all interactive elements (buttons, inputs) become unresponsive. Eventually, the browser prompts a "Page Unresponsive" error, requiring the user to exit or wait. |
| **Expected Result** | Implement a hard input limit (e.g., 100,000) or utilize multi-threading approach to ensure the UI remains responsive during heavy computation. |

#### **Performance Benchmarks Observed:**
* **100,000 dates:** ~1s (Acceptable latency)
* **400,000 dates:** >5s (Significant UI lag)
* **10,000,000+ dates:** **CRASH** (Unresponsive)

---
#### `[BUG-02]` **Token Collision and Recursive Parsing Error**
* **Severity:** **High** (Core Logic Failure)
* **Summary:** The parsing engine incorrectly performs recursive string replacement, corrupting month names and failing to parse time-based tokens (h, m, s) accurately.

| Category | Details |
| :--- | :--- |
| **Description** | The system fails to isolate formatted strings from further replacement. When using month alongside time tokens (h, m, s), two issues occur: <br> 1. Data Corruption: Characters within month names are replaced by time values (e.g., Marc0 where 'h' became 0 hours). <br> 2. Parsing Failure: Tokens like m or h sometimes remain unparsed in the final output (e.g., 10:m:32).|
| **Steps** | 1. Set "Date Output Format" to "Custom date format". <br> 2. Input YYYY-month-DD h:m:s in the custom field. <br>|
| **Actual Result** | Output displays corrupted strings such as **Dece41ber** (where 'm' became 41 mins), Augu19t,  **Nove9ber**, and **Augu47t** (where 's' became 47 secs).|
| **Expected Result** | The engine should use a single-pass replacement strategy. Once a token (like month) is replaced, the resulting text should be protected from further substitution. This ensures that time-based tokens only affect the intended format placeholders and do not contaminate existing strings. |

> **Note:** This indicates a flaw in the string replacement order or a lack of look-ahead assertions in the parsing algorithm.
---
#### `[BUG-03]` **Invalid Date Range Logic and Data Out-of-Bounds**
* **Severity:** **High** (Logic Error / Data Integrity)
* **Summary:** The system allows the "Start Date" to be later than the "End Date," resulting in date generation based on an invalid interval definition.

| Category | Details |
| :--- | :--- |
| **Description** | When the **Start Date** is set later than the **End Date**, the generation engine fails to throw an error and instead produces random dates (e.g., generating year 2336 when the range was 3000-2000). |
| **Steps** | 1. Set **Start Date** to `3000-01-01 00:00:00`. <br> 2. Set **End Date** to `2000-12-31 23:59:59`. <br>|
| **Actual Result** | The system generates dates like `09-28-2336`, which are mathematically and logically inconsistent with the input parameters. |
| **Expected Result** | The system should implement a validation check: `if (startDate > endDate)`. It should either prevent generation or display a clear error message (e.g., "Start Date must be earlier than End Date") to maintain data integrity. |

> **Note:** This behavior indicates that the underlying random generation algorithm does not handle negative ranges or invalid intervals, leading to unpredictable and untrustworthy data output.
---
#### `[BUG-04]` **Ambiguous 2-Digit Year Parsing (Pivot Year Conflict)**
* **Severity:** **High** (Logic Error / Data Integrity)
* **Summary:** The system fails to distinguish between explicit 4-digit years (0001-0099) and 2-digit shorthand, incorrectly forcing historical dates into the 20th/21st century.

| Category | Details |
| :--- | :--- |
| **Description** | The application does not respect the literal YYYY format. Even when a user explicitly inputs '0049', the system appears to perform an internal integer conversion that strips leading zeros, treating it as '49'. This triggers JavaScript's legacy Pivot Year logic: <br> 1. 00-49 maps to 2000-2049. <br> 2. 50-99 maps to 1900-1999. <br> This prevents users from generating authentic 1st-century historical data and can lead to hidden Start > End range inversions.
| **Steps** | 1. Set Start Date to 0049-01-01 00:00:00 (Intended: 1st Century). <br> 2. Set End Date to 1950-12-31 23:59:59.|
| **Actual Result** | The output contains dates from 1950 to 2049, proving the 0049 input was incorrectly parsed as 2049.|
| **Expected Result** | The system should maintain the integrity of 4-digit year inputs. A year entered as 0049 should be treated as an absolute value (49 AD) to ensure accurate data generation across all centuries. |
---
#### `[BUG-05]` **Lack of Input Validation in Custom Date Format**
* **Severity:** **Medium** (Data Quality Issue)
* **Summary:** The application allows arbitrary string injection in the custom format field, leading to non-date outputs and potential data pollution.

| Category | Details |
| :--- | :--- |
| **Description** | The "Custom date format" field does not validate against date-specific tokens. Users can input any string, which the system then replicates as "random dates," failing to ensure the output remains a valid date object. |
| **Steps** | 1. Select "Custom date format" in the Date Output Format dropdown. <br> 2. Input `!@#$%^` in the custom format text box. <br> 3. Click "Generate Random Date". |
| **Actual Result** | The output display renders the literal string `!@#$%^` for every generated entry. |
| **Expected Result** | The system should validate tokens (e.g., YYYY, MM) and provide an error message or sanitize invalid characters to maintain data integrity. |
---
#### `[BUG-06]` **Environmental Boundary Overflow (Year 275,760+)**
* **Severity:** **Medium** (Robustness / Data Integrity)
* **Summary:** The generator fails to validate year inputs against the environment's maximum date limit, leading to silent calculation errors and data corruption.

| Category | Details |
| :--- | :--- |
| **Description** | The application hits a technical ceiling at **Year 275,760**. Beyond this point, the system's internal date parsing fails silently. Instead of alerting the user or capping the value, it produces arbitrary output (e.g., year 20,000s) that is mathematically unrelated to the input range. <br><br> **Note:** This behavior aligns with the **JavaScript Date object limit** ($8.64 \times 10^{15}$ milliseconds from the Unix Epoch). |
| **Steps** | 1. Set **End Date** year to `275759` (**Result:** Functional; outputs remain within range). <br> 3. Change **End Date** year to `275760` (**Result:** Bug Triggered; outputs drop to year 20,000s). |
| **Actual Result** | Inputting `275,760` causes the parsing engine to overflow, resulting in generated data that fails to respect the user-defined boundaries. |
| **Expected Result** | The system should implement a maximum year validation to prevent runtime overflows and ensure the reliability of the generated dataset. |
---
#### `[BUG-07]` **Lack of Calendar Validation for Non-Existent Dates**
* **Severity:** **Medium** (Data Integrity)
* **Summary:** The system fails to validate invalid calendar dates (e.g., June 31, Feb 29 in non-leap years) and instead "rolls" them over to the subsequent month.

| Category | Details |
| :--- | :--- |
| **Description** | The input fields for **Start/End Date** do not implement strict Gregorian calendar validation. Due to internal date-rolling logic, invalid inputs like `2026-06-31` are silently treated as `2026-07-01`. This causes the generator to produce data outside the user's intended month or range (e.g., generating July dates when the user only intended to test June). |
| **Steps** | 1. Set **Start Date** to `2026-06-29`. <br> 2. Set **End Date** to `2026-06-31` (An invalid date). <br>|
| **Actual Result** | The system generates dates including `07-01-2026`. Similarly, entering `2026-02-29` (non-leap year) results in `03-01-2026` without any warning or validation error. |
| **Expected Result** | The system should implement a calendar validation layer. If a user inputs a non-existent date, it should display an error (e.g., "Invalid date: June 31 does not exist") and prevent data generation to maintain data integrity. |

> **Note:** This indicates the system relies on unconstrained native date parsing, which is a risk for automated testing scenarios where strict boundary adherence is required.
---
#### `[BUG-08]` **UI Label Mismatch and Logic Duplication**
* **Severity:** **Minor** (UI/UX Consistency)
* **Summary:** The dropdown option `Year Date Month hh:mm:ss` incorrectly generates a `Year Month Date` format, identical to another menu option.

| Category | Details |
| :--- | :--- |
| **Description** | There is a discrepancy between the UI label and the actual output. The option labeled **"Year Date Month hh:mm:ss"** should logically output `YYYY Date Month hh:mm:ss`, but it produces `Year Month Date  hh:mm:ss` instead. <br><br> **Note:** This behavior suggests a **logic duplication error**. The implementation for *"Year Month Date"* was likely copied to the *"Year Date Month"* mapping without updating the index order of the date components. |
| **Steps** | 1. Open the "Date Output Format" dropdown menu. <br> 2. Select **"Year Date Month hh:mm:ss"**. <br>|
| **Actual Result** | The output displays as `Year Month Date hh:mm:ss` (e.g., `2054 August 08 10:04:20`), which matches the output of the "Year Month Date hh:mm:ss" option. |
| **Expected Result** | The output should follow the label's order `Year Date Month` (e.g., `2054 08 August 10:04:20`). |
---
### 3. Feature Improvement Report:
#### `[IMP-01]` **Address Year Ambiguity (YY vs. YYYY)**
* **Severity:** **Minor / Usability**
* **Summary:** The default 2-digit year format (`YY`) creates data ambiguity for datasets spanning multiple centuries, potentially leading to downstream processing errors.

| Category | Details |
| :--- | :--- |
| **Observation** | The tool defaults to `YY-MM-DD` (e.g., `63-05-02`) in custom format modes. |
| **Steps** | 1. Select **"Custom date format"** in the Date Output Format dropdown.<br>
| **Actual Result** | The system produces and encourages the use of `YY`, resulting in datasets that lack clear century context. |
| **Expected Result** | 1. Set **`YYYY-MM-DD`** as the global default format.<br>2. Update documentation to recommend `YYYY` for data reliability.<br>3. Implement Date Pivot Logic: If the system must support YY, incorporate a pivot year (e.g., if year < 50, then 20xx; else 19xx) to provide a consistent interpretation of 2-digit years. |

### 4. Future QA Strategy: Automated Data Validation
*To ensure long-term data reliability and handle enterprise-level datasets, I have planned the following automated validation workflow:*

* **Objective:** Move beyond manual sampling to perform 100% data integrity audits on high-volume exports (e.g., 100,000+ rows).
* **Proposed Stack:** Python (Pandas / DateTime library).
* **Automated Checkpoints:**
    1. **Constraint Verification:** Programmatically ensuring `min(date)` and `max(date)` strictly adhere to the user-defined range.
    2. **Calendar Sanity Check:** Using Python's `datetime` parser to catch silent "date rolling" errors (e.g., preventing invalid dates like Feb 29 in non-leap years).
    3. **Regex Format Audit:** Ensuring 100% consistency of custom tokens across the entire dataset.