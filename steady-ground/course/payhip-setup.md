# Payhip Setup Checklist

Payhip's free plan handles checkout, student logins, and the course itself. It takes 5% of each sale plus card fees. Jim sets up the account (it needs his own login and payout details); everything to paste in is in the `course/` folders.

## 1. Account (about 30 minutes)

- [ ] Sign up at payhip.com on the **Free** plan.
- [ ] Store name: **Steady Ground Coaching Institute**.
- [ ] Connect **Stripe** and/or **PayPal** for payouts.
- [ ] Add the logo/badge (Canva) and brand colors.
- [ ] Settings → taxes: Payhip handles EU/UK VAT on digital products; leave U.S. sales tax off for now and check with an accountant once sales grow.

## 2. Products

| Product | Type | Price | Notes |
|---|---|---|---|
| Listening Like a Coach | Course | Free (email required) | 3 lessons from `free-mini-course.md` |
| Certified Life Coach (CLC) Program | Course | $197 launch → $297 | Turn on installments: 3 × $109 |
| Final review resubmission | Digital product | $49 | Only for a third or later submission |
| 6-month access extension | Digital product | $49 | |

## 3. Build the CLC course

For each module (1–13), create a **section** containing:

1. **Videos** (one lesson per video): upload the recorded video, and paste the matching part of `README.md` below it as text (also good for accessibility).
2. **Demo session:** a text lesson with `demo-session.md` (add the video once recorded).
3. **Quiz:** Payhip quiz with the 10 questions from `quiz.md`. Set pass mark 80%, unlimited retries, show explanations.
4. **Practice:** a text lesson with `practice.md`, plus an **assignment** for the reflection (and score sheets in Modules 6 and 9).

**Module 13:**
- Final exam quiz: 50 questions from `final-exam.md`. Pass mark 80%. Set it to show results only after submission and shuffle the questions. Payhip may not enforce "3 attempts, 48 hours apart" automatically; if not, state it in the instructions and check attempts when reviewing.
- Final submission assignment: allows file uploads; use the checklist in `module-13/practice.md` as the instructions.

**Downloads** (add as PDFs in a "Course Documents" section at the top):
- Code of Ethics (`credential/code-of-ethics.md`)
- Scoring Rubric (`credential/scoring-rubric.md`)
- Practice Client Agreement, Recording Consent Form, Practice Log (`module-02/practice.md`)
- Coaching Agreement and Intake Form templates (`module-12/practice.md`)
- CLC Standards (`credential/clc-standards.md`)

**Keep private:** `final-exam.md` answers, `reviewer-guide.md`.

## 4. Settings

- [ ] **Drip content:** optional. Unlocking one module per week can help completion, but self-paced students may prefer everything at once. Suggest: all modules open.
- [ ] **Access length:** 12 months (state this on the sales page; Payhip may grant lifetime access by default, which is also fine).
- [ ] **Comments:** on, so students can find practice partners.
- [ ] **Refund policy** text: 14 days, if less than 25% complete.
- [ ] **Affiliates:** turn on for graduate referrals ($40 per sale) once the first graduates exist.

## 5. Test before launch

- [ ] Buy the course yourself with a 100% discount code. Confirm the welcome email arrives.
- [ ] Open a lesson on a phone and a computer.
- [ ] Take a quiz and fail it on purpose; confirm retries work.
- [ ] Submit an assignment with a file; confirm you get notified.
- [ ] Buy the free mini-course with a different email; confirm the email sequence starts.
