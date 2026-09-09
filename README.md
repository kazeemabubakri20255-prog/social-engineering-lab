# Social Engineering Security Assessment (Lab Project)

An end-to-end, authorised social-engineering assessment conducted entirely in an isolated lab environment — covering phishing simulation, OSINT-based pretext development, credential-harvesting mechanics, and staff security awareness training.

This project was built as a hands-on exercise to understand how social-engineering attacks work from both the attacker's and defender's perspective, and how organisations can detect, prevent, and respond to them.

## ⚠️ Ethical Scope

Everything in this repository was performed against **systems and accounts I own, in an isolated host-only lab network**, using **invented dummy credentials** and **fictional targets** only. No real people, real organisations, or real credentials were involved at any point. This repo documents the methodology and results for learning/portfolio purposes — it is not a how-to for attacking real targets.

## What's Included

### 🎣 Phishing Simulation (GoPhish)
Built and ran a full phishing campaign — sending profile, HTML email template, fake landing page, and test recipient group — against a fictional Nigerian retail business scenario ("Lekki Fresh Mart Ltd"). Tracked the full funnel: emails sent → opened → clicked → credentials submitted.

**Stack:** Kali Linux, GoPhish, Mailtrap (sandboxed SMTP)
**Evidence:** [`/evidence/phishing-simulation`](./evidence/phishing-simulation)

### 🕵️ OSINT-Based Pretext Development
Modeled how an attacker could build believable pretexts from realistic, publicly-available reconnaissance (company name, job postings, vendor relationships, social media) — mapped to MITRE ATT&CK T1598.

**Details:** see Task 4.2 section in the full report

### 🔓 Credential Harvesting (SET)
Cloned a login page using the Social-Engineer Toolkit, hosted it across an isolated two-machine lab network (Kali attacker VM + physical host as "victim"), and captured a submitted dummy credential end-to-end — including working through real networking issues (VirtualBox NAT vs. Host-Only adapters, DNS resolution) along the way.

**Stack:** Kali Linux, SET (Social-Engineer Toolkit), VirtualBox Host-Only networking
**Evidence:** [`/evidence/credential-harvesting`](./evidence/credential-harvesting)

### 🎓 Security Awareness Training
Designed a 15-slide staff training deck covering phishing, pretexting, vishing/smishing, the psychology of manipulation, and a practical **STOP** verification framework — plus a 5-question knowledge check and a plan for measuring training effectiveness with before/after metrics.

**Slides:** [`/slides/Security-Awareness-Training.pptx`](./slides/Security-Awareness-Training.pptx)

## Full Report

The complete write-up — objectives, methodology, results, screenshots with captions, and analysis for every phase — is in:

📄 [`/report/Social-Engineering-Attacks-Report.pdf`](./report/Social-Engineering-Attacks-Report.pdf)

## Key Takeaway

Every successful step in this project bypassed *zero* technical security controls — each one relied on a person clicking a link, trusting a pretext, or typing a password into a convincing-looking page. That's the core lesson: firewalls and endpoint protection defend systems, not decisions. Awareness training and verification habits are the control layer that protects the one attack surface technology can't reach — people.

## Tools Used

- [GoPhish](https://getgophish.com/) — phishing simulation framework
- [SET (Social-Engineer Toolkit)](https://github.com/trustedsec/social-engineer-toolkit) — credential harvesting
- [Mailtrap](https://mailtrap.io/) — sandboxed SMTP for safe email testing
- Kali Linux + VirtualBox (Host-Only networking)
- MITRE ATT&CK framework (T1566, T1598, T1566.002) for technique mapping
