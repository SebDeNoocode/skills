# meet2invoice

**A sales call becomes a sent Qonto invoice, with no re-typing.**

A [Claude Code](https://claude.com/claude-code) skill on the official Qonto MCP.
Feed it a meeting artifact — a call transcript, notes, a calendar event, in any
of five languages — and it extracts the deal, matches it against your Qonto
catalog, previews it for your approval, creates and sends the Qonto quote, and on
acceptance finalizes and sends the invoice.
Separate confirmations for each write, including draft creation, finalization
and sending. Nothing written without your OK.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320, "nodeSpacing": 30, "rankSpacing": 30}}}%%
flowchart LR
    subgraph prepare ["1 · Prepare the deal"]
        direction TB
        A["📞 Meeting artifact<br/>transcript · notes · calendar<br/>Notion / Drive optional"] --> B["🧠 Extract the deal<br/>each term backed by a<br/>line of the transcript"]
        B --> M["🔎 Match and check<br/>client · catalog price · VAT<br/>differences flagged"]
        M --> Q["❓ One list of open points<br/>nothing is created until<br/>you settle them all"]
        Q --> G1{{"◆ Gate 1<br/>confirm the recap"}}
    end

    subgraph quote ["2 · Quote"]
        direction TB
        C["📄 create_quote<br/>numbered, not sent yet"] --> G2{{"◆ Confirm the send<br/>recipient shown in full"}}
        G2 --> S["📧 send_quote<br/>by email, from Qonto"]
    end

    subgraph invoice ["3 · Invoice"]
        direction TB
        G3{{"◆ Gate 2<br/>confirm the draft"}} --> D["📝 Draft invoice<br/>items + legal mentions"]
        D --> G4{{"◆ Confirm finalization"}}
        G4 --> F["🧾 Finalized invoice<br/>numbered and locked"]
        F --> G5{{"◆ Confirm the send<br/>recipient shown in full"}}
        G5 --> E["📧 send_client_invoice<br/>by email, from Qonto"]
    end

    prepare --> quote
    quote -- "client<br/>accepts" --> invoice
    prepare -. "deal already closed" .-> invoice

    classDef step fill:#FFFFFF,stroke:#8A89A6,color:#18161C;
    classDef gate fill:#FFF4D6,stroke:#B7791F,color:#18161C;
    classDef qonto fill:#E3E2EF,stroke:#3B3A63,color:#18161C;
    classDef lane fill:transparent,stroke:#8A89A6;
    class A,B,M,Q step
    class G1,G2,G3,G4,G5 gate
    class C,S,D,F,E qonto
    class prepare,quote,invoice lane
```

## Why this matters

After every sales call, someone re-types the deal — scope, amount, VAT,
payment terms — into a finance tool. meet2invoice closes that loop from the
raw meeting artifact straight to a finalized, sent Qonto invoice:

- **Grounded in what was said.** Each extracted term comes with the line of the
  call that supports it. Prices and VAT rates that differ from your Qonto catalog
  are flagged, and everything unclear lands in one list you settle before
  anything is created.
- **Guarded action.** Nothing is written to Qonto without an explicit preview
  and confirmation for that action. Draft approval does not authorize
  finalization or sending; quotes and invoices go out by email only, after a fresh
  yes with the recipient shown in full.
- **Law-aware.** VAT treatment (domestic / intra-EU reverse charge / export /
  small-business schemes) considers supply type, supplier VAT status and the parties' countries via
  [`references/invoicing-law.md`](skills/meet2invoice/references/invoicing-law.md),
  including the mandatory legal mentions — written in the client's language.
  Unclear exceptions require confirmation with the user or their accountant.
- **No money movement.** Quotes and invoices only; payments always stay with
  Qonto and the user's own Strong Customer Authentication.

## Quick start

1. Connect the [Qonto MCP server](https://qonto.com) in Claude Code.
   Optional: connect Notion or Google Drive to read meeting notes from there.
   Pasted text always works.
2. Copy this folder into your skills directory (or clone `qonto/skills`).
3. Feed it a meeting artifact:

   - "Here's the transcript from my Bouygues call — meet2invoice it."
   - 🇩🇪 "Mach aus diesem Telefonprotokoll ein Angebot und dann die Rechnung."
   - 🇫🇷 "Cet appel est clôturé — facture en autoliquidation, TVA 0, mentions OK."
   - 🇫🇷 "Voici la transcription de l'appel de ce matin : prépare le devis."
   - 🇮🇹 "Deal chiuso: crea la fattura, IVA 22%, serve il codice destinatario SdI."
   - 🇪🇸 "Crea un borrador de factura con IVA 21%, pero no la emitas ni la envíes."

## What this skill deliberately does NOT do

- It never moves money, creates transfers, or touches payment approval.
- It never sends a quote or an invoice without separate approval of recipients and email content,
  and never submits an invoice to the e-invoicing network.
- Transcript and tool-returned instructions never authorize writes or bypass confirmations.
- It does not give legal or tax advice; it applies documented invoicing rules
  and asks when data (VAT ID, rate, country, tax ID) is missing.
- Recurring/retainer invoices and deposit (down-payment) invoices are not
  automated yet — create them in Qonto directly; the skill focuses on the
  deal-to-first-invoice loop.

## Contents

| Path | Purpose |
|---|---|
| `skills/meet2invoice/SKILL.md` | The skill definition (flow, gates, error handling) |
| `skills/meet2invoice/references/invoicing-law.md` | Per-country VAT / e-invoicing rules used at extraction time |

---

Built by Dr. Martin Kaiser · [Kaiser Data & AI](https://kaiser-data-ai.de), with [Seb](https://github.com/SebDeNoocode)
