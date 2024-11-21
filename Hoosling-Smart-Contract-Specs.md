# Hoosling Smart Contract Repository

Welcome to the **Hoosling Smart Contract Repository**, which is responsible for managing the logic and functionalities of decentralized crowdfunding campaigns. This document outlines the core responsibilities, components, and features of the smart contracts.

---

## Purpose of the Repository

This repository handles all blockchain-related logic for the Hoosling platform. It is designed to:

- Enable creators to launch crowdfunding campaigns with specific goals.
- Allow donors to contribute to campaigns securely and transparently.
- Manage funds through a smart contract that guarantees the following:
  - Funds are transferred to the creator only if the campaign is successful.
  - Donors can claim refunds if the campaign fails to meet its goal.
- Ensure **security, transparency, and immutability** through blockchain technology.

---

## Key Features

### 1. Roles

The smart contracts define two main roles:

#### Creator:
- Creates and manages crowdfunding campaigns.
- Receives funds automatically if the campaign reaches its funding goal.

#### Donor:
- Contributes to campaigns by sending cryptocurrency.
- Can claim refunds if the campaign fails to meet its goal.

---

### 2. Functionalities

#### **For Creators**

##### Create Campaigns:
A creator can launch a new campaign by providing:
- Campaign title.
- Brief description.
- Funding goal in cryptocurrency.
- Duration of the campaign (in days).
- Wallet address to receive funds if successful.

The campaign data is stored immutably in the blockchain.

##### Monitor Campaign Progress:
- View total funds raised.
- See the percentage of the funding goal reached.
- Check the remaining time before the campaign ends.

##### Campaign Closure:
- **If successful**:
  - Funds are automatically transferred to the creator's wallet.
- **If failed**:
  - Funds remain locked for donors to claim refunds.

---

#### **For Donors**

##### Explore Campaigns:
Donors can browse active campaigns with the following details:
- Title and description.
- Funding goal and progress bar.
- Remaining time.
- A "Donate" button is provided for each campaign.

##### Donate:
Donors can send cryptocurrency to a campaign by:
- Specifying the amount to donate.
- Signing the transaction using their wallet.
- Receiving confirmation of the transaction.

##### Refunds:
If a campaign fails:
- Donors can claim refunds from the smart contract.
- The contract ensures only valid donors can withdraw their contributions.

