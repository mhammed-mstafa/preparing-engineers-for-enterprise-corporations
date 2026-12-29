# Find the SOLID | Not Optional

الريبو الأصلي: `Anaks-CT/Resort_Management_BACKEND`
نسختي بعد الإصلاح: `mhammed-mstafa/Resort_Management_BACKEND` عند الكوميت `3456f62`

## Your work

راجعت ريبو Resort_Management_BACKEND: الأصل في Anaks-CT، ونسختي في mhammed-mstafa عند الكوميت 3456f62.
مشيت على مسار الحجز من الـ route للـ controller للـ service للـ repository للـ model، وقرأت الكود اللي بيتصل بيه.
سجلت كل مكان بيتكسر فيه مبدأ من SOLID: الملف والدالة والمبدأ بالاسم.
صلحت كل واحدة في أصغر جزء، ونقلت القواعد لملفات مسؤوليتها واحدة، وشغّلت الـ typecheck والـ tests: مفيش أخطاء.

## كيف وصلت للريبو والمخالفة

- دورت على ريبوهات عامة لمالكين هنود، و`Anaks-CT/Resort_Management_BACKEND` كان أنسب واحد: TypeScript + Express + Mongoose، وكل منطقه في مسار الحجز.
- مسار الحجز هو اللي فيه منطق الأعمال الحقيقي، فبدأت منه: route ثم controller ثم service ثم repository ثم model، وقرأت الكود اللي بيتصل بيهم.
- قارنت الحالة قبل الـ refactor (parent commit `5165a9b`) بالحالة بعده (`3456f62`)، ملف ورا ملف.
- كل مخالفة تحت مبنية على الكود نفسه: اسم الملف والدالة والمبدأ بالاسم، مش تخمين.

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

## 3. `src/services/booking.service.ts` : `searchSortBookingService` و `getBookingDetailsbyId`

- **المبدأ:** OCP
- **الانتهاك:**
  - `switch` على `sortBy` بيحوّل اسم العمود لاسم الحقل.
  - `switch` تاني على `sortOrder` بيحوّل `asc` و `des` لـ `1` و `-1`.
  - `getBookingDetailsbyId(id, field: "user" | "resort")` بتختار الفلتر من string.
  - أي عمود sort جديد أو نوع فلتر جديد معناه تعديل في الـ service.
- **الإصلاح:**
  - `SORT_FIELDS` و `SORT_DIRECTIONS` بقوا lookup tables في أول الملف.
  - الدالة بقت تاخد `sort.field` و `sort.direction` من الجدول، من غير `switch`.
  - `getBookingDetailsbyId` اتقسمت لدالتين: `getBookingsForUser` و `getBookingsForResort`.

## 4. `src/services/booking.service.ts` و الـ controllers : إنشاء الـ dependencies جوه الكلاس

- **المبدأ:** DIP
- **الانتهاك:**
  - كل service كان بيعمل الـ repository بتاعه بنفسه في الـ constructor: `new BookingRepositary()`, `new UserRepository()`, `new RoomRespositary()`.
  - `BookingService` كان مستورد `instance` من `config/razorpay` وبيعمل الـ HMAC بـ `crypto` جوه الكلاس.
  - كل controller كان بيعمل `const bookingService = new BookingService()` على مستوى الملف.
  - النتيجة: الكلاس مربوط بـ Mongo و Razorpay، ومفيش طريقة تستبدلهم في test.
- **الإصلاح:**
  - `repositories/interfaces/booking-repository.interface.ts`: `BookingReader`, `BookingWriter`, `BookingRevenueReader`.
  - `repositories/interfaces/room-repository.interface.ts` و `user-repository.interface.ts`: `RoomBookingReader` و `BookingUserReader`.
  - `payments/payment-gateway.ts`: interfaces `PaymentGateway` و `SignatureVerifier`.
  - `payments/razorpay-payment-gateway.ts`: الملف الوحيد اللي يعرف Razorpay SDK.
  - `container.ts`: composition root بيبني كل حاجة مرة واحدة وبيوزعها جاهزة.
  - `BookingService` بقى يستقبل `BookingReader & BookingWriter`, `BookingUserReader`, `RoomBookingReader`, `BookingPriceCalculator`, `PaymentGateway`.
  - الـ controller بقى `import { bookingService } from "../../container"`.

## 5. `src/repositories/baseRepositary.ts` : كلاس `BaseRepository`

- **المبدأ:** ISP
- **الانتهاك:**
  - الـ base بيدّي كل repository كل الـ methods: `getAll`, `populate`, `getOne`, `getByEmail`, `getById`, `create`, `count`, `findOneAndupdate`, `deleteById`.
  - `BookingRepositary` كان وارثهم كلهم، ومعاه `getByEmail` و `findOneAndupdate` وهو مش محتاجهم.
  - أي كود ماسك `BookingRepositary` يقدر ينادي methods مالهاش علاقة بالحجز.
- **الإصلاح:**
  - `BookingRepositary` بقى مش بيورث `BaseRepository` خالص.
  - بينفّذ 3 contracts صغيرة بس: `BookingReader`, `BookingWriter`, `BookingRevenueReader`.
  - كل consumer بياخد الـ interface اللي محتاجه، مثلاً `BookingReportService` بياخد `BookingRevenueReader` لوحده.

## 6. `src/repositories/baseRepositary.ts` : توقيعات الـ generics

- **المبدأ:** LSP
- **الانتهاك:**
  - `getAll<T>(...): Promise<T[]>` بيرجع Mongoose Query خام، مش array.
  - `deleteById<T>(id): Promise<T>` بيرجع نتيجة `deleteOne` ومتحوّلة لـ `T`.
  - `model` متعرّف `any`.
  - `getBookingCounts` كانت بتنادي `getAll<IResort>` وهي بتعدّ حجوزات.
  - الـ type بيوعد بحاجة والكود بيرجع حاجة تانية، فأي حد يثق في التوقيع بياخد قيمة غلط.
- **الإصلاح:**
  - كل method في `BookingRepositary` بترجع نوع حقيقي: `findById(): Promise<BookingSummary | null>`.
  - `deleteBooking()` و `markPaymentSuccessful()` و `cancelBooking()` بترجع `Promise<boolean>`.
  - `countBookings` بقت متعرّفة على إنها حجوزات، مش resorts.

## 7. `src/controllers/booking/bookingCRUD.ts` : دالة `bookingConfirmationPart1`

- **المبدأ:** SRP
- **الانتهاك:**
  - الـ handler كان بيعمل: إنشاء الحجز، إضافة الحجز لليوزر، إنشاء payment order، وخصم الـ points.
  - وكان فيه `setTimeout` 30 ثانية جوه الـ controller بيمسح الحجز غير المدفوع.
  - الـ timeout بيرجّع الـ points، ويشيل الحجز من اليوزر، ويفك تواريخ الأوض بـ 3 services.
  - قاعدة business في طبقة الـ HTTP، مش ممكن تتست، وشغالة في callback طاير.
- **الإصلاح:**
  - `services/booking-hold.service.ts`: `BookingHoldService` فيه القاعدة لوحدها.
  - الـ collaborators والـ timer كله injected (`Timer`, `RoomDateReleaser`, `BookingUserUpdater`)، فالتايمر ممكن يتست بـ fake.
  - الـ controller بقى سطر واحد: `bookingHoldService.scheduleRelease({ userId, booking, date })`.
