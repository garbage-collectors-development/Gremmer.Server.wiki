The Invoice Center has two functions:

* Recording invoices (from creditors)
* Creating invoices (and sending to debtors though mail)

Invoices are split into two categories: outgoing invoices and incoming invoices. Incoming invoices are linked to a creditor, whereas outgoing invoices are linked to a debtor.

An incoming invoice class contains a creditor number, invoice number, invoice date, maturity date, total amount, total vat, the amount paid and all invoice lines. An invoice line contains the total for that line, a description, an account type, vat.

We will add a few more properties to the incoming and outgoing invoices. The incoming invoices will go through a set of processes before it will be recorded as an expense payable in the bookkeeping. It must be approved by peers, which are mostly financial directors. Invoices won’t be eligible for payment unless they have approved it. Therefore, we will set up an Invoice Center. When an employee records an invoice there must be:

➔ An invoice number

➔ Invoice date

➔ Maturity date (there must be a setting so it will automatically be x amount of days after the invoice date, because many companies do not internally use the maturity date noted on the invoice as they have their own rules)

➔ Creditor (If one doesn't exist create it, must also be possible in the center itself)

➔ Total amount

➔ Vat percentage

Optionally, they also provide a file containing the actual invoice. This is mostly a pdf. At my work, their invoice center (called Document Center of visma.net) works by dragging all pdf files to the program, and then it is in a waiting room so to speak, waiting to be filled in  completely with all information. It also has some sort of OCR, but I don’t know how hard it would be for us to implement this.

It is also possible to choose which peers are eligible to accept the invoice (because some invoices mustbe accepted by someone else, for example the HR director must accept the HR invoices because the financial director doesn’t know about the invoice). Of course, we should allow to have default peers. After you filled in everything, you process it. The peers can now see their invoices to accept. If something is not filled in correctly, they can send it back to the invoice center of the employees and they must fill it incorrectly (so without losing the pdf and information). If there are other issues that must be discussed, they can create a discussion with other peers (managers mostly) about this document. It will be placed in a Rejected page. Therefore, in Java my class had the following properties for the incoming invoices.

Outgoing invoices do have an additional property, in most bookkeeping software called Rmd which stands for Reminder count. It indicates how many times an invoice has been reminded. Based on this, the reminder would look different (different message). 

The outgoing invoices do not have a similar system because the company doesn’t care if they unfortunately sent a wrong invoice because an employee fucked up. That doesn’t matter, or at least, it is not worth it to invest more time and money on that. Invoices therefore, are automatically sent to the customer (unless this setting is switched off) and the invoice should be able to be printed and saved in a lot of formats(min. requirement XML, XLS, XLSX, PDF, WORD).