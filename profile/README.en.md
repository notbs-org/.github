<a href="https://github.com/notbs-org/.github/tree/main/brand"><img src="https://raw.githubusercontent.com/notbs-org/.github/main/brand/svg/app.svg" width="72" alt="Not Another Business System"></a>

# Not Another Business System

[Deutsch](https://github.com/notbs-org/.github/blob/main/profile/README.md) · [Manifesto](https://github.com/notbs-org/.github/blob/main/MANIFESTO.en.md) · [Vision](https://github.com/notbs-org/.github/blob/main/VISION.en.md)

**We build products. We cut red tape.**

We’re a handful of engineers from Germany’s machine-building industry. We got tired of
lists of lists and meetings to prepare for meetings. We want time to build good machines again.

**Not Another Business System** is an open-source ERP built by a community with roots in Germany’s machine-building industry.
It’s for small and medium-sized businesses, from local workshops to custom machine builders and manufacturing companies.
You decide where it runs, how you adapt it and who owns your data.

**Free. Forever. Including for commercial use.**

[Website](https://notbs.org/en/) · [Installation](https://notbs.org/en/docs/install/) · [Demos](https://notbs.org/en/demos/) · [Roadmap](https://github.com/notbs-org/core/blob/main/ROADMAP.md)

## Can we ship on Friday if the motor arrives a day late?

The answer depends on purchasing, the warehouse and sales. In a small business, one
person often handles several of those jobs. We want everyone to be able to open the
same order and see what’s missing, who promised what and what to do next.

## <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/search.svg" width="22" height="22" alt=""> Try the workspace

Search for `motor` in the [live demo](https://demo.notbs.org/), open an article and check
stock, prices and supplier. The same search finds customers, orders and everything with a
tag such as `#Fast mover`.

![Search for “motor” with four matching articles](https://raw.githubusercontent.com/notbs-org/.github/main/profile/en/search.webp)

<details>
<summary>See the start page</summary>

The start page shows what is stuck or due today and offers the next step.

![Start page with blocked orders, overdue purchase orders and an invoice due](https://raw.githubusercontent.com/notbs-org/.github/main/profile/en/today.webp)

</details>

**Early development.** The screenshots show the current [Workspace](https://github.com/notbs-org/ui)
with made-up companies and figures. Use fictional data for evaluation. Our first goal is to take a
small machine builder from quotation through purchasing and goods receipt to shipment.

## <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/calculate.svg" width="22" height="22" alt=""> Calculate and quote

Work out the price from material, hours and markup, even before the customer is known. This stays
internal: the customer only sees packages, texts and prices. For a change you write a new version
under the same number; the old one stays readable.

![Calculation with two packages, the way from cost to price and the margin](https://raw.githubusercontent.com/notbs-org/.github/main/profile/en/calculation.webp)

## Track orders across departments

### <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/board.svg" width="22" height="22" alt=""> Order board

Every open order by stage, from procurement through delivery and invoicing to payment. Cards
flag missing parts, supply delays and overdue purchase orders. You don’t move cards: the stage
follows from what has been done.

![Order board with 15 orders by stage; cards flagged Parts missing, Purchase overdue and Supply delay](https://raw.githubusercontent.com/notbs-org/.github/main/profile/en/board.webp)

### <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/history.svg" width="22" height="22" alt=""> Order file with a timeline

Open a card to see the linked quotation and purchase orders, a timeline with the date the
supplier confirmed and the documents, and what to do next. The next person can see what
changed and why.

![Order file at risk: an overdue purchase order, with the timeline and the next step](https://raw.githubusercontent.com/notbs-org/.github/main/profile/en/order-file.webp)

[Tell us what you would need on the card](https://github.com/orgs/notbs-org/discussions).

## <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/assistant.svg" width="22" height="22" alt=""> Let it prepare, decide yourself

Drop a customer’s inquiry as a PDF on the assistant: if it contains article numbers and
quantities, the assistant prepares the quotation. It is only created when you confirm. This works
without an AI model, too; for free questions you connect your own.

Already using an AI program on your computer? It can read over MCP with your rights, and it cannot
change anything. What it reads goes to the model set up there. That is why the connection is off
until an administrator switches it on for the company.

See it in motion: [seven short videos](https://notbs.org/en/demos/#videos).

## <img src="https://raw.githubusercontent.com/notbs-org/.github/main/profile/people.svg" width="22" height="22" alt=""> Build with us

| Repository | Content |
|---|---|
| [core](https://github.com/notbs-org/core) | Business services (Rust), architecture, roadmap |
| [ui](https://github.com/notbs-org/ui) | Angular workspace with the assistant |
| [sdk](https://github.com/notbs-org/sdk) | Shared technical Rust libraries |
| [platform](https://github.com/notbs-org/platform) | Installation and operations |

Tell us how your business handles a customer ordering ten units when only six are
in stock. [Join the discussion](https://github.com/orgs/notbs-org/discussions) or
[contribute](https://github.com/notbs-org/core/blob/main/CONTRIBUTING.md).

You can also support our work through [GitHub Sponsors](https://github.com/sponsors/notbs-org).
