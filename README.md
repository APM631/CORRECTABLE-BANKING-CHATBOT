# CORRECTABLE-BANKING-CHATBOT

An interactive, rule-based banking chatbot prototype developed as an independent university project.

## Overview

This project explores how banking chatbots can make their interpretation of customer requests visible, allow customers to correct misunderstandings, and provide escalation to human support when necessary.

Unlike a conventional chatbot interface that may hide how a request was interpreted, this prototype displays its detected intent or inference and gives the customer an opportunity to challenge or correct it.

## Key Features

- **Intent detection:** Uses keyword-based rules to identify customer requests.
- **Customer correction:** Allows customers to reject an incorrect interpretation.
- **Account-state checks:** Models different responses based on customer account status.
- **Repeat-request tracking:** Tracks repeated requests and applies escalation rules.
- **Human escalation:** Simulates a handover to human support.

## Interactive Prototype

[Launch the live prototype](https://apm631.github.io/CORRECTABLE-BANKING-CHATBOT/)

The prototype uses simulated banking services and account information. It is a demonstration of the interaction logic, not a live banking system.

## Testing

The prototype was evaluated through three self-run customer scenarios:

1. A new customer requesting a proof-of-ownership letter.
2. A customer making an out-of-scope account-opening request.
3. An established customer repeating a request.

Testing identified a keyword-classification error involving a request for a statement of good standing, which was initially interpreted as a bank statement. The visible interpretation mechanism allows the customer to identify and challenge this misunderstanding.

## Technology

- HTML
- Claude (AI-assisted prototyping)

## Limitations

- Uses keyword-based intent matching rather than a trained language model.
- Banking services and account data are simulated.
- Testing was limited to three manually run scenarios.

## Author

Independent MSc Artificial Intelligence project, University of Birmingham.
