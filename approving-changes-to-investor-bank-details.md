Source: https://1494labs.com/approving-changes-to-investor-bank-details/

# How Do You Control Changes to Investor Bank Details?

Changes to investor bank details go through an approval workflow, and a second person has to approve each change. The investor screen masks the stored details, and revealing them requires a separate permission.

## What the Product Does

- Investor bank details have a change-and-approval workflow. Account details are masked in the investor screen; revealing them requires permission. Approved details supply the bank information used in notices.

- Investor records carry the investor identity and linked legal party. The party record holds legal name, entity type and tax details, giving the investor account a recorded legal identity for accounting and reporting.

- Capital call notices are available as PDFs through the API. The notice carries the investor's amount, due date and wire instructions from approved bank details, for the accounting team's call-notice process.

- Distribution notices are available as PDFs through the API. Each notice belongs to a recorded distribution and provides the investor-facing document for that cash event.

## Related Questions

### Can I keep the investor's legal and tax identity with the account?

Yes. The investor links to a legal party record. Legal name, entity type and tax ID are entered with that party and remain linked to the investor's accounting record.

### Can I retrieve a capital call notice through the API?

Yes. The capital call notice endpoint returns a PDF with the investor's amount, due date and wire instructions. Wire instructions come from approved bank details. The notice is retrieved through the API.

### Can I retrieve an investor distribution notice?

Yes. The distribution notice endpoint returns the PDF for a recorded distribution. It provides the investor-facing notice for that distribution through the API.

### Are changes to investor bank details approved?

Yes. Bank-detail changes require a second person's approval. The investor screen masks the stored details, and revealing them requires a separate permission. Notices use the approved bank details.

## Related Accounting Pages

- [Capital Call and Distribution Software](https://1494labs.com/capital-call-and-distribution-software/)

- [How Do You Track Unfunded Commitments by Investor and Fund?](https://1494labs.com/unfunded-commitments-by-investor-and-fund/)

- [Buyer Questions](https://1494labs.com/buyer-questions/)

- [Fund Accounting Glossary](https://1494labs.com/glossary/)

- [Capabilities and Status](https://1494labs.com/capabilities/)

## Request a Demo

Tell us which funds, structures and accounting terms you need to review.

[Request a demo](https://1494labs.com/?segment=pevc#contact)
