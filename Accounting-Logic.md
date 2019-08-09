To sketch the intended architecture,  I will explain it from Top to Bottom. 

* Financial Reports: the financial reports such as the Balance Sheet are all based on ledgers. 
* Ledgers consist of accounts which could be one of the following 3 types: assets, liability, stockholder’s equity. An account has a unique number which often follow the same pattern and - much like old programming languages - these numbers have gaps of 100 to be able to add accounts when needed in a logical order.
* The ledger contains the total amounts of those accounts, whereas the daybooks consist of daybookpages(with a specific name and a corresponding total for that page), which consists of sheets (with a specific name and also a corresponding total for that sheet), which consists of journal entries. These journal entries are linked to an account, could be linked to a document (e.g. an invoice)or to a Company (debtor/creditor), have a description, a total amount, a vat percentage and the like. Often daybooks are also linked to accounts such as bank. However, this is not a necessity. 

Journal entries can be linked to debtors and creditors, which are companies. The main specification of our application will be:

➔ Table with all debtors, ability to create new debtors and delete, send reminders for open invoices

➔ Table with all creditors, ability to create new debtors and delete

➔ Recording Invoices

➔ Creating and sending Invoices

➔ Posting new journal entries in the correct daybooksheet

➔ Automating the posting processes via bank standard and the like

➔ Automating depreciation and other posts

➔ Downloading trial financial reports

➔ Having multiple businesses (in case of a holding) and thus multiple administrations

➔ Ending the bookkeeping year