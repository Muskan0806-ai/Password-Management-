# PhishGuard – Phishing Link Checker

Cyber Security Capstone Project | Lenovo – Bharat Skills
Name: Muskan Brijesh Tiwari | Student ID: STU6a7a12b55238b1786385077

PhishGuard is a browser-based tool that analyses a link and shows how likely it is to be a phishing attempt.
It runs 14 heuristic checks (HTTPS, IP address, "@" trick, URL length, subdomains, hyphens, risky TLDs,
URL shorteners, Unicode look-alikes, scare keywords, brand impersonation, odd ports, encoding, redirects)
and produces a 0-100 risk score with an explanation for each check.

Everything runs client-side in JavaScript. The URL is never sent to a server and the link is never opened.

## Run
Open `index.html` in any modern browser.

## Tech
HTML5, CSS3, JavaScript (ES6), VS Code, Git/GitHub.

## Limitation
Heuristic checker – it does not replace blocklists or professional security tools.
