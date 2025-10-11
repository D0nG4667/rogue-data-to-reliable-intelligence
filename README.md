# 🧠 From Rogue Data to Reliable Intelligence

## Turning Reactive Fixes into a Preventive Strategy by Fixing Upstream Systems

---

> ### 🟩 Executive Summary
>
> Healthcare organizations often treat data cleaning as a downstream technical task — but true data reliability is achieved upstream.
> This project reframes data cleaning as a **strategic data quality initiative**, uncovering systemic process failures across clinical, billing, and laboratory systems.
> The transformation demonstrates how to evolve from **reactive correction** to **preventive governance** by embedding validation, standardization, and accountability directly into the data generation layer.

---

## 📘 Overview

This repository showcases a comprehensive data quality pipeline applied to a **healthcare clinical dataset (19 columns)**.
The work transforms fragmented, inconsistent records into a structured foundation for analytics — while diagnosing the **root causes** of poor data integrity.

Rather than “perfecting” bad data, the goal is to emphasize the **business case for fixing the upstream systems** that created it.
This is a practical example of **data quality engineering by necessity** — turning technical wrangling into enterprise insight.

---

## 🎯 Objectives

* Profile and quantify column-level data defects.
* Build robust, modular Python cleaning functions for critical fields.
* Derive structured attributes and enrichment (e.g., systolic/diastolic BP, lab test values).
* Recommend upstream system interventions for sustainable reliability.

---

## 📊 Data Quality Metrics Dashboard

| Column               | Key Issue                       | Insight                             |
| -------------------- | ------------------------------- | ----------------------------------- |
| **patient_id**       | Duplicate or malformed IDs      | Lacks unique constraint or MPI sync |
| **date_of_birth**    | Implausible ages / date errors  | Missing entry validation            |
| **diagnosis_code**   | Non-ICD codes / missing         | Poor clinical coding governance     |
| **procedure_code**   | Mixed text & numeric            | Uncontrolled data entry             |
| **length_of_stay**   | Negative / extreme values       | Weak date dependency logic          |
| **billing_amount**   | Negative or non-numeric         | System posting logic error          |
| **blood_pressure**   | Free text, inconsistent format  | Unvalidated vitals entry            |
| **lab_test_results** | Free text / missing values      | Weak LIS-EHR integration            |
| **insurance_type**   | Typos / inconsistent categories | Missing master data dictionary      |

> **Interpretation:**
> Over 60% of columns show structural data issues traceable to weak schema enforcement and lack of integrated validation.
> These problems are not isolated — they indicate **systemic governance gaps** across upstream hospital IT environments.

---

## 🧩 Dataset Schema (34 Columns after cleaning and enrichment)

The dataset spans patient identity, demographics, clinical codes, billing, vitals, and laboratory results:

| Category                    | Columns                                                                          | Notes                                                        |
| --------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Identity & Demographics** | `patient_id`, `mpi_key`, `age`, `gender`, `date_of_birth`, `dob_invalid_flag`    | Missing constraints on demographic data entry.               |
| **Clinical Data**           | `diagnosis_code`, `procedure_code`, `primary_diagnosis`, `procedure_description` | Free-text ICD/CPT variations.                                |
| **Timeline**                | `admission_date`, `discharge_date`, `length_of_stay`, `treatment_date`           | Broken date dependency logic.                                |
| **Medication**              | `medication_name`, `dosage`, `dosage_unit`                                       | Inconsistent dosing schema (e.g., “500mg”, “500 mg daily”).  |
| **Billing**                 | `billing_amount`, `billing_negative_flag`, `insurance_type`                      | Negative billing and misclassified payers.                   |
| **Vitals**                  | `blood_pressure`, `systolic_bp`, `diastolic_bp`, flags                           | Parsed from unstructured text; validated physiologic ranges. |
| **Labs**                    | `lab_test_results`, `lab_test_name`, `lab_test_value`                            | Free text normalized into structured triplets.               |

---

## 🔍 Data Quality Approach

### **Step 1: Profiling**

Comprehensive column-level profiling using `pandas` to detect:

* Missingness
* Type inconsistencies
* Implausible clinical ranges
* Structural duplication

### **Step 2: Parsing and Standardization**

* `parse_bp()` → Extracts systolic/diastolic from heterogeneous BP entries.
* `clean_lab_test_results()` → Parses “WBC: 7.5” or “Glucose: high” into structured `lab_test_name`, `lab_test_value`.
* `clean_billing_amount()` → Removes non-numeric characters while preserving negative values.

