# Nexora Social — Admin Panel Starter

এটি Nexora Social-এর আলাদা Admin Panel তৈরির শুরুর প্যাকেজ। এখনো এটি লাইভ/ডেপ্লয় করা হয়নি এবং কোনো বাস্তব ব্যাংক পেমেন্ট চালু নেই।

## এই প্যাকেজে আছে
- Supabase PostgreSQL-এর প্রাথমিক database schema
- User, page, post, monetization application, payment request ও audit log টেবিল
- Admin role-এর জন্য নিরাপদ server-side setup-এর নির্দেশনা
- Next.js Admin Panel-এর প্রাথমিক page scaffold

## গুরুত্বপূর্ণ নিরাপত্তা
1. প্রথম Super Admin account তৈরি করুন Supabase Auth দিয়ে।
2. `app_metadata.role = "super_admin"` শুধু Supabase Dashboard/বিশ্বস্ত server-side Admin API দিয়ে সেট করবেন। কখনো browser/client থেকে role পরিবর্তনের সুযোগ দেবেন না।
3. `SUPABASE_SERVICE_ROLE_KEY` কখনো frontend বা GitHub-এ প্রকাশ করবেন না।
4. SQL চালানোর আগে Supabase project-এর backup নিন।
5. Bank account ও KYC নথি এই starter-এ সংগ্রহ/সংরক্ষণ করবেন না। Production-এ encrypted storage, strict access control, retention policy এবং উপযুক্ত payment/KYC provider দরকার।
6. Monetization threshold (১,০০০ followers + ১,০০০ watch hours) কেবল আপনার প্রস্তাবিত platform rule; watch time server-side যাচাই করতে হবে।

## সেটআপ
1. Node.js LTS এবং একটি Supabase project তৈরি করুন।
2. Supabase SQL Editor-এ `supabase/schema.sql` চালান।
3. `.env.example` কপি করে `.env.local` বানান এবং Supabase URL ও anon key বসান।
4. `npm install` করে Next.js app scaffold-এ Supabase SSR client যুক্ত করুন।
5. Production launch-এর আগে authentication, RLS, moderation, audit logging ও security test সম্পন্ন করুন।

## Admin access policy
- শুধু `app_metadata.role = 'super_admin'` থাকা account-ই Super Admin।
- Moderator role আলাদা এবং সীমিত permissions-সহ পরে যোগ করা যাবে।
- Super Admin role কখনো public sign-up flow দিয়ে দেওয়া যাবে না।

## এখনো যা করা হয়নি
- Live Gmail/Google OAuth এবং phone OTP integration
- Real admin authentication wiring
- User/content moderation actions
- Verified watch-time calculation
- Bank payout provider integration
- Deployment, domain, App Store / Play Store publishing
