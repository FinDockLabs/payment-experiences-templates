# Experience Cloud Donation Flows for Fundraising (NPC/EDU)
<!-- INSTALL_LINK:START -->
<a href="https://login.salesforce.com/packaging/installPackage.apexp?p0=04tP4000001iCPtIAM" target="_blank" rel="noopener noreferrer"><img alt="Install in a production or Developer org" src="https://img.shields.io/badge/Install-Production%20or%20Developer%20org-00A1E0?style=for-the-badge"></a>
<a href="https://test.salesforce.com/packaging/installPackage.apexp?p0=04tP4000001w4p3IAA" target="_blank" rel="noopener noreferrer"><img alt="Install in a sandbox" src="https://img.shields.io/badge/Install-Sandbox-6B7A8F?style=for-the-badge"></a>

Version 0.1.0-6 (production) · 1.0.0-6 (sandbox)
<!-- INSTALL_LINK:END -->

> **Compatibility:** Install only one template variant per org. See the [package compatibility notes](../../../README.md#package-compatibility).

This template contains Flow templates to help you get started with building digital payment experiences using Experience Cloud and FinDock Payment Experiences. The flows included are designed for Salesforce Fundraising (Nonprofit Cloud, Education Cloud):

* **Donation_Flow**: Screen flow with a multi-step donation process, includes setting Gift Tributes and covering transaction fees.
* **One_Screen_Donation_Flow**: Screen flow with a single donation step.

This template is meant to be customized and extended to fit specific use cases and requirements. For other options, see [Templates for FinDock Payment Experiences](https://github.com/FinDockLabs/payment-experiences-templates).

*Key features*
- Collect one-time and recurring donations
- Configurable amounts and frequencies
- Optional tribute and cover transaction fees

## Preview

![The donation flow on the [donation site](../donation-site/), styled as the fictional Canopy Gibbon Trust.](../../../docs/images/donation-site.png)

The donation flow on the [donation site](../donation-site/), styled as the fictional Canopy Gibbon Trust.

![The Donation Flow in Flow Builder: the payer's browser details, an example decision, gift tributes, the amount and details screens, the assignments for the contact, installment and gift commitment, and the Pay screen.](../../../docs/images/builder-donation-flow-fundraising.png)

The Donation Flow in Flow Builder: the payer's browser details, an example decision, gift tributes, the amount and details screens, the assignments for the contact, installment and gift commitment, and the Pay screen.

![The One Screen Donation Flow in Flow Builder: everything on one Pay screen.](../../../docs/images/builder-one-screen-donation-flow.png)

The One Screen Donation Flow in Flow Builder: everything on one Pay screen.

## Success and failure URLs

FinDock needs a success and a failure URL for every payment. Both flows use `https://www.example.com/success` and `https://www.example.com/failure` unless the page passes the optional `successUrl` and `failureUrl` inputs (the Lightning Out embed does). Replace the example URLs in the `Success_URL` and `Failure_URL` formulas with your own pages, e.g. the donation site's `https://<your-domain>.my.site.com/<prefix>/success` and `/failure`.

## Custom Gift Commitment fields

To set custom fields on the new Gift Commitment, add them to the `Assign custom GC fields` assignment in `Donation_Flow`.

## Prerequisites
- FinDock November 2026 or later is installed and configured.
- FinDock for Fundraising is installed and configured, and its source connector `FinDock-for-Fundraising` is active.
- At least one [payment extension](https://docs.findock.com/docs/payment-processors) is installed and configured.
- Digital Experiences is enabled in the org.


## Installation
1. Install the package using the link above.
2. Assign the **FinDockLabs Donation Flow Guest Access** permission set to your Experience Cloud site guest user. Also assign it to internal users who open the site while signed in to Salesforce: the flow only runs for users with access, so they see an access error instead of the form.
3. Complete the **FinDock Payer** permission set group assignment described in [Experience Cloud & Guest User Setup](https://github.com/FinDockLabs/payment-experiences-templates#experience-cloud--guest-user-setup).
4. Go to the donation Flow -> Payment Screen -> Payment Method Selection component and configure at least one payment method.
5. Configure the [payment intent](https://docs.findock.com/docs/payments/building-payment-experiences#using-pay-button-in-flows) (add at least success and failure URLs and verify the mapping matches your use case).
6. Activate your Flow.
7. Go to the Experience Cloud Administration -> Preferences -> enable "Allow guest users to access public APIs".
8. Add the Flow to your Experience Cloud site.

## Lightning Out

To run a flow on another website through Lightning Out 2.0, add these components to your Lightning Out app, besides the [Lightning Out flow container](../lightning-out-flow/) (`c-lightning-out-flow-container`) or your own wrapper. Lightning Out only loads components that are on the app's list: a missing one stops the flow with an unhandled fault. Publish the Lightning Out site after changing the list.

`Donation_Flow`:
- `c-amount-and-frequency`
- `c-currency-picker`
- `c-experience-progress-stages`
- `c-get-user-agent-info`
- `c-transaction-fee-opt-in`
- `cpm-pay-button`
- `cpm-payment-method-selector`

`One_Screen_Donation_Flow`:
- `c-amount-and-frequency`
- `c-currency-picker`
- `cpm-pay-button`
- `cpm-payment-method-selector`