### **Step 3: Intelligent Imputation**

* Median-based imputation grouped by `diagnosis_code` and `procedure_code`.
* Preserve biological plausibility (e.g., exclude out-of-range BP).

### **Step 4: Flagging**

* Missing flags created for transparency (`*_missing_flag`).
* Allows continuous quality monitoring.

### **Step 5: Root-Cause Mapping**

Each column’s issue traced to:

* Unvalidated entry forms in EHRs.
* Missing lookup tables or dictionaries.
* Weak master patient index (MPI) enforcement.

---

## 💡 Key Insights

> “You can’t clean your way to data quality — you can only **design** your way there.”

**Technical Insight:**
Over 60% of detected data issues are systematic, not random — meaning they will persist until upstream constraints and validation rules are implemented.

**Strategic Insight:**
Data governance should be treated as a **process discipline**, not a one-time data cleansing project.

---

## 🧭 Recommendations

| Theme                           | Action                                                                 | Expected Impact                        |
| ------------------------------- | ---------------------------------------------------------------------- | -------------------------------------- |
| **Upstream Validation**         | Enforce structured input fields, dropdowns, and range checks at source | Reduces error recurrence               |
| **Schema & Dictionary Control** | Centralize ICD/CPT, insurance, and lab test codes                      | Improves consistency and analytics     |
| **Automated DQM Monitoring**    | Embed profiling in ETL pipelines                                       | Enables early detection and escalation |
| **Data Governance Framework**   | Define data ownership and stewardship roles                            | Sustains quality culture               |
| **Cross-System Integration**    | Sync HIS, LIS, and Billing systems                                     | Reduces misalignment and duplication   |

---

## 🛠️ Technical Stack

* **Language:** Python 3.12
* **Libraries:** Pandas, NumPy, Regex
* **Visualization:** Power BI / Plotly
* **Documentation:** Markdown, Jupyter Notebook
* **Governance Framework:** Data Quality Dimensions (Completeness, Accuracy, Validity, Consistency, Timeliness)

---

## 🚀 How to Run

```bash
# Clone repository
git clone https://github.com/yourusername/rogue-data-to-reliable-intelligence.git
cd rogue-data-to-reliable-intelligence

# Install dependencies
pip install -r requirements.txt

# Run the Notebook pipeline
cd notebooks
# Open and run `healthcare_dataset_cleaning.ipynb` in Google Colab or Jupyter Notebook  or VS Code
# Run all cells sequentially
```

---

## 📂 Repository Structure

```markdown
📦 rogue-data-to-reliable-intelligence
 ┣ 📂 dataset/                  # Raw & cleaned datasets
 ┣ 📂 notebooks/                # Jupyter notebooks for profiling, cleaning, and strategic documentation
 ┣ 📂 scripts/                  # Python cleaning and validation modules
 ┣ 📂 cleaned/                  # Cleaned datasets parquet & csv
 ┣ 📂 reports/                  # HTML / Power BI / Markdown reports
 ┣ 📂 docs/                     # Strategic documentation
 ┣ 📜 README.md
 ┗ 📜 requirements.txt
```

---

## Contributions

### How to Contribute

1. Fork the repository and clone it to your local machine.
2. Explore the Jupyter Notebooks and documentation.
3. Implement enhancements, fix bugs, or propose new features.
4. Submit a pull request with your changes, ensuring clear descriptions and documentation.
5. Participate in discussions, provide feedback, and collaborate with the community.

## Feedback and Support

Feedback, suggestions, and contributions are welcome! Feel free to open an issue for bug reports, feature requests, or general inquiries. For additional support or questions, you can connect with me on [LinkedIn](https://www.linkedin.com/in/dr-gabriel-okundaye).

---

## 👤 Author

**Gabriel Okundaye**
*Data & AI Engineer | Full Stack Analytics Solutions*
[LinkedIn](https://www.linkedin.com/in/gabrielokundaye) | [GitHub](https://github.com/gabrielokundaye)

---

## 📚 Citation

> Okundaye, G. (2025). *From Rogue Data to Reliable Intelligence: Turning Reactive Fixes into a Preventive Strategy by Fixing Upstream Systems.*

---

## ⭐️ Show your support

If you like this project kindly show some love, give it a 🌟 **STAR** 🌟. Thank you!

## 📝 License

This project is [MIT](/LICENSE) licensed.
