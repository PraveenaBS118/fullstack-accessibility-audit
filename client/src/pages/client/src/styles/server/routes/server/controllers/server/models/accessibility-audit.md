# Flipkart – Accessibility Audit Report

## 1. Project Overview

**Website:** Flipkart  
**Website URL:** https://www.flipkart.com/  
**Audit Type:** Accessibility Audit  
**Tool Used:** Google Chrome Lighthouse  
**Browser:** Google Chrome  
**Date:** 02 December 2026

## 2. Lighthouse Audit Result

**Accessibility Score: 75/100**

The Lighthouse accessibility audit identified five failed accessibility checks.

## 3. Identified Accessibility Issues

### Issue 1: Missing Required ARIA Attributes

- Category: ARIA
- Severity: High
- Evidence: Lighthouse reported that some ARIA roles do not have all required attributes.
- Recommendation: Add the required ARIA attributes to elements according to their roles.

### Issue 2: Missing Image ALT Attributes

- Category: Names and Labels
- Severity: High
- Evidence: Some image elements do not have alt attributes.
- Recommendation: Add meaningful alternative text to informative images.

### Issue 3: Restricted Browser Zoom

- Category: Best Practices
- Severity: High
- Evidence: The viewport meta tag restricts users from zooming freely.
- Recommendation: Remove restrictions on user scaling and allow browser zoom.

### Issue 4: Missing Main Landmark

- Category: Best Practices
- Severity: Medium
- Evidence: Lighthouse reported that the document does not have a main landmark.
- Recommendation: Use the semantic HTML <main> element for the primary page content.

### Issue 5: Insufficient Color Contrast

- Category: Contrast
- Severity: Medium
- Evidence: Some foreground and background color combinations do not have sufficient contrast.
- Recommendation: Improve color combinations to meet WCAG contrast requirements.

## 4. Manual Keyboard Accessibility Testing

Keyboard-only navigation was performed using Google Chrome.

Tested elements:

| Element | Result |
|---|---|
| Search Box | Passed |
| Login Button | Passed |
| Navigation Menu | Passed |
| Product Links | Passed |
| Shopping Cart | Passed |
| Visible Focus Indicator | Passed |

Observation:

All tested elements were accessible using keyboard navigation. No issues were observed during the tested interactions.

## 5. Audit Conclusion

The Flipkart website received an accessibility score of 75/100 in the Lighthouse audit.

Five accessibility failures were identified. These include missing ARIA attributes, missing image alternative text, restricted zoom functionality, missing main landmarks, and insufficient color contrast.

The manual keyboard navigation test also showed that the tested interactive elements were accessible.

Addressing the identified issues can improve the website's accessibility and usability for a wider range of users.

## 6. Evidence

The following screenshots are maintained in the screenshots directory:

1. flipkart-homepage.png
2. flipkart-lighthouse-report.png