# -entra-conditional-access-lab
implementation of a Zero Trust Identity framework using Microsoft Entra ID. This lab demonstrates the configuration of Conditional Access Policies (CAP) to enforce Multi-Factor Authentication (MFA) for guest users and secure organizational resources.
# Entra ID: Zero Trust Guest Access Implementation

## 🛡️ Project Overview
This lab demonstrates the practical application of **Zero Trust** principles using **Microsoft Entra ID**. The goal was to secure organizational resources by ensuring that any external guest user attempting to access company applications must satisfy a specific security challenge—**Multi-Factor Authentication (MFA)**.

## 📖 The Story (Scenario)
**The Problem:** Our organization frequently collaborates with external vendors and guest contractors. Previously, these guests could access shared resources using only a username and password. This created a significant security gap; if a guest's credentials were stolen, an attacker could easily pivot into our internal environment.

**The Solution:** I designed and deployed a Conditional Access Policy (CAP) named `CA-Guest-All-APPS-Req-MFA`. This policy acts as a gatekeeper: even if a guest has the correct password, they are blocked from all applications unless they provide a second form of verification.

![Policy Configuration Part 1](Screenshot%202026-04-29%20190006.png)
*Figure 1: Defining the Policy scope for all Guest and External users.*

![Policy Configuration Part 2](Screenshot%202026-04-29%20190039.png)
*Figure 2: Configuring Grant Controls to require Multi-Factor Authentication.*

## 🧪 Testing & Validation
1.  **Report-Only Mode:** Initially deployed the policy in [Report-only](https://entra.microsoft.com/#view/Microsoft_AAD_ConditionalAccess/PolicyBlade/policyId/8a73a09f-63b8-4f72-bac2-2d5be03f4465) state to monitor the impact on guests without blocking their work.
2.  **Log Analysis:** I reviewed the Policy Impact to verify that the policy would have triggered correctly for guest accounts.

![Sign-in Log Verification](Screenshot%202026-04-29%20190101.png)
*Figure 3: Entra ID logs confirming the policy successfully identifies and challenges guest login attempts.*

3.  **Enforcement:** Once validated, the policy is transitioned to "On," successfully enforcing MFA for all external identities.

## 🚀 Key Takeaways
* **Mitigated Identity Risks:** Effectively closed the gap on credential-based attacks for external accounts.
* **Operational Visibility:** Used Entra Sign-in logs to gain clear insight into external access patterns.
* **Zero Trust Maturity:** Successfully implemented the "Always Verify" pillar of a modern security architecture.
