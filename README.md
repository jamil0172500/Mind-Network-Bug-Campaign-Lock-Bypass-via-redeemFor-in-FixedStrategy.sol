# 🛡️ Bug Bounty Finding: Mind Network Restaking Contracts

![Severity: High](https://img.shields.io/badge/Severity-High_/_Critical-red?style=for-the-badge)
![Status: Reported](https://img.shields.io/badge/Status-Reported_&_Fixing-yellow?style=for-the-badge)
![Language: Solidity](https://img.shields.io/badge/Language-Solidity-blue?style=for-the-badge)

## 📌 Overview
This repository contains the Proof of Concept (PoC) and detailed analysis for a critical **Business Logic Bypass** vulnerability discovered in the **Mind Network Restaking Contracts** (specifically in `FixedStrategy.sol` and `Strategy.sol`).

> **Project:** Mind Network (FHE Restaking Layer)
> **Target Asset:** `FixedStrategy.sol`
> **Vulnerability Type:** Missing Access Control / Business Logic Bypass

---

## 🚨 Vulnerability Summary
The `FixedStrategy.sol` contract implements a campaign mechanism designed to lock user funds during an active campaign. The developers correctly overrode the `quickWithdraw()` and `requestRedeem()` functions to revert if `isCampaignActive()` returns `true`.

However, the inherited `redeemFor()` function from the base `Strategy.sol` contract was **not overridden** to include this campaign check. 

As a result, a user with an existing, unlocked redeem request can call `redeemFor()` to withdraw their assets even while a new campaign is actively running.

---

## 💥 Impact
This vulnerability completely breaks the core mechanism of the campaign (which is designed to lock TVL). Any user who has a pending redeem request (submitted before the campaign started) can bypass the lock and drain their funds during an active campaign. This undermines the protocol's economic assumptions and defeats the purpose of the lock entirely.

---

## 🔍 Root Cause
The missing check in the `FixedStrategy.sol` file. The `redeemFor` function was left un-overridden:

```solidity
// FixedStrategy.sol
function quickWithdraw(uint256 assetAmount) public override {
    if (isCampaignActive()) revert NoWithdrawDuringCampaign(); // ✅ Blocked
    Strategy.quickWithdraw(assetAmount);
}

function requestRedeem(uint256 shareAmount) public override {
    if (isCampaignActive()) revert NoWithdrawDuringCampaign(); // ✅ Blocked
    Strategy.requestRedeem(shareAmount);
}

// ❌ redeemFor() is NOT overridden! It bypasses the campaign lock.
