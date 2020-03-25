This page will try to give you the necessary information to understand the design decisions that went into the project, and to provide an overview of the business domain.

# Table of Contents
<!--ts-->
  * [Double Entry Bookkeeping](#double-entry-bookkeeping)
  * [Table of Contents](#table-of-contents)
  * [What's Double Entry Bookkeeping](#whats-double-entry-bookkeeping)
    * [How to classify accounts?](#how-to-classify-accounts)
  * [Bank Perspective](#bank-perspective)
    * [Classifying Checking Accounts](#classifying-checking-accounts)
    * [Deposit to Checking Accounts](#deposit-to-checking-accounts)
    * [Transfer between Checking Accounts](#transfer-between-checking-accounts)
    * [Applying a fee](#applying-a-fee)
    * [Why is Bank Cash a liability and not an asset?](#why-is-bank-cash-a-liability-and-not-an-asset)
  * [Conclusion](#conclusion)
<!--te-->


# What's Double Entry Bookkeeping?
It's a method that accountants use to properly manage business accounting.

The main use is as an error detection tool. In the Accounting world, two equations that must always be satisfied:
`Assets = Liabilities + Capital` and `Total Credit = Total Debit`

With Double Entry Bookkeeping, every credit in an account is followed by a debit in another. There's no value creation, otherwise, the equations wouldn't balance.
> In Accounting, the industry, there are ways to create and destroy value, which is denoted by a company profit and loss, but for our case, which is to track transactions between accounts we'll ignore that.

In the Traditional Approach, which we're adopting here, they separate accounts in three overarching types to reason about debit and credit:
- Real Account: Accounts to track capital
- Personal Account: This will be the account of people that does business with us.
- Nominal Account: Here you can track things like liabilities, assets, gain and loss.

In practice, there are 6 kinds of accounts, that further classifies the three overarching types:
- Expenses
- Assets
- Drawings
- Liabilities
- Income
- Capital

To remember how debit and credit affect each account, remember this mnemonic:

**DEAD**: **D**ebit increases the value of **E**xpenses, **A**ssets, and **D**rawings

**CLIC**: **C**redit increases value of **L**iabilities, **I**ncome and **C**apital

## How to classify accounts?
Classifying the kind of each account is highly context-dependent. It can even change from country to country. If you're from Brazil and want to learn more about this, I recommend reading Section 2.4 from "Manual de Contabilidade Societária", 3rd edition.

The most important thing right now is to understand **DEADCLIC** to know when debit increases an account value (and credit decreases) and when credit increases an account value (and debit decreases).

# Bank Perspective
Let's adopt the Bank Perspective to better understand how some operations will be inserted into the Double Entry Bookkeeping system.

## Classifying Checking Accounts

Checking Accounts are the Bank Client's accounts.
Using the Traditional Approach, a Checking Account is a type of Personal Account, as they're accounts from people that the bank does business with.

When a client deposits an amount to the bank, it creates an obligation for the bank to have it ready for the client when they need to use it. With that context in mind, then Checking Accounts are a liability to the bank.

Remember **CLIC**: Credit increases the value of **Liabilities**, Income and Capital. So a credit on a Checking Account increases its value.

## Deposit to Checking Accounts

Let's see how the deposit transaction would play out:
```
Credit - Client A Checking - $50
Debit - Bank Cash Asset - $50
```

Bank Cash Asset is a Nominal Account, owned by the Bank.

Here there's a credit being made to Client A Checking in the value of $50 and debit being made to Bank Cash Asset in the value of $50.

Remember from the mnemonic **DEADCLIC**, that a liability account increases value on credit and decreases value on debit and an asset account increases value on debit and decreases on credit.

So the value in Client A Checking increased in value and Bank Cash Asset increased in value.

## Transfer between Checking Accounts

Strictly speaking, the liability doesn't change when there's a transfer between checking accounts, it just moves addresses.

 The transaction would play out like this:
```
Debit - Client A Checking - $50
Credit - Bank Cash Asset - $50

Debit - Bank Cash Asset - $50
Credit - Client B Checking - $50
```

So it's a debit on Client A Checking, a credit Bank Cash Asset. The value on Client A Checking and Bank Cash Asset decreased. However this transaction comes with the obligation that the bank will transfer the money to Client B. So there's a debit on Bank Cash Asset and a credit on Client B Checking.

> Note: If having to go through a Nominal Account sounded a little weird to you, refer to the [Database Model](https://github.com/gugahoa/bank_accounting/blob/master/CONTRIBUTING.md#database-model) and [Nominal Account and Personal Account](https://github.com/gugahoa/bank_accounting/blob/master/CONTRIBUTING.md#nominal-account-and-personal-account). The simple explanation is that separating Personal Account from Nominal Account is to use the same language from the business domain on our software, this prevents miscommunication because engineers are using a different vocabulary from the rest of the company.

> Note 2: If going through an asset Nominal Account instead of a liability Nominal Account doesn't make sense to you, refer to [Why do transfers go through an Asset Nominal Account, instead of a Liability?](https://github.com/gugahoa/bank_accounting/blob/master/CONTRIBUTING.md#why-does-transfers-go-through-an-asset-nominal-account-instead-of-a-liability)

## Applying a fee

When applying a fee to a withdraw, we're moving money to an income Nominal Account. Let's say that every month we apply a fee to all accounts. The transaction would look like:
```
Debit - Client A Checking - $1
Credit - Bank Fee Revenue - $1
```

Remember from **CLIC**: Credit increases income value. So it's a debit on Client A Checking and a credit on Bank Fee Revenue.

# Conclusion

After reading this page, you should come out with enough context to reason about why some design decisions were made, and what the future for this system looks like.