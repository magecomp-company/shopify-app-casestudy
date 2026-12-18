# Lehtovuori Case Study: KOR Order Limits Quantity App Compatibility & Technical Support
 # Lehtovuori Case Study: KOR Order Limits Quantity App Compatibility & Technical Support

![Lehtovuori Case Study – KOR Order Limits Quantity App Compatibility and Technical Support](lehtovuori-kor-order-limits-case-study.webp)
Most Shopify stores run several apps at once. A purchase limit app, an upsell app, a reviews app and a theme script can all listen to the same Add to Cart button. When they work together, shoppers never notice. When they don't, a single click can turn into a loop that stops customers from reaching checkout.
 
That was the situation Lehtovuori Oy brought to us. In this case study, we explain how the MageComp Support Team worked with Lehtovuori to investigate a Shopify app compatibility concern between **[KOR Order Limits Quantity](https://apps.shopify.com/purchase-limit)** and Selleasy (LB Upsell), and why close collaboration matters when Shopify app troubleshooting involves more than one app.
 
## About Lehtovuori
 
**[Lehtovuori Oy](https://www.lehtovuori.fi/)** is a Finnish company running a Shopify store. The store was represented in this support conversation by Martin Ivanov, who is based in Sofia, Bulgaria. Lehtovuori uses MageComp KOR Order Limits Quantity to manage Shopify order limits and Shopify purchase limits, alongside other Shopify applications, including the Selleasy (LB Upsell) app for addon product offers.
 
## Customer Requirement
 
Lehtovuori wanted to use KOR Order Limits Quantity alongside its existing Shopify applications without affecting the store's purchasing experience. In particular, the store expected:
 
- KOR Order Limits Quantity to work smoothly with Selleasy (LB Upsell).

- Customers to be able to add products to their carts using the Shopify Add to Cart button as usual.

- Customers to interact with Selleasy's addon product popups without problems.

- A clean path from cart to checkout, with no interruptions to the Shopify checkout experience.
 
## The Challenge
 
Martin Ivanov reported a compatibility issue between KOR Order Limits Quantity and Selleasy (LB Upsell).
 
1. A repeating upsell popup. Whenever a customer clicked the Add to Cart button, Selleasy displayed its addon products popup, which is the expected behaviour for a Shopify upsell popup. However, when the KOR app was enabled, closing the popup or clicking the Continue option caused the same popup to appear again, repeatedly.
 
2. Suspected duplicate click events. The customer suspected that the KOR app might be triggering duplicate click events on Add to Cart, or interfering with the event propagation of other applications. This kind of Shopify JavaScript conflict can happen when more than one app listens to the same button.
 
3. A disrupted path to checkout. Because the Shopify cart popup kept reopening, customers could not move smoothly from the product page to checkout. That directly affected Shopify cart functionality and the overall Shopify customer experience.
 
## Our Solution
 
The MageComp Support Team communicated directly with Martin Ivanov to understand the reported issue and investigate the possible compatibility conflict.
 
### 1. Understanding the Issue and Reproducing It
 
To help the team reproduce the problem, the customer shared the store URL and a specific product page where it occurred:
 
[https://www.lehtovuori.fi/products/runkolukittava-pyorateline-u2-300-mm](https://www.lehtovuori.fi/products/runkolukittava-pyorateline-u2-300-mm)
 
Having a real product page to test on gave the team a clear starting point for its Shopify technical support investigation.
 
### 2. Requesting Collaborator Access for Detailed Testing
 
The support team requested Shopify collaborator access so it could inspect the store's configuration and perform detailed technical testing. Issues between apps often depend on the theme, the installed apps and how they are configured, so access to the store itself is an important part of Shopify store support.
 
### 3. Reviewing the Customer's Technical Suggestions
 
During the conversation, the customer suggested a possible technical improvement involving the app's Add to Cart event handling. The suggestions included:
 
- Adding the store domain (lehtovuori.myshopify.com) to the app's exception list.

- Improving compatibility between KOR and Selleasy (LB Upsell).
 
The team carefully considered these suggestions and explored alternative troubleshooting possibilities to understand how the two apps interact. Looking at how each app handles the Add to Cart click is the starting point for any work on Selleasy integration or wider Shopify app integration.
 
## Testing & Follow-Up
 
The support team coordinated with the customer to test the reported behaviour while the KOR app was enabled.
 
- The customer temporarily enabled KOR Order Limits Quantity on the store.

- They provided clear instructions for reproducing the issue, including the affected product page and the exact steps that caused the popup to appear repeatedly.

- The team explained why collaborator access was important for further investigation and communicated its technical testing requirements clearly.
 
Throughout the interaction, the support team kept communication professional, showed patience, and stayed focused on understanding the customer's concerns.
 
## The Outcome
 
- The MageComp Support Team provided dedicated technical assistance and carefully investigated the reported compatibility issue between KOR Order Limits Quantity and Selleasy (LB Upsell).

- The team worked to understand Lehtovuori's technical requirements, explored possible solutions, and kept its focus on a smooth shopping experience for store visitors.

- The interaction showed MageComp's customer-first approach to Shopify app support, its technical problem-solving, and its willingness to work closely with Shopify merchants on application compatibility concerns.
 
## Customer Feedback
 
Martin Ivanov took an active part throughout the support conversation. They shared detailed information, provided the affected product URL, and cooperated with the team during the investigation.
 
The interaction reflected MageComp's commitment to attentive customer service, transparent communication, and dedicated technical assistance.
 
## Why Choose MageComp KOR Order Limits Quantity?
 
Lehtovuori's experience shows that choosing a purchase limit app is also about the team behind it. With **[KOR Order Limits Quantity](https://apps.shopify.com/purchase-limit)**, merchants get:
 
- Flexible Shopify order limits and Shopify purchase limits to control how much customers can buy.

- A support team that works directly with merchants to investigate Shopify app compatibility concerns with other apps.

- Hands-on Shopify app troubleshooting, including reproducing issues on real product pages and testing with collaborator access.

- Clear, transparent communication throughout every support conversation.
 
Running KOR alongside other Shopify apps? **[Install KOR Order Limits Quantity from the Shopify App Store](https://apps.shopify.com/purchase-limit)** and contact the MageComp Support Team if you need help with your setup.
 
## Frequently Asked Questions (FAQ)
 
### 1. What is KOR Order Limits Quantity?
 
KOR Order Limits Quantity is a MageComp app that adds Shopify order limits to your store. It lets you control how many units of a product customers can buy, so you can protect stock and manage Shopify purchase limits. You can find it on the **[Shopify App Store](https://apps.shopify.com/purchase-limit)**.
 
### 2. Can KOR Order Limits Quantity run alongside other Shopify apps?
 
Merchants can use KOR alongside other Shopify apps, as Lehtovuori does with Selleasy (LB Upsell). Because several apps can respond to the same Add to Cart button, an interaction between apps can sometimes affect how the store behaves. If you notice this, contact the MageComp Support Team so they can investigate your setup.
 
### 3. Why does an upsell popup keep reopening after I close it?
 
In Lehtovuori's case, Selleasy's addon products popup reappeared each time the customer closed it or clicked Continue while the KOR app was enabled. The customer suspected duplicate click events or interference with event propagation. A repeating Shopify cart popup like this usually points to two scripts reacting to the same Add to Cart click, and it needs testing on the live store to confirm.
 
### 4. What are duplicate click events on the Add to Cart button?
 
A duplicate click event happens when a single click on the Add to Cart button is handled more than once, for example by two different apps or scripts. This can make popups reopen, add items twice, or block the path to checkout. It is a common source of Shopify JavaScript conflict issues.
 
### 5. What information should I share when reporting an app compatibility issue?
 
Share your store URL, a product page where the issue happens, and the exact steps to reproduce it, as Martin Ivanov did for Lehtovuori. Naming the other app involved (here, Selleasy (LB Upsell)) also helps the team narrow down the cause faster.
 
### 6. Why does the MageComp Support Team ask for Shopify collaborator access?
 
Collaborator access lets the team inspect your store's configuration, theme and installed apps, and run detailed technical testing. Many compatibility issues only appear on a specific store setup, so testing directly on the store is often the quickest way to understand them.
 
### 7. Can I suggest technical changes to how the app handles Add to Cart?
 
Yes. Lehtovuori suggested changes to the app's Add to Cart event handling, such as adding the store domain to an exception list or improving compatibility with Selleasy. The MageComp team considered these suggestions carefully alongside its own troubleshooting.
 
### 8. How do I get help with KOR Order Limits Quantity?
 
Contact the MageComp Support Team through the app. The team offers Shopify technical support for configuration questions and app compatibility concerns, and works with merchants directly to keep the Shopify checkout experience running smoothly. You can install the app from the **[Shopify App Store](https://apps.shopify.com/purchase-limit)**.

 
