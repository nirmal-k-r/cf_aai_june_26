You are an expert web app builder and UI designer.

Build a polished, modern, one-page web app for a customer-support triage agent.

The app should demonstrate how an LLM agent turns an unstructured customer message into structured JSON that another system can use.

TECH REQUIREMENTS:
- Build as a simple web app.
- Use HTML, CSS, and JavaScript in a single file.
- No backend.
- No database.
- No login.
- No external build tools.
- It should run by opening `index.html` in a browser.
- Use mock LLM response logic for now.
- Clearly comment where a real Gemini/OpenAI API call would later go.

APP LAYOUT:
1. Header
   - App name: Support Triage Agent
   - Subtitle: Turn customer messages into workflow-ready JSON
   - Badge: Agent demo

2. Left panel: Input
   - Large textarea for customer message
   - Test-message selector with these examples:
     - Delivery issue
     - Billing issue with missing info
     - Multiple intents
     - Vague complaint
   - Run Triage button
   - Clear button

3. Right panel: Visual Output
   Show the result as modern UI cards:
   - category
   - urgency
   - department
   - confidence
   - needs human review
   - customer name
   - order number
   - key issue
   - missing information
   - recommended action
   - draft reply

4. Bottom panel: Raw JSON
   - Pretty-printed JSON output
   - Copy JSON button
   - Label it: “Raw JSON for downstream systems”

DESIGN REQUIREMENTS:
- Make it pretty, modern, clean, and professional.
- Use a dashboard-style layout.
- Use cards, badges, soft shadows, subtle borders, and good spacing.
- Use status colors:
  - green for successful triage
  - amber for human review
  - red for errors
  - blue/purple for neutral metadata
- Responsive for laptop screens.
- Include empty, loading, success, human-review, and error states.

MOCK TRIAGE LOGIC:
The mock function should return realistic JSON for:
1. Delivery issue:
Customer says an order has not arrived and provides order number ORD-7812.
2. Billing issue with missing info:
Customer says they were charged twice but gives no invoice/account details.
3. Multiple intents:
Customer has a billing issue and asks about student discounts.
4. Vague complaint:
Customer says someone promised to fix something but gives no details; this must require human review.

JSON OUTPUT SHAPE:


IMPORTANT RULES:
- Do not over-engineer.
- Keep the code readable for beginners.
- Include comments explaining key parts.
- Generate the full single-file `index.html`.