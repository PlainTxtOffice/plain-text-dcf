---
last_updated: 2026-12-09
version: 5.6.1
product_versions:
  ios: "1.2.0"
  android: "1.2.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

PlainTextDCF is a discounted cash flow (DCF) calculator. You enter a company's
latest free cash flow to the firm (FCFF), how fast you expect it to grow, a
discount rate, and a few balance-sheet figures. The app estimates enterprise
value, equity value, and value per share, and shows a yearly forecast table. It
uses the standard
[FCFF valuation method described by Aswath Damodaran at NYU Stern](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/lectures/fcff.html).

A paid **Premium** subscription adds analysis tools: a WACC calculator
for the discount rate, a comparison with a share price, a reverse DCF, a
sensitivity grid, a mid-year and an exit-multiple model, saved valuations, and
CSV export.

PlainTextDCF is for investors, students, and analysts who want to try
valuation assumptions on a phone or tablet. Results are estimates from your
assumptions, not price predictions or investment advice.

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/Dcf.swift [Dcf.calculate] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DcfReport.swift [DcfReport.estimateNote] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DcfAnalysis.swift [DcfAnalysis] -->
<!-- Verified from: platform/ios/PlainTextDCF/Application/RunLibrary.swift [RunLibrary] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/Dcf.kt [Dcf.calculate] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/DcfAnalysis.kt [DcfAnalysis] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/application/RunLibrary.kt [RunLibrary] -->

On both platforms the calculator needs no purchase. **Premium** is a paid
monthly or yearly auto-renewing subscription, sold through the App Store on iOS
and Google Play on Android, that unlocks the analysis tools above.

| Platform | Interface | Version |
| --- | --- | --- |
| iOS (iPhone and iPad) | Touch app | 1.0.0 |
| Android | Touch app | 1.0.1 |

<!-- Verified from: platform/ios/PlainTextDCF.xcodeproj/project.pbxproj [MARKETING_VERSION, TARGETED_DEVICE_FAMILY] -->
<!-- Verified from: platform/ios/PlainTextDCF/Application/SubscriptionAccess.swift [SubscriptionProducts] -->
<!-- Verified from: platform/android/app/build.gradle.kts [versionName, SUBSCRIPTION_BASE_PLANS] -->

## Installation and Setup

### Check System Requirements

| Platform | Requirement |
| --- | --- |
| iOS | iPhone or iPad with iOS 26.4 or later |
| Android | Android 8.0 or later, with Google Play |

Buying, restoring, and checking a subscription need an internet connection to
the App Store or Google Play.

<!-- Verified from: platform/ios/PlainTextDCF.xcodeproj/project.pbxproj [IPHONEOS_DEPLOYMENT_TARGET] -->
<!-- Verified from: platform/android/app/build.gradle.kts [minSdk] -->

### Install PlainTextDCF

On Android, install the app from
[Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.plaintextdcf).

Once installed, the app appears as **PlainTextDCF** in the Android app
launcher. Its identifier is `com.plaintxtoffice.plaintextdcf` on both
platforms. On Android, the app requests no storage, contacts, or location
permissions; the Google Play billing library adds billing and internet access.

<!-- Verified from: platform/ios/PlainTextDCF.xcodeproj/project.pbxproj [PRODUCT_BUNDLE_IDENTIFIER, INFOPLIST_KEY_CFBundleDisplayName] -->
<!-- Verified from: platform/android/app/build.gradle.kts [applicationId] -->
<!-- Verified from: platform/android/app/src/main/res/values/strings.xml [app_name] -->
<!-- Verified from: platform/android/app/src/main/AndroidManifest.xml -->

### Subscribe

The calculator needs no purchase, and a subscription unlocks **Premium**. Each
plan shows its price and billing period as the store supplies it.

1. Open the Premium offer: tap **Get Premium** in the **Options** menu, or any
   control marked with a lock and **Premium**.
1. Choose the monthly or yearly plan. On iOS, tap **Premium Monthly** or
   **Premium Yearly**. On Android, tap its **Subscribe** button, which shows the
   price and period, such as `Subscribe · $2.99 every month`.
1. Confirm the purchase in the App Store or Google Play sheet.

The offer closes and the Premium tools unlock. If a purchase needs approval,
such as Ask to Buy on iOS or a pending payment on Android, the unlock happens
once it is approved or paid.

