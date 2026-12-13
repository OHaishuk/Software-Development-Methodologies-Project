
# Lab 09 – Architecture and Quality Scenario

## 1. Quality Concern

**Quality attribute: Reliability**

The Troubleshoot Application should help users submit complete problem reports. Missing information can make it difficult for developers to understand and resolve reported issues.

## 2. Quality Scenario: Reliable Ticket Submission

- **Trigger:** A user attempts to submit a problem report.
- **Environment:** The user is interacting with the Troubleshoot Application prototype.
- **Expected response:** The application provides feedback when required information is missing. When the required information is provided, a submission confirmation is displayed.
- **Measure:** Five submission scenarios will be considered. Incomplete submissions should display validation messages, while complete submissions should reach the confirmation screen.

## 3. Architecture Decision

We considered two design options:

**Option A – Separate error screen**

The application navigates to a separate screen when the user submits incomplete information.

- Advantage: Simple to design.
- Disadvantage: Users may have difficulty identifying which fields need correction.

**Option B – Inline validation**

The application displays error messages directly below the fields that require attention.

- Advantage: Users can immediately identify and correct missing information.
- Disadvantage: Requires additional interface elements and design work.

**Decision:** We selected Option B because it provides clearer feedback and makes the form easier to correct without leaving the submission screen.

### Consequences of the Decision

**Positive consequences:**
- Users can identify missing information without leaving the report form.
- Error messages appear close to the fields that need attention.
- The design provides clearer feedback during ticket submission.

**Trade-offs:**
- Additional interface elements are required.
- The form needs separate visual states for errors and successful submission.
- The current Figma prototype demonstrates these states visually but does not implement automatic field validation.

## 4. Prototype Changes

The Figma prototype was updated with two additional screens:

- **Error State:** Displays messages when the problem description or urgency level is missing.
- **Success State:** Confirms that the report has been submitted and provides a Back to Home button.

The successful submission flow was connected to the confirmation screen, and the Back to Home button was connected to the Main Page.

## 5. Testing Evidence


| Test | Expected result | Observed result |
|---|---|---|
| 1. Empty description | Description error message is displayed | Passed – visually checked |
| 2. No urgency selected | Urgency error message is displayed | Passed – visually checked |
| 3. Successful submission | Success screen appears after clicking Submit | Passed – navigation tested |
| 4. Back to Home | User returns to the Main Page | Passed – navigation tested |
| 5. Original form display | Form fields and attachment area are visible | Passed – visually checked |


**Testing limitation:** The error messages are currently demonstrated on a separate Figma screen. Automatic field validation has not been implemented. These checks therefore demonstrate the prototype's visual states and navigation, not actual form validation.

## 6. References

- Figma prototype: [https://www.figma.com/design/velyWwfkwER0zDLxfLcSg1/Sem-t%C3%ADtulo?node-id=8-2&t=KfX9dmlwk4AgtBSI-1]
- Project repository: https://github.com/OHaishuk/Software-Development-Methodologies-Project

## 7. Prototype Evidence

### Original Report Form
![Original Report Form](report-problem-original.png)

### Error State
![Error State](report-problem-error.png)

### Success State
![Success State](report-problem-success.png)

### Main Page
![Main Page](main-page.png)
