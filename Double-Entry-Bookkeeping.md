This page will try to give you the necessary information to understand the design decisions that went into the project, and to provide an overview on the business domain.

# What's Double Entry Bookkeeping?

It's a method that accountants use to properly manage a business accounting.

The main use is as an error detection tool. There's two equations that must always be satisfied:
`Assets = Liabilities + Capital` and `Total Credit = Total Debit`

With Double Entry Bookkeeping, every credit in an account is followed by an debit in another. There's no value creation, otherwise the equations wouldn't balance.
> In Accounting, the industry, there's ways to create and destroy value, which is denoted by a company profit and loss, but for our case, which is to track transactions between accounts we'll ignore that.

In the Traditional Approach, which we're adopting here, there's three kinds of accounts:
- Real Account: Accounts to track capital
- Personal Account: This will be the account of people that does business with us.
- Nominal Account: Here you can track things like liabilities, assets, gain and loss.

But in practice, there's 6 kinds of accounts:
- Expenses
- Assets
- Drawings
- Liabilities
- Income
- Capital

To remember how debit and credit affect each account, remember this mnemonic:

**DEAD**: **D**ebit increases value of **E**xpenses, **A**ssets and **D**rawings

**CLIC**: **C**redit increases value of **L**iabilities, **I**ncome and **C**apital

# Bank Perspective

From the bank's perspective, all checking accounts are liabilities, and they increase in value when credited, and decrease in value when debited.

Why is that? Because when the client deposit an amount to the bank, it creates an obligation for the bank to have it ready for the client when they need to use, so it's a liability. The deposit transaction is a credit transaction to the Personal Account of the client, and a debit to a Nominal Account of the bank.

The type of the Nominal Account in the above case depends on context. Let's consider it an asset to simplify things. An asset account increases on debit, and decreases on credit.

What happens when the client transfers to another client? From the bank's perspective, the liability didn't change, it just moved to another client. So it's a debit on the Client A account (value decreases), a credit on a Nominal Account from the bank (value decreases, but creates an obligation to Client B), and then a debit on the Nominal Account from the bank (value increases) and a credit on the Client B account (value increases).

Notice that after all that, `Asset = Liabilities + Capital` always? (Our Capital is 0 in these examples)

If having to go through a Nominal Account sounded a little weird to you, refer to the [Database Model](https://github.com/gugahoa/bank_accounting/blob/master/CONTRIBUTING.md#database-model). The simple explanation is that separating Personal Account from Nominal Account is to adopt the same language from the business domain on our software, to prevent miscommunication because of engineers using a different vocabulary from the rest of the company.

The trade-off here is that instead of the transaction being debit the Client A account and credit the Client B account directly, we have to pass through a Nominal Account in the middle. Overall this trade-off could be for the best, as closing a Ledger on all transactions between clients could mean making a select where the Nominal Account is for example "Bank Cash Liability".