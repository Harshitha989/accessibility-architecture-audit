# Accessibility Baseline Audit – Amazon.in

## 1. Audit Overview

- **Website audited:** https://www.amazon.in/
- **Audit type:** Accessibility and Best Practices Audit
- **Tool used:** Google Chrome Lighthouse
- **Lighthouse version:** 13.5.0
- **Audit date:** 10 December 2026
- **Browser:** Google Chrome
- **Testing method:** Lighthouse automated audit and manual keyboard testing

## 2. Lighthouse Results

| Category | Score |
|---|---:|
| Accessibility | 96 |
| Best Practices | 73 |

## 3. Identified Findings

### Finding 1: Dialog elements lack accessible names

- **Category:** Accessibility
- **WCAG Reference:** 4.1.2 – Name, Role, Value
- **Severity:** High
- **Evidence:** Lighthouse reported that elements with role="dialog" or role="alertdialog" do not have accessible names.
- **User Impact:** Screen reader users may not understand the purpose of these dialogs.
- **Recommended Fix:** Provide an accessible name using aria-label or aria-labelledby, as appropriate.
- **Status:** Open

### Finding 2: Incorrect autocomplete attribute

- **Category:** Best Practices
- **WCAG Reference:** Needs investigation
- **Severity:** Medium
- **Evidence:** Lighthouse identified an invalid autocomplete value, "webauthn", on the login input field with ID ap_email_login.
- **User Impact:** The invalid value may affect browser autofill behaviour.
- **Recommended Fix:** Review the input purpose and use a valid autocomplete token where appropriate.
- **Status:** Open

## 4. Manual Keyboard Accessibility Testing

### Test 1: All Navigation Menu

- Pressed Tab to focus the All menu.
- An outline appeared around the focused menu.
- Pressed Enter to open the menu.
- The dropdown list appeared.
- Used Tab and Enter to navigate through menu options.
- Pressed Escape to close the menu.

**Result:** Keyboard operation was successful during testing.

### Test 2: Account & Lists

- Used Tab to focus Account & Lists.
- Pressed Enter.
- The website navigated to the login page.

**Result:** Navigation worked as expected for a link. No accessibility failure was confirmed.

### Test 3: Focus Visibility

- Used Tab to navigate through website elements.
- A visible outline appeared around the currently focused element.

**Result:** Focus visibility was observed.

## 5. Security and Best Practices Observations

Lighthouse reported the following configuration warnings:

1. Missing CSP script-src directive.
2. Missing CSP object-src directive.
3. Missing Cross-Origin-Opener-Policy (COOP) header.
4. Trusted Types directive absent from Content Security Policy.

These are security configuration observations, not confirmed WCAG accessibility failures.

## 6. Conclusion

The Amazon.in website received an Accessibility score of 96 and a Best Practices score of 73 during the audit.

The audit identified a dialog accessible-name warning and an invalid autocomplete attribute warning. Manual keyboard testing showed that the All navigation menu, Account & Lists link and visible keyboard focus were working during the tests.

Further investigation is required to confirm the impact and appropriate remediation of the Lighthouse findings.

## 7. Evidence

Screenshots and the exported Lighthouse HTML report are maintained in the docs folder of this repository.