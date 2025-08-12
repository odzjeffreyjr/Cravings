
# Cravings App

## Overview
Cravings App helps users track all their cravings and rewards them by automatically placing orders for their cravings after a certain period. The app incrementally increases the wait time for each craving until the user stops craving that item, helping to reduce addiction and promote healthier habits.

## Key Features

- **Craving Tracking:** Log and categorize cravings (food, drinks, snacks, etc.).
- **Automated Rewards:** Automatically place orders for cravings after a set waiting period (integrate with delivery APIs).
- **Incremental Wait Time:** Each fulfilled craving increases the wait time for the next reward, building resistance and reducing dependency.
- **Craving History:** View craving history, fulfillment dates, and wait time progression.
- **Analytics Dashboard:** Visualize craving frequency, fulfillment intervals, and progress toward reducing cravings.
- **Notifications:** Reminders for upcoming rewards, increased wait times, and healthy alternatives.
- **Customizable Craving Types:** Add, edit, or remove craving categories.
- **User Profiles:** Track individual progress, preferences, and statistics.
- **Goal Setting:** Set personal goals for reducing cravings or increasing wait times.
- **Order Management:** View, cancel, or modify pending orders.
- **Integration:** Connect with food delivery services (Uber Eats, DoorDash, etc.) for automated ordering.
- **Security & Privacy:** Secure user data management.

## Specifications

### Functional Requirements
- User registration and authentication
- Add, edit, and delete cravings
- Set initial wait time for each craving
- Automatic order placement after wait period
- Incremental increase of wait time after each fulfillment
- Craving history and analytics dashboard
- Push/email notifications
- Integration with third-party delivery APIs
- User profile management
- Goal setting and tracking

### Non-Functional Requirements
- Responsive UI (mobile and desktop)
- Secure user data storage
- Scalable backend for user and order management
- Error handling for failed orders or API issues
- Accessibility compliance

### Technical Stack (suggested)
- Frontend: React.js
- Backend: Node.js/Express
- Database: MongoDB or PostgreSQL
- Third-party APIs: Food delivery services
- Authentication: JWT or OAuth

## Future Enhancements
- Social features (share progress, compete with friends)
- AI-based craving prediction and suggestions
- Support for non-food cravings (shopping, entertainment)

---

Feel free to contribute or suggest new features!
