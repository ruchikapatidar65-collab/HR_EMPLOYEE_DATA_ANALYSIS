# HR Employee Data Analysis

> An Excel-based HR analytics project focused on exploring employee information and presenting workforce indicators for reporting and decision-making.

[![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel) [![Focus](https://img.shields.io/badge/Focus-Employee%20Analysis-2563EB)](#project-overview) [![Records](https://img.shields.io/badge/Employee%20records-2%2C000-64748B)](#dataset-overview)

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Project Highlights](#project-highlights)
- [Reported HR Indicators](#reported-hr-indicators)
- [Analysis Scope](#analysis-scope)
- [Repository Structure](#repository-structure)
- [Project Workflow](#project-workflow)
- [Tools and References](#tools-and-references)
- [Getting Started](#getting-started)
- [How to Explore the Results](#how-to-explore-the-results)
- [Limitations and Data Notes](#limitations-and-data-notes)
- [Possible Future Enhancements](#possible-future-enhancements)
- [Author](#author)
- [License](#license)

## Project Overview

The **HR Employee Data Analysis** project uses employee data to explore workforce characteristics and communicate selected Human Resources (HR) indicators. The project is built around **Microsoft Excel** and includes separate repository areas for the source dataset, analysis work, and generated results.

The stated project focus is **employee performance analysis**. The currently confirmed analysis topic is **gender distribution**. The project also reports workforce indicators such as attrition rate, average salary, average attendance, and average experience. These indicators are documented below as values supplied for this project; their exact calculation formulas and units should be checked against the underlying workbook before they are used for formal reporting.

## Objectives

- Explore employee information in a structured way.
- Examine the gender distribution of the workforce.
- Summarize selected HR indicators for a quick view of the employee population.
- Present analysis outputs using charts and graphs.
- Make the results easier for HR stakeholders, learners, and portfolio reviewers to understand.

## Project Highlights

- **Domain:** Human Resources / People Analytics
- **Primary focus:** Employee performance analysis
- **Primary tool:** Microsoft Excel
- **Reported employee records:** 2,000
- **Confirmed analysis topic:** Gender distribution
- **Reported outputs:** Charts and graphs

## Reported HR Indicators

The following figures were provided with the project brief. They are included as **reported values**, not independently recalculated values.

| Indicator | Reported value | Notes |
|---|---:|---|
| Employee records | 2,000 | Reported dataset population |
| Attrition rate | 21.4% | Confirm the attrition definition and denominator in the workbook |
| Average salary | 55,714 | Currency and salary period were not specified |
| Average attendance | 92 | Unit/scale was not specified; do not assume this is a percentage without checking the workbook |
| Average experience | 10 years | Reported average experience |

> **Data validation note:** Before using these indicators in business decisions or external reporting, verify their formulas, filters, units, rounding, and reporting period in the Excel analysis files.

## Analysis Scope

### Confirmed

- Gender distribution analysis.
- Summary of the reported workforce indicators listed above.
- Chart and graph outputs are present in the project's `result/` area, according to the project information supplied.

### Project focus

The project is described as employee performance analysis. The precise performance measures, dimensions, and analysis methods should be documented after reviewing the relevant workbook sheets and formulas. This README intentionally does not assume the presence of performance ratings, department comparisons, salary bands, or other fields that have not yet been verified.

## Repository Structure

The repository's top-level folders and documentation file are organized as follows:

```text
HR_EMPLOYEE_DATA_ANALYSIS/
│
├── analysis/   # Analysis work and supporting files
├── dataset/    # Source employee dataset
├── result/     # Charts, graphs, and analysis outputs
└── README.md   # Project documentation
```

Quick links:

- [`analysis/`](./analysis/) — analysis work and supporting files.
- [`dataset/`](./dataset/) — source employee data.
- [`result/`](./result/) — generated charts, graphs, and outputs.

> The links above point to repository folders. Exact workbook names, sheet names, file formats, and individual chart titles should be added after checking the files within each folder.

## Project Workflow

The following diagram shows the high-level flow described for the project. It is intentionally tool- and file-name neutral where implementation details have not been verified.

```mermaid
flowchart TD
    A[Employee source data] --> B[Dataset folder]
    B --> C[Review employee data in Excel]
    C --> D[Perform the documented HR analysis]
    D --> E[Summarize reported HR indicators]
    D --> F[Create charts and graphs]
    E --> G[Result folder]
    F --> G
    G --> H[Interpret and communicate findings]
```

### Repository components

```mermaid
flowchart LR
    R[HR_EMPLOYEE_DATA_ANALYSIS] --> D[dataset/]
    R --> A[analysis/]
    R --> O[result/]
    R --> M[README.md]
    D --> D1[Employee source data]
    A --> A1[Excel analysis work]
    O --> O1[Charts and graphs]
    M --> M1[Project guide]
```

## Tools and References

### Tool used

- [Microsoft Excel](https://www.microsoft.com/microsoft-365/excel) — primary tool identified for this project.

### Useful Excel documentation

These links are general references for understanding and documenting Excel-based analysis; they are not a claim that every listed feature was used in this project.

- [Create a chart in Excel](https://support.microsoft.com/en-us/office/create-a-chart-from-start-to-finish-0baf399e-dd61-4e18-8a73-b3fd5d5680c2)
- [Create a PivotTable to analyze worksheet data](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576)
- [Filter data in a range or table](https://support.microsoft.com/en-us/office/filter-data-in-a-range-or-table-01832226-31b5-4568-8806-38c37dcc180e)
- [Microsoft Excel help and learning](https://support.microsoft.com/en-us/excel)

## Getting Started

### 1. Get the repository

Clone the repository:

```bash
git clone https://github.com/ruchikapatidar65-collab/HR_EMPLOYEE_DATA_ANALYSIS.git
```

Or download it as a ZIP from the [GitHub repository](https://github.com/ruchikapatidar65-collab/HR_EMPLOYEE_DATA_ANALYSIS).

### 2. Open the project folders

- Start with `dataset/` to locate the source employee data.
- Review `analysis/` to find the analysis workbook or supporting files.
- Open `result/` to inspect the available charts, graphs, and outputs.

### 3. Use Microsoft Excel

Open the relevant Excel workbook in [Microsoft Excel](https://www.microsoft.com/microsoft-365/excel). The exact workbook, worksheet, and refresh instructions depend on the files included in the repository. If a workbook contains external data connections, refresh them only when the source and connection settings are available and trusted.

## How to Explore the Results

1. Review the source data and identify the fields used in the analysis.
2. Open the analysis file and check its worksheets, formulas, filters, and chart data ranges.
3. Review the gender distribution analysis and the charts that present it.
4. Compare the workbook's calculated indicators with the reported values in this README.
5. Use the charts and supporting data together; a chart should not be interpreted without its population, period, and filters.

## Limitations and Data Notes

- The dataset is described as containing 2,000 employee records. The exact row count after excluding headers, blanks, or duplicates has not been independently verified here.
- The dataset's full column list, data types, and data dictionary have not been confirmed.
- The source is described as an external/other source, but a source name or URL has not been provided. Add attribution and any applicable usage conditions when known.
- The salary currency and time basis are unspecified.
- The attendance value's unit and calculation basis are unspecified.
- Attrition rate depends on how attrition and the employee population are defined; verify the workbook's calculation before comparison.
- Employee-level data may contain personal information. Do not publish identifiable employee records or sensitive details in screenshots, examples, or commits. Share only appropriately aggregated information.
- This README describes the information currently supplied for the project. It does not replace validation of the underlying Excel files.

## Possible Future Enhancements

- Add a data dictionary describing every dataset column.
- Document the exact source and attribution for the dataset.
- Explain the workbook's cleaning, transformation, and calculation steps.
- Add verified definitions and formulas for each KPI.
- Include representative screenshots of the charts, with personal information removed.
- Add analysis of additional employee dimensions only where the dataset supports them.
- Document workbook refresh steps and any Excel version requirements.
- Add a concise findings section based on results verified from the workbook.

## Author

**Nishita**  
GitHub: [@ruchikapatidar65-collab](https://github.com/ruchikapatidar65-collab)

Repository: [HR_EMPLOYEE_DATA_ANALYSIS](https://github.com/ruchikapatidar65-collab/HR_EMPLOYEE_DATA_ANALYSIS)

## License

No license terms were confirmed for this project when this README was prepared. Add a `LICENSE` file and update this section if you intend to distribute the project under an open-source license. Until a license is present, do not assume that others have permission to reuse or redistribute the project contents.

---

*HR Employee Data Analysis — an Excel-based project for exploring employee information and communicating HR indicators.*
