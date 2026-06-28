## Investment Calculation tool

### Project Overview

Automates the calculation of a simple two-account structured investment product using Python and Excel.

The program reads investment parameters from Excel, validates the input, performs annual calculations for two investment strategies, and generates a new Excel workbook containing both detailed calculations and a management summary.

### Project Workflow
Excel Input >> Load Settings & Historical Data >> Validate Input >> Calculate Investment Performance >> Generate Excel Report

---

### Input

The calculator expects an Excel workbook containing two worksheets:

- **Settings** – investment parameters
- **Index** – historical index values

**Settings worksheet**

<img width="258" height="160" alt="image" src="https://github.com/user-attachments/assets/60d6d97e-3e3a-45d1-aa12-415454e04869" />


**Index worksheet**

<img width="232" height="244" alt="image" src="https://github.com/user-attachments/assets/53f0a7e1-a7f7-4ec0-ba38-2dcb3a836db5" />

---

### Processing

The program performs the following steps automatically:

- loads investment settings
- validates all input parameters
- calculates annual index returns
- applies the Cap Strategy
- applies the Participation Strategy
- calculates yearly portfolio values
- generates a new Excel report

---

### Output

The program creates a new Excel workbook containing two worksheets.

**Calculation worksheet**

Contains the detailed year-by-year calculations.

<img width="1106" height="202" alt="image" src="https://github.com/user-attachments/assets/188749a3-b51c-4ce4-b688-fef9895d4049" />


**Report worksheet**

Summarizes the investment results and includes a portfolio growth chart.

Displayed metrics include:

- Initial Deposit
- Final Portfolio Value
- Total Return
- Portfolio Growth Chart

<img width="806" height="310" alt="image" src="https://github.com/user-attachments/assets/8c4d4431-4748-487e-a8b6-00cddd912dea" />


---

### Tools & Technologies

`Python` `Pandas` `OpenPyXL` `Excel Automation`

