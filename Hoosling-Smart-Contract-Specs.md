# Hoosling Smart Contract Repository

Welcome to the **Hoosling Smart Contract Repository**, which is responsible for managing the logic and functionalities of decentralized crowdfunding campaigns. This document outlines the core responsibilities, components, and features of the smart contracts.

---

## Purpose of the Repository

This repository handles all blockchain-related logic for the Hoosling platform. It is designed to:

- Enable **creators** to launch crowdfunding campaigns with specific goals.
- Allow **donors** to contribute to campaigns securely and transparently.
- Manage funds through a smart contract that guarantees the following:
  - **Funds are transferred to the creator only if the campaign is successful.**
  - **Donors can claim refunds if the campaign fails to meet its goal.**
- Ensure **security, transparency, and immutability** through blockchain technology.

---

## Key Features

### 1. Roles

The smart contracts define two main roles:

#### **Creator**
- Creates and manages crowdfunding campaigns.
- Receives funds automatically if the campaign reaches its funding goal.

#### **Donor**
- Contributes to campaigns by sending cryptocurrency.
- Can claim refunds if the campaign fails to meet its goal.

### 2. Functionalities

#### **For Creators**

**Create Campaigns:**
A creator can launch a new campaign by providing:
- **Campaign title**
- **Brief description**
- **Funding goal** in cryptocurrency
- **Duration** of the campaign (in days)
- **Wallet address** to receive funds if successful

The campaign data is stored immutably in the blockchain.

**Monitor Campaign Progress:**
- View total funds raised.
- See the percentage of the funding goal reached.
- Check the remaining time before the campaign ends.

**Campaign Closure:**
- If **successful**:
  - Funds are automatically transferred to the creator's wallet.
- If **failed**:
  - Funds remain locked for donors to claim refunds.

#### **For Donors**

**Explore Campaigns:**
Donors can browse active campaigns with the following details:
- **Title and description**
- **Funding goal** and progress bar
- **Remaining time**

A **"Donate"** button is provided for each campaign.

**Donate:**
Donors can send cryptocurrency to a campaign by:
- Specifying the amount to donate.
- Signing the transaction using their wallet.
- Receiving confirmation of the transaction.

**Refunds:**
If a campaign fails:
- Donors can claim refunds from the smart contract.
- The contract ensures only valid donors can withdraw their contributions.

---

## Technical Details

### Structs

```solidity
struct Campaign {
    uint id; // Unique ID of the campaign
    address creator; // Wallet address of the campaign creator
    string title; // Title of the campaign
    string description; // Brief description of the campaign
    uint goal; // Funding goal in cryptocurrency
    uint fundsRaised; // Total funds raised so far
    uint deadline; // Deadline for the campaign in Unix timestamp
    bool withdrawn; // Indicates if the funds have been withdrawn by the creator
}

struct Contribution {
    address donor; // Wallet address of the donor
    uint projectId; //Associates to an specific campaign
    uint amount; // Amount contributed by the donor
}
```

---

### Functions

#### **For Creators**

```solidity
function createCampaign(string memory _title, string memory _description, uint _goal, uint _duration) public {
    require(_goal > 0, "Goal must be greater than 0");
    require(_duration > 0, "Duration must be greater than 0");

    // Store campaign details in the contract
}
```

- **Purpose:** Allows a creator to launch a new campaign.
- **Inputs:**
  - `string _title`: Title of the campaign.
  - `string _description`: Description of the campaign.
  - `uint _goal`: Funding goal in cryptocurrency.
  - `uint _duration`: Campaign duration in seconds.
- **Validations:**
  - `_goal` must be greater than 0.
  - `_duration` must be greater than 0.
- **Output:**
  - Stores the campaign details immutably on the blockchain.

```solidity
function withdrawFunds(uint _campaignId) public {
    // Ensure only the creator can withdraw
    // Ensure the funding goal is met
    // Transfer funds to the creator's wallet
}
```

- **Purpose:** Allows the creator to withdraw funds if the campaign is successful.
- **Inputs:**
  - `uint _campaignId`: ID of the campaign.
- **Validations:**
  - Only the creator can withdraw.
  - The funding goal must have been reached.
  - The campaign must have ended (deadline passed).
  - Funds must not have been previously withdrawn.
- **Output:**
  - Transfers the funds to the creator's wallet.

#### **For Donors**

```solidity
function donate(uint _campaignId) public payable {
    require(msg.value > 0, "Donation amount must be greater than 0");
    // Record the donation in the contract
}
```

- **Purpose:** Allows donors to contribute funds to a campaign.
- **Inputs:**
  - `uint _campaignId`: ID of the campaign to donate to.
- **Validations:**
  - Campaign must be active (not ended).
  - Amount donated (`msg.value`) must be greater than 0.
- **Output:**
  - Records the contribution in the contract.

```solidity
function refund(uint _campaignId) public {
    // Verify campaign failed
    // Refund donor's contribution
}
```

- **Purpose:** Allows donors to claim refunds if the campaign fails.
- **Inputs:**
  - `uint _campaignId`: ID of the campaign.
- **Validations:**
  - Campaign must have failed (funding goal not reached).
  - Only valid donors can request refunds.
- **Output:**
  - Transfers the refund amount back to the donor.

---

### Events

```solidity
event CampaignCreated(uint indexed id, address indexed creator, uint goal, uint deadline);
event DonationReceived(uint indexed campaignId, address indexed donor, uint amount);
event FundsWithdrawn(uint indexed campaignId, address indexed creator, uint amount);
event RefundIssued(uint indexed campaignId, address indexed donor, uint amount);
```

1. **`CampaignCreated`**
   - Emitted when a new campaign is created.
   - **Details:**
     - Campaign ID
     - Creator address
     - Funding goal
     - Deadline

2. **`DonationReceived`**
   - Emitted when a donor contributes to a campaign.
   - **Details:**
     - Campaign ID
     - Donor address
     - Amount donated

3. **`FundsWithdrawn`**
   - Emitted when the creator withdraws funds from a successful campaign.
   - **Details:**
     - Campaign ID
     - Creator address
     - Amount withdrawn

4. **`RefundIssued`**
   - Emitted when a donor successfully claims a refund.
   - **Details:**
     - Campaign ID
     - Donor address
     - Amount refunded

---

### Considerations for Security

1. **Reentrancy Protection:**
   - Use the `Checks-Effects-Interactions` pattern to prevent reentrancy attacks during fund withdrawals and refunds.

2. **Minimum Donation Amount:**
   - Require that `msg.value > 0` to avoid spam transactions.

3. **Validation of Deadlines:**
   - Ensure that functions like `withdrawFunds` and `refund` respect the campaign deadline.

4. **Access Control:**
   - Use `require` statements to restrict certain functions (e.g., `withdrawFunds`) to the campaign creator.

---

### Testing Plan

#### Unit Tests

1. **`createCampaign`**
   - Campaign is created with correct details.
   - Function fails if `_goal` or `_duration` are invalid.

2. **`donate`**
   - Donation amount is added correctly to `fundsRaised`.
   - Contribution is recorded for the donor.
   - Function fails if the campaign is inactive or amount is zero.

3. **`withdrawFunds`**
   - Funds are transferred correctly to the creator.
   - Function fails if conditions (goal, deadline, etc.) are not met.

4. **`refund`**
   - Refunds are correctly issued to donors if the campaign fails.
   - Function fails if the donor has no contributions.

---

### Next Steps

1. Implement the smart contract logic in Solidity based on these specs.
2. Write unit tests using Hardhat to ensure all functionalities work as expected.
3. Integrate The Graph for advanced data queries (optional for backend).