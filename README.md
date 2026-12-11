# Better-future-backend
Guide deposit and everything in the platform 
BETTER FUTURE

Project README and Development Documentation

1. Project Overview

Better Future is a membership-based digital platform designed to provide members with account management, membership packages, referrals, deposits, withdrawals and order tracking.

The project aims to provide a professional, responsive and secure experience for members and administrators.

2. Official Project Links

- Members Website: https://better-futurenig.netlify.app/
- CEO Dashboard: https://ceodashboardng.netlify.app/
- Hosting: Netlify
- Currency: Nigerian Naira (₦)

3. Main Website Features

The members' website should provide:

1. Member registration and login.
2. ₦800 registration bonus.
3. Eleven membership package levels.
4. Package prices, durations and returns.
5. Active order tracking.
6. Deposit management.
7. Payment ID generation.
8. Receipt submission.
9. Withdrawal requests.
10. Bank account management.
11. Four-digit withdrawal PIN.
12. Referral centre.
13. Referral links and commission tracking.
14. Member profile.
15. Company information.

4. Referral System

The referral system should:

- Generate a unique referral link for each member.
- Automatically identify the referring member.
- Display invited members.
- Track active and inactive referrals.
- Calculate referral commissions according to approved rules.

5. Deposit and Withdrawal System

The platform should support:

Deposits

- Display available payment account details.
- Generate unique payment references.
- Allow receipt uploads.
- Record deposit requests.
- Allow administrators to verify or reject payments.

Withdrawals

- Collect member bank details.
- Require a withdrawal PIN.
- Record withdrawal requests.
- Allow administrators to approve or reject requests.
- Maintain transaction history.

6. Backend and Database

The backend must securely manage:

- Member accounts.
- Registration bonuses.
- Membership packages.
- Deposits.
- Withdrawals.
- Referral records.
- Transactions.
- Administrative activities.

The preferred direction is to investigate Netlify's available database and server-side functions, prioritising free-tier options.

No database integration should be considered complete until registration, login, deposits, withdrawals and administrative operations have been tested successfully.

7. CEO Dashboard

The CEO dashboard is a separate administrative interface.

It should eventually support:

- Viewing registered members.
- Managing member accounts.
- Viewing deposits.
- Verifying payment receipts.
- Approving withdrawal requests.
- Managing membership packages.
- Managing referrals and commissions.
- Viewing transaction records.
- Managing platform settings.

8. Security Requirements

Security is a priority.

- Never expose private API keys in public HTML or JavaScript.
- Validate financial transactions on the server.
- Protect administrative access.
- Hash passwords securely.
- Verify deposits before crediting member accounts.
- Prevent duplicate transactions.
- Maintain transaction logs.
- Protect members' personal and banking information.

9. Development Rules

Future developers must:

1. Preserve the existing Better Future website design and functionality.
2. Avoid removing previously requested features.
3. Avoid creating unnecessary replacement websites.
4. Maintain compatibility between the members' website and CEO dashboard.
5. Test every feature before deployment.
6. Document database changes.
7. Use free services where practical.
8. Ensure the project can be transferred to a new owner.

10. Current Development Status

The project has existing members' and CEO dashboard websites hosted on Netlify.

Backend integration and complete communication between both websites remain development priorities.

Features must be individually tested before being marked as completed.

11. Future Objective

The ultimate objective is to build Better Future into a fully functional, secure, professionally managed membership platform with reliable member services and administrative controls.

Project Name: Better Future

Primary Goal: A complete members' platform connected to a secure backend and CEO dashboard.

Development Priority: Complete the members' website integration before finalising the CEO dashboard.

---

End of README documentation.
