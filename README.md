# WhatsApp Booking Agent

An AI agent for an optical store in Lebanon. It answers customers on WhatsApp, takes bookings and handles contact lens orders. Built with n8n, and live with the store's customers.

**[Try the simulation](https://mahmoud-abosalah.github.io/#agent)**

> This repo shows the design and the test cases. The workflow, the prompt and the customer data are private, so they are not here.

## What it does

- Answers in the customer's language: Arabic, Arabizi (Arabic in Latin letters) or English
- Takes booking requests and saves them in Google Sheets
- Sends the confirmation on WhatsApp after the owner approves
- Handles contact lens orders, with a person checking the stock
- Passes complaints, urgent eye problems and unknown questions to the team

```mermaid
flowchart LR
  C[Customer] -->|message| A[AI agent in n8n]
  K[Knowledge sheet] -->|approved facts| A
  A -->|reply| C
  A -->|new request| S[Google Sheets]
  O[Shop owner] -->|approves| S
  S -->|confirmation| C
```

## Booking flow

1. The customer asks for an appointment.
2. The agent asks for the name, the day and time, and the reason, in one message.
3. The request goes to the **Bookings** sheet.
4. The owner writes the confirmed time and sets the status to Confirmed.
5. Within 2 minutes, the customer gets the confirmation on WhatsApp.

If the customer wants another time, the status becomes "Change requested" and the owner confirms again.

## Contact lens order flow

1. The agent takes the order details and tells the customer that the shop will check the stock.
2. The owner checks, then chooses "Available" in the sheet.
3. Within 2 minutes, the agent asks the customer to confirm the order.
4. When the customer confirms, the owner gets a WhatsApp alert with the details.
5. The owner handles payment and delivery. The agent stops there.

## Rules that keep it safe

- It uses only facts that the owner approved. It never invents prices or offers.
- It never gives medical advice. For urgent signs, it tells the customer to see a doctor now.
- It never says a booking is confirmed before the owner confirms it.
- It never claims to be a person.
- When it is not sure, it passes the chat to the team.

## Tools

n8n, WhatsApp Business Cloud API, OpenAI, Google Sheets, PikaPods

The project started with WhatsApp only, to keep the running cost low.

## Testing

[docs/test-cases.md](docs/test-cases.md) has the messages to send after every change to the prompt, and what the agent must do with each one.

## Rights

All rights reserved. Please ask me before you use any part of this project.

Built by Mahmoud AboSalah, with Claude as a coding assistant.
