---
title: CJW-Apps ITAM — Data protection for schools and trusts
description: How CJW-Apps ITAM handles personal data under UK GDPR, for data protection officers in schools, trusts and businesses.
---

<p class="crumbs"><a href="../business/"><img class="crumb-icon" src="../assets/brand/cjw-business-icon.svg" alt="" width="18" height="18">Business</a> › <a href="./">CJW-Apps ITAM</a> › Data protection</p>

# CJW-Apps ITAM — Data protection

*CJW Apps · Last updated 1 December 2026*

For data protection officers in schools, multi-academy trusts and
businesses. In short: **ITAM runs on your own server and your data never
comes to us.** Your organisation is the data controller for everything
recorded in ITAM. CJW Apps never receives that data, so we are not your
data processor and no data processing agreement is needed.

## Where the data is kept

ITAM is installed on a Windows PC or server that you own and manage. Its
database, backups and log are stored there, in the folder you choose.
Colleagues on your network use it through their browser over an
encrypted (HTTPS) connection. There is no cloud service of ours and no
account with us.

## What personal data ITAM holds

| Data | Whose | Why |
|---|---|---|
| Name, email address and role | People who sign in to ITAM | To sign in and to limit what each person can see and change |
| Name, and where given department and location | Staff who have a device | To record who has each device |
| Name, year group and class only | Pupils who have a school-owned device (Education editions) | To record who has each device and any loan due dates |
| Who changed what, and when; sign-ins with the network address | People who sign in to ITAM | The change log, for accountability and security |
| Device user names and email addresses | Users of devices in Microsoft Intune or Google Workspace, if you connect them | Read from your own tenant to fill in who has each device |

ITAM holds no special category data and no pupil records beyond the
three fields above. You decide what is entered, who can see it and how
long it is kept; asset history can be kept for 1, 2 or 5 years, or for
ever.

## Security

- Passwords are stored only as salted, strongly hashed values; sign-in
  can also use your Microsoft or Google accounts.
- Staff in a trust can be limited to their own school, and costs can be
  hidden from people who do not need them.
- Saved network logins and the Microsoft and Google keys are encrypted
  with Windows' own data protection.
- Failed sign-ins lock the account for a while, and idle sessions sign
  out by themselves.
- Backups run on a schedule to a folder you choose, and can be restored
  from within ITAM.

## Outside services

ITAM only contacts an outside service when an administrator sets it up:

- **Microsoft and Google**, for sign-in and for reading devices from
  Intune or Google Workspace. ITAM changes nothing in either.
- **Lifecycle updates** (ITAM Pro and above): once a month ITAM downloads
  a signed list of hardware models' support dates from apps.cwink.com.
  Nothing about you or your devices is sent.
- **Microsoft Store** (Store version only), to check whether ITAM Pro is
  active.

Full details are in the [ITAM privacy policy](privacy.html).

## What CJW Apps holds

Only what is needed to sell and support the licence: the buyer's or
requester's name, email address and organisation, the edition and the
dates of each key, kept as described in the
[privacy policy](privacy.html#buying-the-download-version). Payments are
handled by Paddle.com, our Merchant of Record.

## Who we are

CJW Apps is the trading name of Colin Wink, a sole trader in the United
Kingdom. We are registered with the Information Commissioner's Office
(ICO) as a data controller, registration number **ZC316178**
([check the ICO register](https://ico.org.uk/ESDWebPages/Search)). If you
are unhappy with how we handle your information, please contact us first;
you can also complain to the [ICO](https://ico.org.uk/make-a-complaint/).

## Questions

Data protection officers can email
[{{ site.email }}](mailto:{{ site.email }}) with any question, or to
arrange a demo key to review ITAM before it is used.