To change plans on iOS, use **Manage Subscription**; the App Store switches
between the monthly and yearly plans. On Android, cancel the current plan in
Google Play, then subscribe to the other after the paid period ends. While any
plan is active, Android's **Subscribe** buttons stay disabled.

<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfScreen.swift [DcfScreen.store] -->
<!-- Verified from: platform/ios/PlainTextDCF/Application/SubscriptionAccess.swift [completePurchase] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/PremiumOffer.kt [PremiumOfferView.render, PremiumOfferView.showPlans] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [accessChanged] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/application/SubscriptionAccess.kt [SubscriptionState.canSubscribe] -->

### Restore a Subscription

If you already subscribed, for example on another device or before
reinstalling, restore it instead of buying again.

1. Open PlainTextDCF.
1. Tap **Restore Purchases** (**Restore purchases** on Android) in the
   **Options** menu or on the Premium offer.

On iOS, the App Store may ask you to sign in. If no subscription is found, the
Premium offer opens and shows
`No active PlainTextDCF Premium subscription was found for this Apple Account.`
On Android, without an active subscription the Premium offer opens and shows
what Google Play reported.

<!-- Verified from: platform/ios/PlainTextDCF/Application/SubscriptionAccess.swift [restore] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [restore] -->

## Starting the Program

### Start PlainTextDCF

Tap **PlainTextDCF** on the Home Screen or in the app launcher. The DCF form
opens at once.

On iOS, a Premium subscription is checked from App Store records kept on the
device, so Premium keeps working offline until the subscription period ends.
On Android, the app asks Google Play each time the screen opens and keeps no
record of its own, so the Premium tools need Google Play to confirm the
subscription. The calculator works without it.

<!-- Verified from: platform/ios/PlainTextDCF/PlainTextDCFApp.swift [PlainTextDCFApp] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfScreen.swift [DcfScreen.content] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [onStart, isPremium] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/application/SubscriptionAccess.kt [SubscriptionAccess.refresh] -->

### Quit PlainTextDCF

The app has no quit command. Leave it as you leave any app. The form is kept as
you left it and returns the next time you open the app.

<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfScreen.swift [DcfScreen.storeDraft, DcfScreen.loadDraft] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [storeDraft, onStop] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfApplication.kt [onCreate] -->

## Getting Around

The app has one main screen: the DCF form, with a **Name** field at the top,
**Forecast**, **Balance sheet**, **Market**, and **Model** sections, and
**Calculate DCF**. **Calculate DCF** stays at the bottom of the screen however
far the form is scrolled, and calculating scrolls the form to the **Result**.
The **Saved Valuations** button at the top left on iOS, or **Saved** at the top
right on Android, opens the list of valuations saved on the device.

The Premium tools are shown in place whether or not you subscribe. Without
Premium each one shows a lock and the word **Premium**, and tapping it opens the
Premium offer: what Premium adds, one button per plan, the renewal terms, and
**Restore Purchases**. On iOS the offer also links to the terms of use and
privacy policy; close it with the button at its top right. On Android, close it
with **Close**.

Account and help commands are in these places:

| Platform | Where | Commands |
| --- | --- | --- |
| iOS | **Options** (**⋯**) menu at the top right | **Get Premium** (without Premium), **New Valuation**, **Save Valuation** (with Premium), **User Guide**, **Restore Purchases**, **Manage Subscription**, **Send Feedback**, **Privacy Policy** |
| iOS | Top left of the screen | **Saved Valuations** |
| Android | **Options** (**⋮**) menu at the top right | **Get Premium** (without Premium), **New valuation**, **Save valuation** (with Premium), **User Guide**, **Restore purchases**, **Manage subscription**, **Send feedback**, **Privacy policy** |
| Android | Top right of the screen, beside **Options** | **Saved** |

<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfScreen.swift [DcfScreen.toolbarContent] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [topBar, showOptions] -->

### Find Help

Tap the name of an input on the form, such as **High-growth rate** or **Fade
years**, to see a short definition in a popup. The names have a dotted
underline. Tap anywhere else to close the popup. Tapping the value, or the
space beside or below it, still starts editing. With Premium, **Discounting**
and **Terminal value** under **Model** show definitions the same way.

