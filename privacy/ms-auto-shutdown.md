# MS Auto Shutdown: privacy

[العربية](#خصوصية-ms-auto-shutdown)

Last changed: 23 December 2026

MS Auto Shutdown has no account, no advertising and no statistics. MS Tools runs no server for it.

**What stays on your PC**

To know when the work is finished, the program looks at which programs are running. For the ones you tick, and the ones that take work over from them (Media Encoder, Internet Download Manager), it looks at how busy they are, at the names, sizes and times of the files they are writing, and at the lists some of them keep of their own work, such as Media Encoder's log or Steam's list of games. When an export has ended, it opens the file and looks for the mark that says it is complete.

It keeps a few small files on your PC: your settings, a log of its last timers without any file name, and a mark that says this PC is activated. That mark is made from your key and from Windows' own number for this PC, and neither can be read back from it. The key itself is not kept. The version from the Microsoft Store also keeps when your free trial began and when the program was last used.

None of this is sent anywhere.

**What is sent, and when**

1. **Your licence key, when you press Activate.** It goes to Gumroad (gumroad.com), the shop that sold it, to check that it is real. Only the key, which program it is for and the program's version are sent. Gumroad counts how often a key was activated, and MS Tools can see that number.
2. **The phone message, only if you set it up.** Just before the PC acts, one line goes through the free service ntfy (ntfy.sh) to the app on your phone. It says that the work is finished, or how much of it failed, and what the PC does now. If you cancel after that, a second line says so. The button "Send a test" sends a test line. No message holds a file name, your name or the name of your PC. It travels under a long random name that only you and ntfy know. Turn it off in the same place and nothing is sent any more.
3. **The question for a newer version, only in the version from Gumroad.** At every start, and once a day while it is open, it asks GitHub (github.com) for the newest version. Nothing about you or your PC is in the question. The new version is downloaded only while "Download new updates automatically" is on, or when you press "Update now". The version from the Microsoft Store does none of this: Microsoft updates it.

Like every service on the internet, Gumroad, ntfy and GitHub see the internet address a request comes from. Their own privacy pages say how long they keep it.

**If you buy**

Gumroad handles the payment. MS Tools never sees your full card number. It sees your order: the e-mail address and the name you gave, your country, what you bought, when and for how much, and the page you came from. It uses this only to help you with this program.

**Deleting it**

The version from the Microsoft Store: uninstall it, and everything it kept on that PC is deleted with it.

The version from Gumroad: uninstalling leaves those small files on your PC, so that a new installation needs no new activation. To delete them too, delete the folder `%LOCALAPPDATA%\MS Tools\MS Auto Shutdown`.

The record of your purchase is kept by Gumroad. Reply to your Gumroad receipt and MS Tools will help you with it.

**Questions**

Write to editorsultan.2026@gmail.com, or reply to your Gumroad receipt.

---

<div dir="rtl">

# خصوصية MS Auto Shutdown

آخر تعديل: 23 ديسمبر 2026

لا يحتاج MS Auto Shutdown إلى حساب، وليس به إعلانات ولا إحصاءات. ولا تشغّل MS Tools أي خادم له.

**ما يبقى على جهازك**

ليعرف متى ينتهي العمل، ينظر البرنامج إلى البرامج التي تعمل على جهازك. أما البرامج التي علّمت عليها، والبرامج التي تستلم العمل منها (ميديا إنكودر وInternet Download Manager)، فينظر إلى مدى انشغالها، وإلى أسماء الملفات التي تكتبها وأحجامها وأوقاتها، وإلى ما تسجّله بعض هذه البرامج عن عملها، مثل سجل ميديا إنكودر أو قائمة ألعاب ستيم. وعندما ينتهي تصدير، يفتح الملف ليبحث عن العلامة التي تدل على أنه اكتمل.

ويحتفظ بملفات صغيرة قليلة على جهازك: إعداداتك، وسجل بآخر المؤقتات دون أي اسم ملف، وعلامة تقول إن هذا الجهاز مفعّل. تُصنع هذه العلامة من مفتاحك ومن رقم ويندوز الخاص بهذا الجهاز، ولا يمكن استخراج أي منهما منها. أما المفتاح نفسه فلا يُحفظ. وتحتفظ نسخة متجر مايكروسوفت أيضًا بوقت بداية تجربتك المجانية ووقت آخر استخدام للبرنامج.

ولا يُرسل شيء من هذا إلى أي مكان.

**ما يُرسل، ومتى**

1. **مفتاح الترخيص، عندما تضغط «تفعيل».** يذهب إلى Gumroad (gumroad.com)، وهو المتجر الذي باعه، للتأكد من صحته. ولا يُرسل سوى المفتاح، والبرنامج الذي يخصه، ورقم إصداره. ويعدّ Gumroad مرات تفعيل كل مفتاح، ويمكن لـ MS Tools رؤية هذا العدد.
2. **رسالة الهاتف، فقط إذا أعددتها.** قبل أن ينفّذ الجهاز مباشرة، يمر سطر واحد عبر خدمة ntfy المجانية (ntfy.sh) إلى التطبيق على هاتفك. يقول إن العمل انتهى، أو كم جزءًا منه فشل، وما سيفعله الجهاز الآن. وإذا ألغيت بعد ذلك، يخبرك سطر ثانٍ. ويرسل زر «إرسال تجربة» سطرًا للتجربة. ليس في أي رسالة اسم ملف، ولا اسمك، ولا اسم جهازك. وتمر الرسالة تحت اسم عشوائي طويل لا يعرفه غيرك وغير ntfy. أوقفها من المكان نفسه فلا يُرسل شيء بعدها.
3. **السؤال عن إصدار أحدث، فقط في نسخة Gumroad.** عند كل تشغيل، ومرة كل يوم ما دام مفتوحًا، يسأل GitHub (github.com) عن أحدث إصدار. وليس في السؤال شيء عنك أو عن جهازك. ولا يُنزَّل الإصدار الجديد إلا إذا كان «تنزيل التحديثات الجديدة تلقائيًا» مفعّلًا، أو إذا ضغطت «حدِّث الآن». أما نسخة متجر مايكروسوفت فلا تفعل شيئًا من هذا، لأن مايكروسوفت هي التي تحدّثها.

ومثل أي خدمة على الإنترنت، ترى Gumroad وntfy وGitHub عنوان الإنترنت الذي جاء منه الطلب. وتوضح صفحات الخصوصية الخاصة بها مدة احتفاظها به.

**إذا اشتريت**

تتولى Gumroad الدفع، ولا ترى MS Tools رقم بطاقتك كاملًا أبدًا. ترى طلبك فقط: البريد والاسم اللذين كتبتهما، وبلدك، وما اشتريته ومتى وبكم، والصفحة التي جئت منها. ولا تستخدم ذلك إلا لمساعدتك في هذا البرنامج.

**الحذف**

نسخة متجر مايكروسوفت: احذفها من ويندوز، فيُحذف معها كل ما احتفظت به على ذلك الجهاز.

نسخة Gumroad: يترك الحذف هذه الملفات الصغيرة على جهازك، حتى لا تحتاج إلى تفعيل جديد إذا ثبّتها مرة أخرى. ولحذفها أيضًا، احذف المجلد <code dir="ltr">%LOCALAPPDATA%\MS Tools\MS Auto Shutdown</code>.

يحتفظ Gumroad بسجل عملية الشراء. رُدّ على رسالة الإيصال من Gumroad وستساعدك MS Tools في ذلك.

**للأسئلة**

اكتب إلى editorsultan.2026@gmail.com، أو رُدّ على رسالة الإيصال من Gumroad.

</div>
