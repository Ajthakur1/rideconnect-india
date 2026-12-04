# RideConnect Phase 2: Booking Security and Payment Foundation

## Existing state and gaps
- The database already has the marketplace tables, a unique booking-number index, seller acceptance locking, and basic vehicle/date/passenger checks.
- Booking fares still come from browser-submitted amounts; booking and seller-request writes are separate; customers can directly alter booking/payment data; pending bookings already create commission records without earned/reversed lifecycle states.
- Payments already record amount, method, status, provider transaction ID, and timestamps, but lack currency and a distinct provider reference. No trip duration/end time is stored.

## Build
1. Add trusted database operations for creating a booking and its seller request atomically. Derive price, service fee, seller, and commission values from stored vehicle/seller/settings data; keep the existing booking-number generator and seller acceptance flow.
2. Restrict direct customer/seller writes to booking, request, payment, and commission financial fields. Keep owner-scoped reads and admin controls; route admin status changes through a validated operation.
3. Enforce dates, passengers, vehicle/seller eligibility, valid status transitions, and one accepted booking per vehicle per pickup date. The date-level lock is conservative because current records have no end time; it prevents overlap but also blocks a second trip that day.
4. Keep commission pending until trip completion, mark it earned on completion, and reversed on cancellation/refund. Add payment currency, provider, provider reference, and update timestamp; standardize payment states while preserving existing records. No gateway or card data is added.
5. Update the existing booking screen to use the trusted operation without changing the homepage or redesigning the flow.

## Verification
- Exercise booking creation, exact fare/commission values, seller acceptance and duplicate acceptance, same-vehicle same-date conflict, cancellation, and payment/commission state transitions.
- Verify owner/admin access and that other customers/sellers cannot write or read protected records. Report any test that cannot be run as unverified.

## Technical details
- Apply schema/function/policy changes through the Lovable database migration tool; use the existing generated database client and PostgreSQL functions.
- Use the existing fare model: local package, outstation distance rate, airport transfer, rental daily rate, plus the configured service fee. Database code recalculates from trusted inputs.
- Preserve legacy payment rows by mapping existing `completed` payments to `succeeded`; preserve existing settled commissions.