**User Guide** opens a page inside the app that
explains the model and its formulas, works through the **Load Example** values
step by step, describes each Premium tool, and defines the terms the form
uses. Close it with **Done** on iOS or the back arrow on Android. For anything
else, use **Send Feedback** (**Send feedback** on
Android); see [Send Feedback](#send-feedback).

## Everyday Tasks

### Value a Company

This needs no purchase on either platform. Use one currency and one scale for
every amount: if amounts are in millions, enter shares in millions too.

1. Fill in the **Forecast** section:

   | Field | What to enter |
   | --- | --- |
   | Latest annual FCFF | The most recent year's free cash flow to the firm, before debt payments. Must be positive. |
   | High-growth rate | Yearly growth during the high-growth years, in percent. |
   | High-growth years | A whole number from 1 to 30. Starts at 5. |
   | Fade years | A whole number from 0 to 30. Starts at 0. Use 0 for no fade. |
   | Terminal growth | Growth that continues forever after the forecast, in percent. Must be below the discount rate. |
   | Discount rate (WACC) | The weighted average cost of capital, in percent. |

1. Fill in the **Balance sheet** section:

   | Field | What to enter |
   | --- | --- |
   | Cash & non-operating assets | Cash and other assets the forecast does not cover. Starts at 0. |
   | Debt & senior claims | Debt and other claims ranked ahead of shareholders. Starts at 0. |
   | Diluted shares | The share count, including options and convertibles. Must be above zero. |

   With **Premium**, tap **Look up diluted shares** and enter the ticker. The
   lookup uses the latest period with a reported US-GAAP weighted-average
   diluted share count in an SEC Form 10-Q or 10-K, including amendments. Review
   the company, reporting period and filing, then choose the scale of your cash
   flows before applying the value. For example, 125,000,000 shares becomes 125
   when amounts are in millions. You can also enter shares manually.

1. Optionally type a **Name**. With Premium you can also type a
   **Share price** and choose the **Model** conventions; see
   [Compare with a Share Price](#compare-with-a-share-price) and
   [Choose the Model Conventions](#choose-the-model-conventions). You can also
   build the discount rate instead of typing it; see
   [Calculate WACC](#calculate-wacc).

1. Tap **Calculate DCF**.

Type numbers with a decimal point. A leading `+` or `-` is allowed. The amount
fields (**Latest annual FCFF**, **Cash & non-operating assets**, **Debt &
senior claims**, **Diluted shares**, and **Share price**) group their thousands
with commas as you type, so `1234567.5` shows as `1,234,567.5`. Other fields
accept commas that group thousands too. Rates are percentages, so type `8` for
8%.

The result shows the **Estimated value per share** in large type, then
**Equity value**, **Enterprise value**, **PV of forecast**, **Terminal value**,
**PV of terminal value**, and the **Yearly forecast** table with each year's
growth, FCFF, and present value (**PV**). Amounts show two decimal places with
comma grouping. Changing any field clears the result until you calculate again.

A **Value breakdown** section also shows **Terminal share of value**,
the part of enterprise value that comes from the terminal value, and a
cross-check: the **Implied exit multiple** (terminal value divided by the final
year's FCFF) or, with an exit multiple, the **Implied terminal growth**. A
**Sensitivity** section follows, which is part of Premium; see
[Read the Sensitivity Grid](#read-the-sensitivity-grid).

If a value cannot be used, a message explains what to fix; see
[Troubleshooting](#troubleshooting). It appears above **Calculate DCF**; on
iOS in red with a warning symbol.

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DcfFields.swift [DcfField, DcfFields.decimal, DcfFields.parse] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfForm.swift [DcfForm] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfReportView.swift [DcfReportView] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/DcfFields.kt [DcfField] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/DcfForm.kt [DcfForm] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/DcfReportView.kt [DcfReportView.show] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [calculateBar, render] -->

### Try the Example

Tap **Load Example** at the top of the
**Forecast** section, then **Calculate DCF**. The example fills in FCFF 100,
high growth 5% for 5 years, 5 fade years, terminal growth 2%, a discount rate
of 10%, cash 50, debt 200, and 10 diluted shares. Loading the example replaces
what you typed. The example also fills in a share price of 120 and an exit
multiple of 12 for the Premium tools; the exit multiple is used only when
**Terminal value** is set to **Exit multiple**.

<!-- Verified from: platform/ios/PlainTextDCF/Application/Workspace.swift [Workspace.example] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/application/Workspace.kt [Workspace.EXAMPLE] -->

### Understand the Model

The model is a two-stage FCFF valuation with end-of-year cash flows:

1. Starting from the latest annual FCFF, each high-growth year grows the cash
   flow by the high-growth rate.
1. Over the fade years, growth steps down by equal amounts each year, reaching
   terminal growth in the last fade year. With 0 fade years, growth stays at
   the high-growth rate for the whole forecast.
1. Each forecast year's cash flow is discounted by the discount rate for the
   number of years since today.
1. The terminal value is the last forecast year's cash flow grown once more by
   terminal growth, divided by the discount rate minus terminal growth. It is
   discounted from the end of the forecast.
1. Enterprise value is the present value of the forecast plus the present value
   of the terminal value.
1. Equity value is enterprise value plus cash and non-operating assets, minus
   debt and senior claims. Value per share is equity value divided by diluted
   shares.

If debt and claims exceed the modeled value, equity value and value per share
are negative, and the result adds
`Claims exceed modeled value; not a tradable price.`

The model does not cover a negative starting cash flow, different growth rates
for each year, or a share count that changes over time. It has no editable
spreadsheet cells. Without Premium it also has no mid-year discounting, saved
valuations, or sensitivity tables; Premium adds those, as the next sections
describe.

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/Dcf.swift [Dcf.calculate, Dcf.growthRate] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DcfReport.swift [DcfReport.negativeEquityNote] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/Dcf.kt [Dcf.calculate] -->

### Calculate WACC

**Paid: Premium, not yet released.** You can always type the
**Discount rate (WACC)** yourself. With Premium, the app can calculate it from
the cost of equity, the cost of debt, and how the company is financed.

1. Tap **Calculate WACC** under the discount rate.

1. Fill in the **Cost of equity** section:

   | Field | What to enter |
   | --- | --- |
   | Risk-free rate | The yield on a long-term government bond, in percent. |
   | Beta | How strongly the stock moves with the market; 1 moves with it. |
   | Equity risk premium | The extra return investors expect from stocks over the risk-free rate, in percent. |
   | Additional premium | Any further premium, such as for size or country, in percent. Starts at 0. |

1. Fill in the **Cost of debt** section with the **Pre-tax cost of debt**, the
   interest rate the company pays, and its **Tax rate**, both in percent.

1. Under **Capital structure**, choose **Weights from**:
   - **Market values**: type the **Market value of equity** and the
     **Market value of debt**, in the same currency and scale. The debt starts
     from the form's **Debt & senior claims** when you have typed one.
   - **Debt share**: type the **Debt share of capital** in percent, such as a
     long-run target.

1. Tap **Use as Discount Rate**. The rate,
   rounded to two decimal places, replaces the discount rate in the form.

The **Result** section updates as you type and shows the **WACC**, the
**Cost of equity**, the **After-tax cost of debt**, and the
**Equity / debt weight**:

- Cost of equity = risk-free rate + beta × equity risk premium + additional
  premium.
- After-tax cost of debt = pre-tax cost of debt × (1 − tax rate).
- WACC = equity weight × cost of equity + debt weight × after-tax cost of
  debt.

**Close** returns to the form without changing the discount rate. Either way,
what you typed is kept with the valuation and saved with it. While the form's
discount rate is still the rate these inputs give, the copied, shared, and
exported report lists them; after you change the discount rate by hand, it
leaves them out.

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/Wacc.swift [Wacc.calculate, WaccDraft.breakdown] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/WaccView.swift [WaccView] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/RunExport.swift [RunExport.waccRows] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/Wacc.kt [Wacc.calculate, WaccDraft.breakdown] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/WaccDialog.kt [showWaccDialog] -->

### Choose the Model Conventions

**Paid: Premium, not yet released.** The **Model** section of the form sets
two conventions. Both start at the model described above, and each saved
valuation keeps its own choices. Without Premium the valuation always uses
**End of year** and **Perpetual growth**, whatever was chosen before.

| Setting | Choice | What it does |
| --- | --- | --- |
| **Discounting** | **End of year** | Each year's cash flow arrives at the end of the year. |
| **Discounting** | **Mid-year** | Cash arrives through the year, on average half a year sooner. Each present value is larger by the square root of one plus the discount rate. |
| **Terminal value** | **Perpetual growth** | FCFF grows at terminal growth forever. Terminal growth must be below the discount rate. |
| **Terminal value** | **Exit multiple** | The terminal value is the **Exit multiple** times the final forecast year's FCFF. |

Choosing **Exit multiple** adds an **Exit multiple** field to the **Forecast**
section. Terminal growth then only sets where the fade ends, so it may be at or
above the discount rate. With **Mid-year** discounting, a perpetual-growth
terminal value is moved half a year sooner like the forecast years; an
exit-multiple terminal value is discounted from the end of the last year.

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/Dcf.swift [DiscountTiming, TerminalMethod, Dcf.calculate] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfForm.swift [DcfForm.modelSection] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/Dcf.kt [DiscountTiming, TerminalMethod, Dcf.calculate] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/DcfForm.kt [DcfForm.showModelChoices] -->

### Compare with a Share Price

**Paid: Premium, not yet released.** Type the current market price in
**Share price**, in the **Market** section, and calculate. Leave it blank to
skip the comparison. The result then shows:

- **Upside vs** the price: how far the estimated value is above (`+`) or below
  (`-`) the price, as a percentage of the price.
- **Margin of safety**: how far the price is below the estimated value, as a
  percentage of that value. It is left out when the value is not positive.
- **Reverse DCF**: the rate at which the model is worth exactly the share
  price, with your other assumptions unchanged, next to the rate you assumed.
  **Solve for** switches between the **High-growth rate** and the
  **Discount rate**. If no rate the model accepts gives the price, the section
  shows `No rate the model accepts gives this price.`

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DcfAnalysis.swift [PriceComparison, ImpliedRate] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/ReverseDcf.swift [ReverseDcf.implied] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfReportView.swift [DcfReportView.body] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/ReverseDcf.kt [ReverseDcf.implied] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/DcfReportView.kt [DcfReportView.show] -->

### Read the Sensitivity Grid

**Paid: Premium, not yet released.** The **Sensitivity** section shows the
value per share as two assumptions move away from yours. The middle cell, in
bold on a shaded background, is your base case. A dash marks a combination the
model cannot use, such as terminal growth at or above the discount rate. A grid
too wide for the screen scrolls sideways.

Tap **Customize Grid** to change it:

| Setting | Choices |
| --- | --- |
| **Rows** and **Columns** | **Discount rate**, **Terminal growth**, **High-growth rate**, and, with an exit multiple, **Exit multiple**. Choosing the assumption the other axis uses swaps the two. |
| **Row step** and **Column step** | 0.1, 0.25, 0.5, 1, 2, or 5: percentage points for a rate, or turns for the exit multiple. |
| **Size** | 3 × 3, 5 × 5, or 7 × 7. |
| **Show** | **Value per share**, or **Upside vs price** when a share price is entered. |

The grid starts with the discount rate down the side in steps of 1 point and
terminal growth across the top in steps of 0.5. With an exit multiple and no
fade years, terminal growth changes nothing, so the exit multiple takes its
place. Changing the grid does not clear the result, and each saved valuation
keeps its own grid settings.

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/Sensitivity.swift [SensitivitySettings, Sensitivity.table] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/SensitivityView.swift [SensitivityView] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/Sensitivity.kt [SensitivitySettings, Sensitivity.table] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/SensitivityView.kt [SensitivityView] -->

### Save and Reopen Valuations

**Paid: Premium, not yet released.** Saved valuations are kept on the
device only. They are not sent anywhere and do not sync between devices. If
Premium ends, they stay on the device and the list opens again once Premium is
active.

1. Optionally type a company name or ticker in **Name**. A valuation without a
   name is saved as `Untitled valuation`.
1. Tap **Save** under the result, or **Save Valuation** (**Save valuation** on
   Android) in the **Options** menu. The button changes to **Saved** until you
   change the name or an assumption. Saving again replaces the saved copy.
1. Tap **Saved Valuations** at the top left (**Saved** at the top right on
   Android) to see the list, newest first, with each valuation's value per
   share and the time it was saved.
1. Tap a valuation to open it in the form with its result. On iOS, swipe it
   left to **Delete** it, or right to **Duplicate** it as a copy with `copy`
   added to its name. On Android, tap its **⋮** button and choose
   **Duplicate** or **Delete**; Android asks before deleting.

**New Valuation** (**New valuation** on Android) in the **Options** menu clears
the form, with or without Premium. With Premium, if the valuation on screen has
unsaved changes, opening another or starting a new one first asks whether to
**Save and Continue**, **Discard Changes**, or **Cancel**.

<!-- Verified from: platform/ios/PlainTextDCF/Application/RunLibrary.swift [RunLibrary.save, RunLibrary.duplicate, RunLibrary.delete] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/SavedRunsView.swift [SavedRunsView] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfScreen.swift [DcfScreen.save, DcfScreen.request] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/application/RunLibrary.kt [RunLibrary.save, RunLibrary.duplicate, RunLibrary.delete] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/SavedRunsDialog.kt [showSavedRuns] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [saveValuation, request] -->

### Understand Precision and Limits

Calculations use decimal arithmetic rounded to 28 significant digits, half to
even, after every step. The iOS and Android apps can differ in the last digits
of a result, which does not show at two decimal places in nearly all cases.

Each amount and rate can have up to 28 digits, 12 decimal places, and a size of
no more than 1,000,000,000,000,000,000. High growth must be greater than -100%
and no greater than 1,000%. The discount rate must be greater than 0% and no
greater than 100%. The exit multiple must be greater than 0 and no greater than
1,000, and a share price must be greater than zero.

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/Dcf.swift [Dcf.validate, Dcf.fits] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DecimalMath.swift [DecimalMath.roundToPrecision] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DcfFields.swift [DcfFields.price] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/Dcf.kt [Dcf.validate] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/DcfFields.kt [DcfFields.price] -->

### Manage or Cancel a Subscription

Tap **Manage Subscription** (**Manage subscription** on Android) in the
**Options** menu. iOS opens your Apple subscription settings; Android opens
Google Play's subscription page for this app. Cancel there. A canceled
subscription keeps working until the end of the paid period.

<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfScreen.swift [manageSubscriptionsSheet] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [manage] -->

### Send Feedback

1. Tap **Send Feedback** (**Send feedback** on Android) in the **Options** menu.
1. Choose **Email** to open a draft to <feedback@plaintxtoffice.com>, or
   **Contact Form** (**Contact form** on Android) to open the contact page on
   plaintxtoffice.com.

The email draft lists the app version, your system version, and your device
model below your message. Nothing is sent until you send it, and your
valuation inputs are never included. If no email app is set up, the app shows
the support address instead.

<!-- Verified from: platform/ios/PlainTextDCF/UI/Links.swift [Feedback] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfScreen.swift [emailFeedback] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/Links.kt [sendFeedback, emailFeedback] -->

## Settings and Preferences

The app has no settings screen. Its light or dark appearance follows the
system setting, and on Android, changing the system theme redraws the screen
with your values kept. The **Model** choices and the sensitivity grid's setup
belong to each valuation and are saved with it.

<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/Theme.kt [isLightTheme] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfApplication.kt [workspace] -->

## Importing and Exporting

The app imports nothing. To take a result elsewhere, copy the report. You can
also share it, and with Premium export it as a CSV file.

### Copy the Report

After calculating, tap **Copy** next to the result. The full report goes to the
clipboard as plain text: value per share, equity value, enterprise value, the
present values, each forecast year, and the estimate note. The button changes
to **Copied**. On Android 12 and earlier, `Report copied` also appears; newer
Android versions confirm the copy themselves.

The report starts with the valuation's name and your assumptions, and
ends with the terminal share of value. With Premium it adds the comparison
with the share price when one was entered, and the sensitivity grid.

<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfReportView.swift [DcfReportView.body] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DcfReport.swift [DcfReport.text] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/RunExport.swift [RunExport.text] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [copy] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/RunExport.kt [RunExport.text] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/application/Workspace.kt [Workspace.refreshExports] -->

### Share or Export a Valuation

After calculating, use the buttons under the result:

- **Share** opens the share sheet with the same plain-text report that **Copy**
  copies. It needs no purchase.
- **CSV** is part of Premium (paid, not yet released). It opens the share
  sheet with a CSV file for a spreadsheet, named after
  the valuation, such as `acme-corp-dcf.csv`. It holds your assumptions, the
  results, the yearly forecast, and the sensitivity grid as plain numbers to
  six decimal places.

Nothing leaves the device until you choose where to send it in the share
sheet.

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/RunExport.swift [RunExport.csv, RunExport.fileName] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfReportView.swift [DcfReportView.actions, CsvFile] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/RunExport.kt [RunExport.csv, RunExport.fileName] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [share, exportCsv] -->

## Commands and Shortcuts

### Use Menu Commands

| Command | Platform | What it does |
| --- | --- | --- |
| **User Guide** | Both | Explains the model, its formulas, and its terms, with a worked example. |
| **Restore Purchases** / **Restore purchases** | Both | Checks the store for an existing subscription. |
| **Manage Subscription** / **Manage subscription** | Both | Opens the store's subscription settings. |
| **Send Feedback** / **Send feedback** | Both | Opens an email draft or the contact form. |
| **Privacy Policy** / **Privacy policy** | Both | Opens the privacy policy in your browser. |
| **Load Example** | Both | Fills the form with sample values. |
| **Calculate DCF** | Both | Calculates the valuation. |
| **Copy** | Both | Copies the report as text. |
| **Calculate WACC** | Both, Premium | Opens the screen that calculates the discount rate. |
| **Get Premium** | Both | Opens the Premium offer. |
| **Save** / **Save Valuation** / **Save valuation** | Both, Premium | Saves the valuation on the device. |
| **Saved Valuations** / **Saved** | Both, Premium | Lists the saved valuations. |
| **New Valuation** / **New valuation** | Both | Clears the form for a new valuation. |
| **Share** | Both | Shares the report as text. |
| **CSV** | Both, Premium | Exports the valuation as a CSV file. |
| **Done** (above the keyboard, beside **Calculate DCF**) | iOS | Hides the keyboard. |

The app has no keyboard shortcuts.

<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfScreen.swift [DcfScreen.toolbarContent] -->
<!-- Verified from: platform/ios/PlainTextDCF/UI/DcfForm.swift [DcfForm.body] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/DcfActivity.kt [topBar, showOptions] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/ui/DcfReportView.kt [DcfReportView.actionsRow] -->

## Your Data Files

On iOS, the app keeps the form as you left it and, with Premium, the valuations
you save, in its own storage on the device. You do not open or edit that storage
yourself; use **Saved Valuations** in the app. It is included in the device's
backups, so restoring a backup restores your saved valuations. Deleting the app
deletes them. A CSV file you export is a copy that you place wherever you
choose.

On Android, the app keeps the form as you left it and, with Premium, the
valuations you save, in its own storage on the device. You do not open or edit
that storage yourself; use **Saved** in the app. Android's backup and
device-to-device transfer include it, so restoring a backup restores your saved
valuations. Deleting the app deletes them.

The app keeps no record of your subscription; the App Store or Google Play
holds it.

<!-- Verified from: platform/ios/PlainTextDCF/Application/RunLibrary.swift [RunLibrary.container, SavedRun, DraftRecord] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/application/RunLibrary.kt [RunLibrary] -->
<!-- Verified from: platform/android/app/src/main/AndroidManifest.xml [allowBackup] -->
<!-- Verified from: platform/android/app/src/main/res/xml/data_extraction_rules.xml -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| A field's name and `enter a number with a decimal point, such as 1234.5 or 1,234.5.` appear | The value is not a number in the accepted format, or uses a decimal comma. | Use a decimal point, as in `1234.5`. Commas may only group thousands. |
| `High-growth years must be a whole number from 1 to 30.` or `Fade years must be a whole number from 0 to 30.` appears | The year count is empty, has decimals, or is out of range. | Enter a whole number in the range shown. |
| `This model requires positive starting FCFF.` appears | The latest annual FCFF is zero or negative. | Enter a positive FCFF. The model does not cover turnarounds. |
| `Terminal growth must be greater than -100% and below the discount rate.` appears | Terminal growth is at or above the discount rate. | Lower terminal growth or raise the discount rate. |
| `Discount rate must be greater than 0% and no greater than 100%.` appears | The discount rate is 0, negative, or above 100. | Enter a rate as a percentage, such as `9`. |
| `Use up to 28 digits, 12 decimal places, and amounts no greater than 1,000,000,000,000,000,000.` appears | An amount is too long, too precise, or too large. | Shorten it or use a larger scale, such as millions. |
| `Cash and debt cannot be negative.` or `Shares outstanding must be greater than zero.` appears | A balance-sheet value is out of range. | Enter 0 or more for cash and debt, and more than 0 for shares. |
| `Exit multiple must be greater than 0 and no greater than 1,000.` appears | **Terminal value** is **Exit multiple** and the multiple is out of range. | Enter a multiple such as `12`. |
| The **Calculate WACC** screen shows `Fill in every value above to see the rate.` | A value the chosen weights need is empty. | Fill in each field, or switch **Weights from**. |
| The **Calculate WACC** screen shows a range message, such as `Beta must be from -10 to 10.` or `Tax rate must be from 0% to below 100%.` | A value is outside what the calculation accepts. | Enter a value in the range shown. |
| **Use as Discount Rate** is unavailable | The calculated rate is not greater than 0% and no greater than 100%. | Check the inputs; the model needs a discount rate in that range. |
| `Share price must be greater than zero, or blank to leave it out.` appears | The share price is zero or negative. | Enter the market price, or clear the field. |
| `Valuations cannot be kept on this device right now. They will be lost when the app closes.` appears | The app could not open its storage. | Share or export anything you need, then restart the app. |
| Value per share is negative | Debt and claims exceed the modeled value. | Check the inputs. The note under the result explains this case. |
| iOS shows `Purchase pending approval. Premium unlocks once it is approved.`, or Android shows `Payment pending. Premium unlocks once Google Play completes the payment.` | The purchase waits for approval or payment. | Approve or complete it; the unlock happens afterward. |
| `Your purchase could not be verified.` (iOS) or `Purchase could not be verified. Please restore again.` (Android) appears | The store's purchase record failed verification on the device. | Tap **Restore Purchases** (**Restore purchases** on Android). |
| Android shows `Google Play is unavailable. Check your connection and tap Restore.` or `Google Play disconnected. Tap Restore to try again.` | The app could not reach Google Play. | Connect to the internet, then tap **Restore purchases**. |
| Android shows `Subscription is unavailable in Google Play. Try again later.` | Google Play offers no plan for this app right now. | Try again later. |
| Android shows `Subscription details changed. Tap Restore to refresh the price.` | The price or plan changed after the screen loaded. | Tap **Restore purchases**, check the new price, and subscribe again. |
| No plans appear on the iOS Premium offer | The App Store could not be reached, or the plans are not available yet. | Connect to the internet and reopen the app. |

<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/Dcf.swift [Dcf.validate] -->
<!-- Verified from: platform/ios/PlainTextDCF/Domains/Valuation/DcfFields.swift [DcfFields.parse] -->
<!-- Verified from: platform/ios/PlainTextDCF/Application/SubscriptionAccess.swift [refresh, completePurchase] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/domains/valuation/Wacc.kt [Wacc.calculate] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/application/SubscriptionAccess.kt [applyPurchases] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/adapters/billing/PlayBilling.kt [connect, subscribe, outcome] -->
<!-- Verified from: platform/android/app/src/main/java/com/plaintxtoffice/plaintextdcf/adapters/billing/PlayCatalog.kt [query] -->

## FAQ

### Do I Have to Pay to Use the App?

No, on either platform: the calculator, its results, the yearly forecast,
**Copy**, and **Share** need no purchase. The paid Premium subscription adds
the analysis tools.

### Does a subscription on iOS work on Android?

No. Each store sells and manages its own subscription.

### Does the app save my valuations?

With Premium, yes, on both platforms: tap **Save** and they stay on the
device; see [Save and Reopen Valuations](#save-and-reopen-valuations).

### Why do iOS and Android give slightly different last digits?

Each platform rounds to 28 significant digits with its own decimal arithmetic.
The difference stays far below the two decimal places shown.

### Is the result a price target or advice?

No. It is an estimate from the assumptions you enter, not a market-price
prediction or investment advice.

## Glossary

- **Beta**: how strongly a stock's returns move with the market's; the market
  itself has a beta of 1.
- **Cost of equity**: the yearly return shareholders require.
- **DCF**: discounted cash flow, a valuation that adds up future cash flows
  discounted to today's value.
- **Discount rate (WACC)**: the weighted average cost of capital, the yearly
  return used to discount future cash flows.
- **Enterprise value**: the value of the business's operations to all
  investors.
- **Exit multiple**: the number of times the final forecast year's FCFF the
  business is assumed to be worth at the end of the forecast.
- **Equity value**: enterprise value plus cash, minus debt; the value left for
  shareholders.
- **Fade years**: the years in which growth steps down to terminal growth.
- **FCFF**: free cash flow to the firm, the cash a business generates before
  debt payments.
- **Margin of safety**: how far the market price is below the estimated value,
  as a percentage of that value.
- **Present value (PV)**: a future amount discounted to what it is worth today.
- **Reverse DCF**: finding the assumption at which the model's value equals the
  market price.
- **Sensitivity grid**: a table of results as two assumptions change.
- **Terminal growth**: the growth rate assumed to continue forever after the
  forecast.
- **Terminal value**: the value of all cash flows after the forecast, at the
  end of the forecast.
