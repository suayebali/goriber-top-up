গরিবের Top Up — ডেমো

এটি STATIC DEMO; বাস্তব Nagad payment, Admin login, database বা diamond delivery নেই।
এ অবস্থায় কাস্টমারের কাছ থেকে টাকা নেবেন না।

লোকালি পরীক্ষা: index.html ফাইলটি Chrome-এ খুলুন।

ডেমো অনলাইনে প্রকাশ:
1. GitHub-এ একটি repository তৈরি করুন।
2. index.html, style.css, app.js ও README_BN.txt আপলোড করুন।
3. Settings > Pages > Deploy from a branch নির্বাচন করুন।
4. main branch এবং /(root) বেছে Save দিন।
5. GitHub Pages প্রদত্ত URL-এ ডেমো দেখা যাবে।

লাইভ automatic Nagad-এর আগে:
- একজন অভিভাবক/প্রাপ্তবয়স্ক বৈধ ব্যবসার দায়িত্বশীল ব্যক্তি Nagad-এর সঙ্গে merchant onboarding ও e-commerce gateway অনুমোদন নেবেন।
- Nagad-এর কাছ থেকে অফিসিয়াল integration guide, sandbox/live credentials, fees, settlement ও refund policy নেবেন।
- বাস্তব সাইটে backend, database এবং server-side admin authentication দরকার।
- Merchant private key শুধু server secrets-এ থাকবে; কখনো HTML/JavaScript, GitHub বা চ্যাটে নয়।
- Callback পেলেই paid ধরা যাবে না। সার্ভার থেকে Nagad-এর নির্দেশিত পদ্ধতিতে payment status, order ID ও amount যাচাই করে তবেই paid করতে হবে।
- Free Fire diamond delivery-এর জন্য বৈধ/অনুমোদিত supplier ব্যবস্থা নিশ্চিত করতে হবে।
- Player ID ছাড়া game password/OTP কখনো চাইবেন না।
- Terms, Privacy, Refund/Support ও Contact পেজ যোগ করতে হবে।

Personal Nagad নম্বর automatic gateway নয়। Nagad-এর অনুমোদন ও credentials ছাড়া আসল automatic payment চালু করা সম্ভব নয়।
