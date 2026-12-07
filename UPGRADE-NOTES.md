# Gadge Creations website upgrade

## Included in this update
- Preserved the existing dark/gold Gadge Creations brand and showcase images.
- Added a responsive pricing section with the existing starting prices: ₹9,999 / ₹19,999 / ₹39,999.
- Added a project enquiry form that prepares a WhatsApp message for the visitor to review and send.
- Added a guided FAQ assistant for services, starting prices, timelines and team contact.
- Added navigation to the pricing section and mobile-friendly layouts for the new sections.

## Important integration notes
- The FAQ assistant is a lightweight scripted helper, not a generative AI model. A real AI assistant needs a securely hosted backend and an AI API key; never put secret keys in `index.html` or a public GitHub repository.
- The enquiry form opens WhatsApp with a prefilled message. It does not silently send messages or save leads to a CRM. CRM storage and automated follow-ups require a backend and a connected CRM/email service.
- The supplied `server.js` is still configured for Cashfree order creation, and the existing eBook button still points to a Cashfree payment link. This ZIP does not claim Razorpay is connected. To switch payment processing to Razorpay, configure Razorpay key ID/secret on a hosted backend and verify payment signatures server-side before marking orders paid.
- GitHub Pages hosts static files only; it cannot run the included Node/Express server. Host the backend separately (for example, on a Node-compatible hosting provider) and configure the frontend to use that API before enabling server-backed AI, CRM or checkout.

## Publish the static website
Upload the updated `index.html`, `assets/` folder and other static files to the `gadge-creations` GitHub repository, keeping the folder structure unchanged. Do not upload `.env` files or payment/API secrets.
