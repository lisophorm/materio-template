# Template Examples Index

Comprehensive map of all example routes referenced in the vertical navigation (`src/data/navigation/verticalMenuData.tsx`) with their source files.

## Dashboards
- CRM → `src/app/[lang]/(dashboard)/(private)/dashboards/crm/page.tsx`
- Analytics → `src/app/[lang]/(dashboard)/(private)/dashboards/analytics/page.tsx`
- eCommerce → `src/app/[lang]/(dashboard)/(private)/dashboards/ecommerce/page.tsx`
- Academy → `src/app/[lang]/(dashboard)/(private)/dashboards/academy/page.tsx`
- Logistics → `src/app/[lang]/(dashboard)/(private)/dashboards/logistics/page.tsx`

## Front Pages (public, no [lang])
- Landing → `src/app/front-pages/landing-page/page.tsx`
- Pricing → `src/app/front-pages/pricing/page.tsx`
- Payment → `src/app/front-pages/payment/page.tsx`
- Checkout → `src/app/front-pages/checkout/page.tsx`
- Help Center → `src/app/front-pages/help-center/page.tsx`
  - Article example → `src/app/front-pages/help-center/article/how-to-add-product-in-cart/page.tsx`

## Communications
- Chat → `src/app/[lang]/(dashboard)/(private)/apps/chat/page.tsx`
- Notifications (list) → `src/app/[lang]/(dashboard)/(private)/apps/notifications/page.tsx`
  - Filters by status/type → `src/app/[lang]/(dashboard)/(private)/apps/notifications/status/[status]/page.tsx`
  - Nested status/type → `src/app/[lang]/(dashboard)/(private)/apps/notifications/status/[status]/type/[type]/page.tsx`
  - Filter by type → `src/app/[lang]/(dashboard)/(private)/apps/notifications/type/[type]/page.tsx`

## Accounts
- Accounts list → `src/app/[lang]/(dashboard)/(private)/accounts/page.tsx`
- Tariffs → `src/app/[lang]/(dashboard)/(private)/accounts/tariffs/page.tsx`
- Managers (all) → `src/app/[lang]/(dashboard)/(private)/accounts/managers/page.tsx`
- Transfers → `src/app/[lang]/(dashboard)/(private)/accounts/transfers/page.tsx`
- Create account → `src/app/[lang]/(dashboard)/(private)/accounts/create/page.tsx`
- Account detail → `src/app/[lang]/(dashboard)/(private)/accounts/[id]/page.tsx`
- Account managers detail → `src/app/[lang]/(dashboard)/(private)/accounts/[id]/managers/page.tsx`

## Admin & Settings
- Users list/view/doc verification → `src/app/[lang]/(dashboard)/(private)/apps/user/{list,view,documents-verification}/page.tsx`
- Roles → `src/app/[lang]/(dashboard)/(private)/apps/roles/page.tsx`
- Permissions → `src/app/[lang]/(dashboard)/(private)/apps/permissions/page.tsx`
- References
  - Languages → `src/app/[lang]/(dashboard)/(private)/apps/references/languages/page.tsx`
  - Countries → `src/app/[lang]/(dashboard)/(private)/apps/references/countries/page.tsx`
  - States → `src/app/[lang]/(dashboard)/(private)/apps/references/states/page.tsx`
  - Cities → `src/app/[lang]/(dashboard)/(private)/apps/references/cities/page.tsx`
  - Districts → `src/app/[lang]/(dashboard)/(private)/apps/references/districts/page.tsx`
  - Currencies → `src/app/[lang]/(dashboard)/(private)/apps/references/currencies/page.tsx`
  - Translations → `src/app/[lang]/(dashboard)/(private)/apps/references/translations/page.tsx`
- Settings
  - SMTP → `src/app/[lang]/(dashboard)/(private)/apps/settings/smtp/page.tsx`
  - Email templates → `src/app/[lang]/(dashboard)/(private)/apps/settings/email-templates/page.tsx`
  - Registration → `src/app/[lang]/(dashboard)/(private)/apps/settings/registration/page.tsx`
  - SMS-RU → `src/app/[lang]/(dashboard)/(private)/apps/settings/sms-ru/page.tsx`
  - Telegram → `src/app/[lang]/(dashboard)/(private)/apps/settings/telegram/page.tsx`
- Notification scenarios → `src/app/[lang]/(dashboard)/(private)/admin/notifications/scenarios/page.tsx`
- External services → `src/app/[lang]/(dashboard)/(private)/admin/settings/services/page.tsx`

