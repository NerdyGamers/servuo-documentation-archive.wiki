# Account System

**Namespace:** `Server.Accounting` **File:** `Server/Accounting/Account.cs` **Class:** `Account`, `Accounts`

The Account System manages player accounts, authentication, and character ownership. Each account can hold multiple characters and is stored in `Accounts/accounts.xml`.

---

## Overview

An `Account` contains:

- Login credentials (username + hashed password)
- Up to 7 characters (configurable)
- Account flags (banned, young, staff access level)
- IP access restrictions and login history

---

## Accounts Class

`Accounts` is a static accessor that provides global account lookup:

```csharp
// Find account by username
IAccount account = Accounts.GetAccount("username");

// Get the account of a PlayerMobile
Account acc = mobile.Account as Account;

// Get all accounts
foreach (IAccount acc in Accounts.GetAccounts())
{
    // ...
}
```

---

## Account Properties

| Property | Description |
|---|---|
| `Username` | Login name |
| `Length` | Number of characters on the account |
| `Count` | Active character count |
| `AccessLevel` | Player, Counselor, GM, Admin, etc. |
| `Banned` | Whether the account is banned |
| `Young` | Whether the account has new-player status |
| `TotalGameTime` | Cumulative time played |
| `LastLogin` | Timestamp of last login |
| `LoginIPs` | Array of IPs that have logged into the account |

---

## Access Levels

| AccessLevel | Description |
|---|---|
| `Player` | Normal player account |
| `Counselor` | Limited staff capabilities |
| `GameMaster` | Full GM commands |
| `Seer` | Story content creators |
| `Administrator` | Full server access |

```csharp
if (mobile.AccessLevel >= AccessLevel.GameMaster)
{
    mobile.SendMessage("You are a GM!");
}
```

---

## Adding Characters

Characters are added to accounts during character creation. The account stores references to the character's `Mobile` object.

```csharp
Account acc = mobile.Account as Account;
if (acc != null)
{
    // Iterate characters
    for (int i = 0; i < acc.Length; i++)
    {
        Mobile ch = acc[i];
        if (ch != null)
            Console.WriteLine(ch.Name);
    }
}
```

---

## Account File

Accounts are stored in XML at `Saves/Accounts/accounts.xml`. The file is written on world save and on account changes. The format includes hashed password, character serials, and access flags.

---

## See Also

- [[PlayerMobile]]
- [[Commands Overview]]
- [[Event System]]