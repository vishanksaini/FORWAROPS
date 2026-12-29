# Step 7: Data Strategy and Data Model (draft)

## Questions the data must answer
1. Where and why do quotations fail to convert?
2. Where does the sales funnel lose visibility?
3. What process and capacity would take monthly bookings from 30 to 200 without breaking?

## Architecture direction
One central relational database, organised by domain (Sales, Pricing, Bookings, Finance) with shared Customer, Employee, Trade Lane and Commodity data. A modular monolith is the proposed design if an application is built later.

## Record ownership (proposed)
| Records | Owner |
|---|---|
| Leads, enquiries | Sales |
| Rates, quotations | Pricing (named owner to be confirmed) |
| Bookings, shipments | Operations |
| Revenue, costs, collections | Accounts |

Access is role based. Managers review exceptions.

## Mandatory fields
At entry: enquiry ID, date, salesperson, lane, commodity, and a lead ID or customer ID. At closure: outcome, plus lost reason if lost.

## Identity rule (agreed direction)
A customer ID belongs to a company we have already worked with. One lead can raise many enquiries. A prospect's enquiry carries a lead ID; an existing customer's carries a customer ID.

## Conversion definitions
- Lead conversion: unique new leads with at least one booking / qualified new leads.
- Enquiry conversion: won enquiries / quoted enquiries (reported separately for new and existing).

## Dashboard approach
Agree KPIs in Excel first. Move to Power BI when manual refresh, multiple users or data volume become a problem.
