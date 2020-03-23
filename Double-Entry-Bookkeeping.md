This page will try to give you the necessary information to understand the design decisions that went into the project, and to provide an overview of the business domain.

<!--ts-->
  * [Double Entry Bookkeeping](#double-entry-bookkeeping)
  * [Table of Contents](#table-of-contents)
  * [What's Double Entry Bookkeeping](#whats-double-entry-bookkeeping)
  * [Bank Perspective](#bank-perspective)
    * [Classifying Checking Accounts](#classifying-checking-accounts)
    * [Deposit to Checking Accounts](#deposit-to-checking-accounts)
    * [Transfer between Checking Accounts](#transfer-between-checking-accounts)
    * [Applying a fee](#applying-a-fee)
    * [Why is Bank Cash a liability and not an asset?](#why-is-bank-cash-a-liability-and-not-an-asset)
  * [Conclusion](#conclusion)
<!--te-->


# What's Double Entry Bookkeeping?
It's a method that accountants use to properly manage a business accounting.

The main use is as an error detection tool. In the Accounting world, two equations that must always be satisfied:
`Assets = Liabilities + Capital` and `Total Credit = Total Debit`

With Double Entry Bookkeeping, every credit in an account is followed by a debit in another. There's no value creation, otherwise, the equations wouldn't balance.
> In Accounting, the industry, there are ways to create and destroy value, which is denoted by a company profit and loss, but for our case, which is to track transactions between accounts we'll ignore that.

In the Traditional Approach, which we're adopting here, there are three kinds of accounts:
- Real Account: Accounts to track capital
- Personal Account: This will be the account of people that does business with us.
- Nominal Account: Here you can track things like liabilities, assets, gain and loss.

But in practice, there are 6 kinds of accounts:
- Expenses
- Assets
- Drawings
- Liabilities
- Income
- Capital

To remember how debit and credit affect each account, remember this mnemonic:

**DEAD**: **D**ebit increases the value of **E**xpenses, **A**ssets, and **D**rawings

**CLIC**: **C**redit increases value of **L**iabilities, **I**ncome and **C**apital

# Bank Perspective
Let's adopt the Bank Perspective to better understand how some operations will be inserted into the Double Entry Bookkeeping system.

## Classifying Checking Accounts

From the bank's perspective, all checking accounts are liabilities, and they increase in value when credited, and decrease in value when debited.

Why is that? Because when the client deposits an amount to the bank, it creates an obligation for the bank to have it ready for the client when they need to use it, so it's a liability.

## Deposit to Checking Accounts

Let's see how the deposit transaction would play out:
```
C - Client A Checking - $50
D - Bank Cash Liability - $50
```

Bank Cash Liability is a Nominal Account. Remember from the mnemonic **CLIC**, that a liability account decreases value on debit and increases value on credit. So the value in the Client A Checking increased in value.

## Transfer between Checking Accounts

Strictly speaking, the liability didn't change when there's a transfer between checking accounts, it just moved addresses.

 The transaction would play out like this:
```
D - Client A Checking - $50
C - Bank Cash Liability - $50

D - Bank Cash Liability - $50
C - Client B Checking - $50
```

So it's a debit on the Client A Checking, a credit on Bank Cash Liability. The value on the Client A Checking decreased, and the value on Bank Cash Liability increased. But this transaction comes with the obligation that the bank will transfer the money to Client B. So there's a debit on Bank Cash Liability and a credit on the Client B Checking.

## Applying a fee

When applying a fee to a withdraw, we're moving money to an income Nominal Account. Let's say that every month we apply a fee to all accounts. The transaction would look like:
```
D - Client A Checking - $1
C - Bank Fee Revenue - $1
```

Remember from **CLIC**: Credit increases income value. So it's a debit on Client A Checking and a credit on Bank Fee Revenue.

## Why is Bank Cash a liability and not an asset?

The way to classify accounts is context-dependent, so don't fret over it. If we follow Brazil's "Manual de Contabilidade Societária", 3rd edition, Section 2.4.3, it would be a liability.

# Conclusion
We're not exploring all facets of Bank Accounting using Double Entry Bookkeeping in this page, as it  would start to get increasingly complex for the problem at hand. I believe that all that is written here is enough to be able to grasp why some design decisions were made, and how to improve upon the model and code herein.

***
> Note: If having to go through a Nominal Account sounded a little weird to you, refer to the [Database Model](https://github.com/gugahoa/bank_accounting/blob/master/CONTRIBUTING.md#database-model). The simple explanation is that separating Personal Account from Nominal Account is to use the same language from the business domain on our software, this prevents miscommunication because engineers are using a different vocabulary from the rest of the company.