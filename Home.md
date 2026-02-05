## TennisMP Pre-Launch Checklist

- [ ] Set `USE_MOCK = false` in all pages:
  - [ ] pages/index/index.js
  - [ ] pages/activity-detail/index.js
  - [ ] pages/booking/index.js
  - [ ] pages/profile/index.js
  - [ ] pages/my-activities/index.js
- [ ] Configure cloud environment (verify `env` in app.js)
- [ ] Set up WeChat Pay (merchant ID, API key, callback URL)
- [ ] Deploy cloud functions (user, activity, pay)
- [ ] Initialize database collections (activities, registrations, users)
- [ ] Test full booking + payment flow in production environment



## TennisMP Feature Backlog

- [ ] **Contact Us**: Add popup with admin contact info (email/WeChat ID) + copy button
- [ ] **Terms & Conditions**: Create detail page or modal with full terms
- [ ] **About**: Consider making a dedicated page instead of simple modal
- [ ] **Event Reminders**: Push notification before event starts
- [ ] **Refund Flow**: Implement cancellation and refund request feature
- [ ] **Custom Pull-to-Refresh**: Add branded loading animation
- [ ] **Photo Gallery**: Display photos/videos from past events, allow admin to upload media per activity 📸
- [ ] **Late Cancellation Policy**: ⚠️ Warn if cancel after Tue 5PM; block booking after 2 warnings/month
- [ ] **Activity History Report**: Personal dashboard with past events & attendance stats 📊