# Find the SOLID | Not Optional

الريبو الأصلي: `Anaks-CT/Resort_Management_BACKEND`
نسختي بعد الإصلاح: `mhammed-mstafa/Resort_Management_BACKEND` عند الكوميت `3456f62`
main repo: https://github.com/Anaks-CT/Resort_Management_BACKEND
my fork: https://github.com/mhammed-mstafa/Resort_Management_BACKEND

## Your work

راجعت ريبو Resort_Management_BACKEND: الأصل في Anaks-CT، ونسختي في mhammed-mstafa عند الكوميت 3456f62.
مشيت على مسار الحجز من الـ route للـ controller للـ service للـ repository للـ model، وقرأت الكود اللي بيتصل بيه.
سجلت كل مكان بيتكسر فيه مبدأ من SOLID: الملف والدالة والمبدأ بالاسم.
صلحت كل واحدة في أصغر جزء، ونقلت القواعد لملفات مسؤوليتها واحدة، وشغّلت الـ typecheck والـ tests: مفيش أخطاء.


## 1. `src/services/booking.service.ts` : كلاس `BookingService`

- **المبدأ:** SRP
- **الانتهاك:** كلاس واحد شايل 6 شغلات مختلفة:
  - بيحسب سعر الأوضة وخصم العضوية.
  - بيحسب الضريبة وقواعد الـ points.
  - بيعمل Razorpay order.
  - بيتحقق من توقيع الدفع بـ HMAC بنفسه.
  - بيطلّع تقارير الإيرادات (`getResortRevenue`, `getMonthlyRevenue`, `getBookingCounts`).
  - بيحوّل documents جاية من Mongo لشكل الـ API في `searchSortBookingService` و `getBookingDetailsbyId`.
- **النتيجة:** تعديل في الضريبة أو في تقرير إيرادات بيلمس نفس الملف اللي فيه الدفع.
- **الإصلاح:** اتقسم لملفات، كل واحد ليه شغلة واحدة:
  - `domain/pricing/booking-price-calculator.ts`: الفلوس كلها (subtotal، tax، points، minimum payable) وبقت pure.
  - `payments/razorpay-payment-gateway.ts` و `payments/hmac-signature-verifier.ts`: الدفع والتوقيع.
  - `services/reporting/booking-report.service.ts`: تقارير الإيرادات.
  - `mappers/booking.mapper.ts`: شكل الحجز في الـ API في مكان واحد.
  - `BookingService` بقى بينسّق بينهم بس.

## 2. `src/services/booking.service.ts` : دالة `createBooking`

- **المبدأ:** OCP
- **الانتهاك:** خصم العضوية كان سلسلة شروط على الـ string:
  - `if (userType === "platinum")` خصم 5%.
  - `else if (userType === "diamond")` خصم 15%.
  - `else` السعر الكامل.
  - أي tier جديد معناه تعديل الدالة نفسها.
- **الإصلاح:**
  - `domain/pricing/user-tier.ts`: `TIER_BENEFITS` جدول فيه كل tier ونسبة الخصم بتاعته.
  - `domain/pricing/pricing-policy.ts`: `TierPricingPolicy` بيقرأ من الجدول ويحسب السعر.
  - إضافة tier بقت سطر في الجدول، من غير أي تعديل في الـ service.
