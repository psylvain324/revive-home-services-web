# BookingKoala theme handoff

The booking form is a secure, cross-origin BookingKoala iframe. Host-site CSS cannot reach inside it, by design. This keeps BookingKoala account and payment fields isolated from the Revive website. Internal form styling must therefore be published from the Revive BookingKoala account.

The host currently clips the tenant's opening placeholder component and single-service **Home Cleaning** tab visually so customers do not see them while the tenant is being cleaned up. That crop is a temporary presentation safeguard: remove or hide those blocks in BookingKoala itself for the permanent, accessible fix, then remove the `--booking-intro-crop` rules from `src/styles.css` so future tenant changes cannot be cut off.

## Apply the prepared Revive theme

1. Sign in to the Revive BookingKoala admin account.
2. Open **Settings > Design Forms & Website > Website Builder & Themes > Customize Theme**.
3. In the top-center **Page** menu, select **Book Now**.
4. Open **Design > Custom CSS** and paste the full contents of [`bookingkoala-custom.css`](bookingkoala-custom.css).
5. Use BookingKoala's desktop/mobile selector to inspect both versions. BookingKoala documents that the two views are edited separately.
6. Click **Save** first. Review the unpublished result at desktop, tablet, and mobile widths.
7. When approved, click **Save & Publish** and recheck the embedded `/book` page and the direct BookingKoala URL.

The prepared CSS does the following:

- Replaces the blue/orange **Home Cleaning** tab with Revive forest, cream, gold, and white.
- Converts the tab row into an even responsive grid when more industries are added.
- Gives fields, focus states, headings, and the primary booking button Revive styling.
- Converts the four assurance features to an equal-height 4-column desktop, 2-column tablet, and 1-column mobile grid.
- Reduces the feature icons from 50px to 24px (21px on mobile), recolors them white on forest, reduces copy to 13px, and removes excess vertical space.
- Scopes all rules to `#bkIframe` so customer dashboard pages are not unintentionally restyled.

## Feature copy approval

The current BookingKoala content includes claims that should match actual operating policy. Before launch, the owner should approve or replace them in the Website & Theme Builder:

| Current text | Recommended Revive copy | Verification needed |
| --- | --- | --- |
| Edit & manage your booking online. | Manage your booking online. | Confirm login/dashboard workflow. |
| Not happy? We will refund your money. | Service backed by our satisfaction promise. | Approve the exact refund/re-clean policy before making an unconditional refund claim. |
| Providers are friendly and background checked. | Friendly, vetted cleaning professionals. | Use “background checked” only if every assigned provider is checked under a documented policy. |
| Fast email response & friendly customer service. | Responsive, helpful customer support. | Define and train to any promised response time before publishing one. |

To edit each item, hover over its text or image in the Book Now page, select **Edit**, update the text/media/style, and save. BookingKoala permits image replacement in the builder, but the prepared CSS already makes the existing four vendor icons smaller and visually consistent.

## Form cleanup while in the builder

- Delete the opening component containing **Commercial and Post-Construction cleaning (coming soon)** and all `Lorem Ipsum` text.
- Hide the single **Home Cleaning** tab row while it has no choice to present. Restore the prepared responsive tab treatment only if multiple customer-selectable industries are later published.
- Remove the literal `undefinedundefinedundefinedundefined` output currently rendered below the form. This is tenant-generated markup, not host website text.
- Hide all BookingKoala header/footer social icons until Revive has approved, active profile URLs; do not publish placeholder or empty social destinations.
- Review the **Popular Questions** section and replace generic answers with approved Revive policies; reorder or hide questions that do not help conversion.
- Review the optional Tips, Parking, Key Information, Special Notes, Discounts/Gift Cards, and Reminders sections. Disable duplicates or irrelevant sections to shorten the form.
- Verify the booking summary text/color/size under its **Style** tab.
- Confirm buttons, calendar, section headings, terms, privacy, SMS/marketing consent, service names, capitalization, and price display in both desktop and mobile editor modes.
- Use **Save & Publish** only after a controlled test booking succeeds.

## Acceptance checks

- **Desktop (1280px+)**: no placeholder introduction or redundant single-service tab is visible; assurance features are one row of four equal-height compact cards.
- **Tablet (768–991px)**: assurance features are a balanced 2×2 grid.
- **Mobile (320–575px)**: no horizontal scrolling; tabs and assurance features stack; input focus remains visible; primary action is full-width and readable.
- **Accessibility**: text contrast meets WCAG AA, keyboard focus is visible, zoom to 200% remains usable, and reduced-motion preference is respected.
- **Functional**: ZIP pricing, service/frequency/extras, provider/date, customer details, notes, coupon, payment, terms, Save Booking, confirmation, customer login, and BookingKoala admin record all work after styling.

## Official BookingKoala references

- [Customize the look of your website](https://help.bookingkoala.com/help/customize-the-look-of-your-forms)
- [Edit the booking form text and sections](https://help.bookingkoala.com/help/edit-the-booking-form-text-and-sections)
- [Rearrange sections in the booking form](https://help.bookingkoala.com/help/rearrange-sections-on-my-booking-form)
- [Edit the booking form booking summary](https://help.bookingkoala.com/help/edit-the-booking-form-booking-summary)
- [Edit the Popular Questions/FAQs section](https://help.bookingkoala.com/help/edit-the-faqs-section-on-the-booking-page)
