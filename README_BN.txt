JALAL QUIZ BATTLE — মোবাইল থেকে APK বানানোর জন্য প্রস্তুত প্রজেক্ট

এই ZIP-এর মধ্যে Android অ্যাপের সোর্স কোড এবং GitHub Actions বিল্ড ফাইল দেওয়া আছে। GitHub-এর বিনামূল্যের cloud build দিয়ে APK তৈরি করা যাবে; আপনার নিজের কম্পিউটার লাগবে না। তবে GitHub অ্যাকাউন্ট ও প্রজেক্টের ফাইল GitHub-এ আপলোড করতে হবে।

মোবাইল থেকে APK বানানোর ধাপ:
১) ZIP ফাইলটি ফোনে Extract করুন।
২) Chrome-এ https://github.com খুলে নিজের অ্যাকাউন্টে Sign in করুন বা অ্যাকাউন্ট তৈরি করুন।
৩) New repository তৈরি করুন। নাম দিন JALAL-QUIZ-BATTLE এবং Public নির্বাচন করে Create repository চাপুন।
৪) নতুন repository-তে Add file > Upload files চাপুন। Extract করা JALALQuizBattleAndroid ফোল্ডারের ভেতরের সব ফাইল ও ফোল্ডার আপলোড করুন। খেয়াল রাখবেন .github ফোল্ডারটিও আপলোড করতে হবে।
৫) Commit changes চাপুন।
৬) repository-র Actions ট্যাবে যান। “Build JALAL QUIZ BATTLE APK” workflow খুলে Run workflow চাপুন (push-এর পর workflow নিজেও শুরু হতে পারে)।
৭) Build শেষ হলে ওই run-এর পেজের নিচে Artifacts অংশে JALAL-QUIZ-BATTLE-APK চাপুন। ZIP ডাউনলোড হবে।
৮) ZIP Extract করুন। app-debug.apk ফাইলটি চাপুন এবং Android চাইলে এই উৎস থেকে ইনস্টল করার অনুমতি দিন।

অ্যাপের বৈশিষ্ট্য:
- Portrait / ফুলস্ক্রিন Android অ্যাপ
- TikTok Guest Call-এ স্ক্রিন শেয়ারের উপযোগী বড় প্রশ্ন ও উত্তর
- ৩৩টি প্রশ্ন ও দুই দল
- উত্তর নির্বাচন আপনার নিয়ন্ত্রণে
- সঠিক/ভুল রঙের অ্যানিমেশন, টাইমার ও স্কোরবোর্ড
- HTML অ্যাসেট লোকাল; কুইজ চালাতে ইন্টারনেট লাগে না

গুরুত্বপূর্ণ:
- এই ZIP নিজে APK নয়; এটি APK তৈরির প্রস্তুত প্রজেক্ট।
- GitHub-এ Public repository করলে সোর্স কোড অন্যরাও দেখতে পারবে। ব্যক্তিগত রাখতে চাইলে Private repository ব্যবহার করা যায়; GitHub Actions ব্যবহারের সীমা/সুবিধা অ্যাকাউন্টভেদে বদলাতে পারে।
- এখানে APK কম্পাইল করে পরীক্ষা করা হয়নি।