## Media
- Media library → `src/app/[lang]/(dashboard)/(private)/admin/media/page.tsx`
- Settings → `src/app/[lang]/(dashboard)/(private)/admin/media/settings/page.tsx`
- Sync → `src/app/[lang]/(dashboard)/(private)/admin/media/sync/page.tsx`
- Watermarks → `src/app/[lang]/(dashboard)/(private)/admin/media/watermarks/page.tsx`
- Licenses (list) → `src/app/[lang]/(dashboard)/(private)/admin/media/licenses/page.tsx`
- License detail → `src/app/[lang]/(dashboard)/(private)/admin/media/licenses/[id]/page.tsx`

## Monitoring & Maintenance
- Monitoring dashboard → `src/app/[lang]/(dashboard)/(private)/admin/monitoring/dashboard/page.tsx`
- Metrics → `src/app/[lang]/(dashboard)/(private)/admin/monitoring/metrics/page.tsx`
- Error tracking → `src/app/[lang]/(dashboard)/(private)/admin/monitoring/error-tracking/page.tsx`
- Application insights → `src/app/[lang]/(dashboard)/(private)/admin/monitoring/application-insights/page.tsx`
- Testing → `src/app/[lang]/(dashboard)/(private)/admin/monitoring/testing/page.tsx`
- Maintenance → `src/app/[lang]/(dashboard)/(private)/admin/maintenance/page.tsx`

## Blocking & Rate Limits
- Rate limit management → `src/app/[lang]/(dashboard)/(private)/admin/rate-limits/page.tsx`
- Rate limit events → `src/app/[lang]/(dashboard)/(private)/admin/rate-limits/events/page.tsx`
- Blocking list → `src/app/[lang]/(dashboard)/(private)/admin/blocks/page.tsx`
- Events journal → `src/app/[lang]/(dashboard)/(private)/admin/events/page.tsx`

## Core Pages
- User profile → `src/app/[lang]/(dashboard)/(private)/pages/user-profile/page.tsx`
- Account settings → `src/app/[lang]/(dashboard)/(private)/pages/account-settings/page.tsx`
- FAQ → `src/app/[lang]/(dashboard)/(private)/pages/faq/page.tsx`
- Pricing → `src/app/[lang]/(dashboard)/(private)/pages/pricing/page.tsx`
- Misc (coming soon, under maintenance, 404, 401) → `src/app/[lang]/(blank-layout-pages)/pages/misc/*/page.tsx`

## Auth Pages (blank layout)
- Login v1/v2 → `src/app/[lang]/(blank-layout-pages)/pages/auth/login-{v1,v2}/page.tsx`
- Register v1/v2/multi-steps → `src/app/[lang]/(blank-layout-pages)/pages/auth/register-{v1,v2,register-multi-steps}/page.tsx`
- Verify email v1/v2 → `src/app/[lang]/(blank-layout-pages)/pages/auth/verify-email-{v1,v2}/page.tsx`
- Forgot password v1/v2 → `src/app/[lang]/(blank-layout-pages)/pages/auth/forgot-password-{v1,v2}/page.tsx`
- Reset password v1/v2 → `src/app/[lang]/(blank-layout-pages)/pages/auth/reset-password-{v1,v2}/page.tsx`
- Two-steps v1/v2 → `src/app/[lang]/(blank-layout-pages)/pages/auth/two-steps-{v1,v2}/page.tsx`
- Guest-only login/register/forgot-password → `src/app/[lang]/(blank-layout-pages)/(guest-only)/*/page.tsx`

## Wizard Examples
- Checkout → `src/app/[lang]/(dashboard)/(private)/pages/wizard-examples/checkout/page.tsx`
- Property listing → `src/app/[lang]/(dashboard)/(private)/pages/wizard-examples/property-listing/page.tsx`
- Create deal → `src/app/[lang]/(dashboard)/(private)/pages/wizard-examples/create-deal/page.tsx`

## Dialog Examples
- Dialogs → `src/app/[lang]/(dashboard)/(private)/pages/dialog-examples/page.tsx`

## Widget Examples
- Basic → `src/app/[lang]/(dashboard)/(private)/pages/widget-examples/basic/page.tsx`
- Advanced → `src/app/[lang]/(dashboard)/(private)/pages/widget-examples/advanced/page.tsx`
- Statistics → `src/app/[lang]/(dashboard)/(private)/pages/widget-examples/statistics/page.tsx`
- Charts → `src/app/[lang]/(dashboard)/(private)/pages/widget-examples/charts/page.tsx`
- Gamification → `src/app/[lang]/(dashboard)/(private)/pages/widget-examples/gamification/page.tsx`
- Actions → `src/app/[lang]/(dashboard)/(private)/pages/widget-examples/actions/page.tsx`

