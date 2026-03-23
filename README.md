#Quantum-stock
QuantumStock UI & Core Features Update Walkthrough
This document highlights everything implemented across the app according to your requests for a modern, advanced management system.

1. Modern Theme System 🎨
Created an AppTheme Engine that handles Light, Dark, and System Default themes.
Used modern, premium color palettes (Slate, Indigo, Emerald) instead of generic colors.
Replaced flat styles with soft shadows, dynamic color variants, and rounded elegant cards throughout the app structure.
How to use: Go to the Inventory Screen, tap the Palette/Theme icon 🎨 on the top right, and switch themes instantly without restarting the app.
2. Advanced Due Management (বাকির খাতা) 📉
Smart Dashboard: The Due screen now has an aesthetic dashboard card showing total Outstanding Due and overall Collected Amount matching professional apps.
Grouped by Contact: Dues are now dynamically grouped by customer names.
Partial Payments: Tapping a customer opens a premium bottom sheet letting you view all their individual pending sets. You can make partial payments (e.g. paying 300 out of a 1000 bill), and it saves the exact date and amount in a Payment History timeline format.
3. Link Inventory "Sell" to "Due Book" 📦
Inside Inventory Screen, when you select items and Reduce Qty (Sell), there is now a new magical toggle: "Sell on Credit (Due)".
Turning this toggle ON shows fields for Customer Name and Phone.
Dynamic Math: It automatically calculates the exact Total Due = Product MRP × Quantity Reduced, aggregates all selected items, and generates an automatic Invoice note.
4. Hive Database Autopilot Migration 🛡️
To facilitate partial payments, a new 
DueRecordV2
 architecture was implemented safely behind the scenes.
Upon booting the updated app, there is an automatic migration script running in 
main.dart
 that seamlessly converts your existing older data format into the new format, so your past data is perfectly safe.
Verification
To verify these changes:

Try changing the Theme.
Select a product, reduce quantity, and enable the "Sell on Credit" toggle.
Visit the Due Dashboard and see the modern grouped contact list and try adding a partial payment.
