# Enterprise Accounts Payable Agent on Hedera

An accounts-payable workflow that runs itself on Hedera testnet: read an invoice PDF, extract the fields, write an immutable audit record to the Hedera Consensus Service, pay a small HBAR amount, and notify the people who need to know through a custom Hedera Agent Kit plugin.

Built for the Hedera AI Agent Bounty, Week 2 (enterprise agent + plugin).

## The workflow

```
invoice PDF ──▶ extract ──▶ e-Invoice JSON ──▶ create HCS topic
                                                    │
                                                    ▼
                                          submit audit record to HCS
                                                    │
                                                    ▼
                                          transfer 0.01 HBAR (testnet)
                                                    │
                                                    ▼
                              notify_invoice_approval (custom plugin)
                                       │                    │
                                       ▼                    ▼
                                 Slack webhook        approvals log
```

A LangGraph ReAct agent (`langchain-groq`, Llama 3.3 70B) drives the four Hedera steps in order and is instructed to reuse the exact topic ID and transaction ID each tool returns rather than inventing placeholders. The plugin is loaded through `HederaLangchainToolkit` alongside the core account and consensus plugins, so the notification step is a first-class tool the model can call, not a script after the fact.

## Extraction

- `pdfplumber` reads text and tables page by page; tables are flattened to pipe-delimited rows so line items survive.
- Groq Llama 3.3 70B maps the text to a fixed JSON shape: document number and type (invoice, credit note, debit note, self-billed), dates, currency, seller and buyer blocks (name, TIN, registration, address, contact), line items with quantity, rate, tax, and totals.
- `modules/transformer.py` turns that into the submission payload with hard rules: numeric state codes, numeric payment modes, `1.00000` exchange-rate precision, no nulls except the two fields the API expects as null, and a duplicate check against the ledger that raises before anything is filed.
- If the model call fails, a rule-based extractor runs instead, so a single invoice never stops the batch.

## The custom plugin

`plugins/enterprise_invoice_plugin` is written against the Hedera Agent Kit's `BaseToolV2`: a typed parameter model (`invoice_number`, seller, buyer, amount, currency, `topic_id`, `tx_id`), a core action that normalises the call, and a secondary action that posts a Slack message when `SLACK_WEBHOOK_URL` is set and always appends a line to `invoice_approvals.log`. The agent can use it without any change to the kit itself.

## Ledger

`modules/ledger.py` keeps `Submission_Ledger.xlsx`: timestamp, source file, invoice number and type, submission status and HTTP code, UUID, Hedera transaction ID, seller, buyer, amount, currency and error. It reloads on start, so the duplicate check and the audit trail survive restarts.

## Run it

```bash
pip install -r requirements.txt
cp .env.example .env      # ACCOUNT_ID, PRIVATE_KEY, GROQ_API_KEY, RECEIVER_ID, HBAR_AMOUNT, SLACK_WEBHOOK_URL
streamlit run streamlit_app.py
```

Upload a PDF in the Streamlit UI and the agent runs the workflow. `.env` is gitignored; keys are read from the environment only.

## What it produced

- Testnet account `0.0.9069340`, visible on [HashScan](https://hashscan.io/testnet/account/0.0.9069340).
- A new HCS topic per approved invoice, with the invoice summary submitted as an immutable message and the topic ID reused in the next step.
- A 0.01 HBAR transfer to `0.0.1001` on testnet, with the transaction ID carried into the notification.
- The custom plugin called through the toolkit, posting to Slack when a webhook is set and always writing the audit line.

Older testnet transactions are outside the public mirror node's retention window, so the ledger file in this repo is the record of the runs, not a live transaction list.

## Notes and limits

- Testnet only. Nothing here moves real money, and the HBAR amount is configurable through `HBAR_AMOUNT`.
- Sample seller and buyer values in the transformer are placeholders for master data that a real deployment would hold per tenant.
- Extraction accuracy depends on the PDF having a text layer; scanned invoices would need OCR first.
- The ledger is a local Excel file, not a database.