## Apps: eCommerce
- Dashboard → `src/app/[lang]/(dashboard)/(private)/apps/ecommerce/dashboard/page.tsx`
- Products list/add/category → `src/app/[lang]/(dashboard)/(private)/apps/ecommerce/products/{list,add,category}/page.tsx`
- Orders list/detail → `src/app/[lang]/(dashboard)/(private)/apps/ecommerce/orders/{list,details/[id]}/page.tsx`
- Customers list/detail → `src/app/[lang]/(dashboard)/(private)/apps/ecommerce/customers/{list,details/[id]}/page.tsx`
- Manage reviews → `src/app/[lang]/(dashboard)/(private)/apps/ecommerce/manage-reviews/page.tsx`
- Referrals → `src/app/[lang]/(dashboard)/(private)/apps/ecommerce/referrals/page.tsx`
- Settings → `src/app/[lang]/(dashboard)/(private)/apps/ecommerce/settings/page.tsx`

## Apps: Academy
- Dashboard → `src/app/[lang]/(dashboard)/(private)/apps/academy/dashboard/page.tsx`
- My courses → `src/app/[lang]/(dashboard)/(private)/apps/academy/my-courses/page.tsx`
- Course details → `src/app/[lang]/(dashboard)/(private)/apps/academy/course-details/page.tsx`

## Apps: Logistics
- Dashboard → `src/app/[lang]/(dashboard)/(private)/apps/logistics/dashboard/page.tsx`
- Fleet → `src/app/[lang]/(dashboard)/(private)/apps/logistics/fleet/page.tsx`

## Apps: Email, Chat, Calendar, Kanban
- Email mailbox → `src/app/[lang]/(dashboard)/(private)/apps/email/page.tsx`
- Email folder catchall → `src/app/[lang]/(dashboard)/(private)/apps/email/[folder]/page.tsx`
- Email label catchall → `src/app/[lang]/(dashboard)/(private)/apps/email/label/[label]/page.tsx`
- Chat → `src/app/[lang]/(dashboard)/(private)/apps/chat/page.tsx`
- Calendar → `src/app/[lang]/(dashboard)/(private)/apps/calendar/page.tsx`
- Kanban → `src/app/[lang]/(dashboard)/(private)/apps/kanban/page.tsx`

## Apps: Invoice
- List → `src/app/[lang]/(dashboard)/(private)/apps/invoice/list/page.tsx`
- Add → `src/app/[lang]/(dashboard)/(private)/apps/invoice/add/page.tsx`
- Edit → `src/app/[lang]/(dashboard)/(private)/apps/invoice/edit/[id]/page.tsx`
- Preview → `src/app/[lang]/(dashboard)/(private)/apps/invoice/preview/[id]/page.tsx`

## Apps: User / Roles / Permissions
- User list → `src/app/[lang]/(dashboard)/(private)/apps/user/list/page.tsx`
- User view → `src/app/[lang]/(dashboard)/(private)/apps/user/view/page.tsx`
- Roles → `src/app/[lang]/(dashboard)/(private)/apps/roles/page.tsx`
- Permissions → `src/app/[lang]/(dashboard)/(private)/apps/permissions/page.tsx`

## Forms & Tables
- Form layouts → `src/app/[lang]/(dashboard)/(private)/forms/form-layouts/page.tsx`
- Form validation → `src/app/[lang]/(dashboard)/(private)/forms/form-validation/page.tsx`
- Form wizard → `src/app/[lang]/(dashboard)/(private)/forms/form-wizard/page.tsx`
- React Table example → `src/app/[lang]/(dashboard)/(private)/react-table/page.tsx`
- External docs (no local page)
  - Form elements → `${process.env.NEXT_PUBLIC_DOCS_URL}/docs/user-interface/form-elements`
  - MUI tables → `${process.env.NEXT_PUBLIC_DOCS_URL}/docs/user-interface/mui-table`

## Charts & Misc
- Apex Charts → `src/app/[lang]/(dashboard)/(private)/charts/apex-charts/page.tsx`
- Recharts → `src/app/[lang]/(dashboard)/(private)/charts/recharts/page.tsx`
- External docs (no local page)
  - Foundation → `${process.env.NEXT_PUBLIC_DOCS_URL}/docs/user-interface/foundation`
  - Components → `${process.env.NEXT_PUBLIC_DOCS_URL}/docs/user-interface/components`
  - Menu examples → `${process.env.NEXT_PUBLIC_DOCS_URL}/docs/menu-examples/overview`
- External/support links (no local page)
  - Raise support → `https://themeselection.com/support`
  - Documentation root → `${process.env.NEXT_PUBLIC_DOCS_URL}`
  - External link → `https://themeselection.com`
  - Menu levels demo and disabled menu → navigation-only, no backing page

## Not-found
- Catch-all not-found → `src/app/[lang]/[...not-found]/page.tsx`

---
Notes
- All dashboard/app pages live under `src/app/[lang]/(dashboard)/(private)/…`; actual runtime routes prepend the locale (e.g., `/en/dashboards/crm`).
- Front pages and help center live outside the locale scope and are linked with `target='_blank'` from the menu.
- External documentation/support entries in the menu are links only and intentionally have no local implementations.
