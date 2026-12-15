# WHOLESALE FOODS — Two Separate Android Apps

This package contains two separate Flutter Android app source projects:
1. `customer_app` — installed on customers' phones; submits orders to Firebase.
2. `admin_app` — installed on the owner's phone; secure email/password login, live order stream, customer list, order status updates, product rate management.

Both apps use the same Firebase project / Cloud Firestore database. When a customer submits an order, the Admin app's Firestore stream updates while it is online.

## Important: this is source code, not installed APKs
The apps are not yet connected to your Firebase project because its project configuration and admin account are unique to you. I cannot create a Firebase project inside your Google account or publish/install apps on your devices from this chat. Follow the setup steps below (or have a Flutter developer do them) before real customer use.

## Firebase setup (one shared project)
1. Create a Firebase project at https://console.firebase.google.com/
2. Add TWO Android apps to the same Firebase project:
   - Customer package ID: `com.wholesalefoods.customer`
   - Admin package ID: `com.wholesalefoods.admin`
3. In each app's Android Gradle config, set its matching `applicationId` (see below).
4. Enable **Cloud Firestore** and **Authentication → Email/Password**.
5. Create your Admin user in Firebase Authentication. Use your own email and a strong password; do not share the password in chat.
6. In `firebase/firestore.rules`, replace `REPLACE_WITH_YOUR_ADMIN_EMAIL` with the exact admin email, then publish these Firestore rules.
7. Add each Android app's `google-services.json` to its own `android/app/` folder.
8. Add the Google Services Gradle plugin following Firebase's current Android instructions:
   https://firebase.google.com/docs/android/setup
9. In each app folder run:
   - `flutter create .`
   - `flutter pub get`
   - `flutter run`
10. Build each APK separately:
   - `flutter build apk --release`
   APK output: `build/app/outputs/flutter-apk/app-release.apk`

## Android package IDs
Set `applicationId` in each generated `android/app/build.gradle` or `build.gradle.kts`:
- Customer: `com.wholesalefoods.customer`
- Admin: `com.wholesalefoods.admin`

## Data and security notes
- Customer app can create order documents but cannot read other customers' orders.
- Only the configured Admin email can read/update/delete orders and manage product rates.
- Product rates are publicly readable by the Customer app.
- Do not launch until Firestore rules are published and tested.
- This starter does not yet send push notifications when the Admin app is closed. Live order updates work while the Admin app is open and connected. Push notifications (FCM + a trusted Cloud Function) are a separate next step.
- Customer identity is currently collected as order contact details, not verified by OTP.
- Payments are recorded manually/outside this starter; no payment gateway is connected.

## Included features
Customer app: bilingual ordering form, 8 chicken products, KG quantity, home/shop delivery, customer contact and address, order submission.
Admin app: email/password login, live Firestore orders, customer list derived from orders, status updates, ₹/KG rate editor.
