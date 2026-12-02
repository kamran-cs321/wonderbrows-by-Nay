
# WonderBrows by Nay

## Private lead dashboard

The hosted dashboard entry point is `dashboard/index.html`, which opens the Google Apps Script dashboard for the `Client Submissions` tab. The Apps Script response allows framing for hosts that display the page in an embedded preview. Anyone who should see leads must have at least Viewer access to the Google Sheet and must authorize the Apps Script web app with that same Google account. The server compares the signed-in and effective Google accounts and refuses to return any leads if the deployment is running with the owner's identity. Because framing is allowed at the HTTP level, keep sharing the dashboard only with intended users; Google account and spreadsheet access are still checked before lead data is returned.

After GitHub Pages publishes this folder, open `https://kamran-cs321.github.io/wonderbrows-by-Nay/dashboard/` (the no-trailing-slash URL redirects to the folder URL), then select **Open dashboard**. Google sign-in and sheet access are enforced in the Apps Script dashboard.

### Publish the dashboard

1. Open the Apps Script project connected to the website submission handler.
2. Add the contents of `Code.gs` and create an HTML file named **Dashboard**, then paste in `Dashboard.html`.
3. Select **Deploy → New deployment → Web app**.
4. Set **Execute as** to **User accessing the web app**. This is required so the dashboard cannot use the owner's sheet access on behalf of other people.
5. Set who can access the web app to the appropriate signed-in Google account audience for your organization (for a consumer Google account, choose **Anyone with Google account**, if offered).
6. Deploy, authorize the requested Google Sheets access, and share the web app URL with sheet users. Each user must open it while signed into the Google account that has sheet access and approve the authorization prompt.

The dashboard shows leads newest first, supports searching all submitted fields, opens a full detail view, and exports the currently filtered rows as CSV. Keep the sheet sharing list as the source of truth for who is allowed to view client information. After changing Apps Script code or `Dashboard.html`, create a new deployment version (or edit the existing deployment) for the changes to appear at the web app URL. If the Apps Script web app URL changes, update the link in `dashboard/index.html` too.

Welcome to **WonderBrows by Nay**!

Thank you for choosing WonderBrows by Nay for your brow enhancement services. We are committed to providing a professional beauty experience. Please carefully review our service policies, potential risks, and aftercare instructions before receiving any treatment.

---

## 1. Touch-Up & Refund Policy

- A touch-up may be required within **4–6 weeks** after the initial application.
- Each service provided incurs a separate fee. Touch-ups are not included in the initial service charge.
- Promotions and coupons carry no cash value.
- Results cannot be guaranteed.
- No refunds will be granted, regardless of satisfaction with the results.

---

## 2. Possible Risks & Complications

As with any cosmetic tattooing or permanent makeup procedure, certain risks and complications may occur.

Possible risks include:

- Pain or discomfort
- Infection
- Hyperpigmentation
- Hypopigmentation
- Uneven pigmentation
- Color migration
- Allergic reactions
- Milia
- Minor facial asymmetry

### Michigan Body Art Complaints

If you wish to file a complaint regarding body art facilities in Michigan, please visit:

[www.michigan.gov/bodyart](https://www.michigan.gov/bodyart)

---

## 3. Post-Care Regimen (Microblading)

Proper aftercare is essential to support healing and achieve the best possible results.

### What to Expect

- Pigment oxidizes immediately after the procedure.
- Brows may initially appear darker before peeling and fading.
- This is a normal part of the healing process.

### Aftercare Instructions

1. Apply thin coats of **Aquaphor twice daily**. If you have oily skin, apply once daily.
2. **DO NOT** pick, rub, or scratch dry or flaking areas.
3. Keep brows dry until flaking is complete.
4. Avoid sweating, heavy exercise, hot tubs, and swimming until flaking is complete.
5. Avoid direct sun exposure and tanning for **3 weeks**.

Following these instructions helps support the healing process and maintain pigment retention.

---

## 4. Customer Acknowledgment

By proceeding with a service at WonderBrows by Nay, customers should review and understand the applicable service policies, potential risks, and aftercare instructions.

Customers are encouraged to ask questions about the procedure, healing process, and aftercare before their appointment.

---

## 5. Website Development & Credits

### Designed and Developed by Kamran Ali

The WonderBrows by Nay website was designed and developed by **Kamran Ali**, responsible for its design, development, implementation, and deployment.

### Developer Contact Information

| Detail | Information |
|---|---|
| Developer | Kamran Ali |
| Phone | +92 308 5961006 |
| Email | [kamran.cs321@gmail.com](mailto:kamran.cs321@gmail.com) |
| LinkedIn | [Kamran Ali](https://www.linkedin.com/in/kamranali-/) |
| GitHub | [kamran-cs321](https://github.com/kamran-cs321) |

*Website design, development, and technical implementation by Kamran Ali.*

---

## Thank You!

Thank you for trusting **WonderBrows by Nay**.

We appreciate your business and look forward to helping you achieve beautiful brows!

---

© WonderBrows by Nay. All rights reserved.
