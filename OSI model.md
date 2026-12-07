OSI Model – Open Systems Interconnection
1. What is the OSI Model?
الـ OSI Model هو نموذج بيتكون من Seven Logical Layers، وكل Layer ليها وظيفة معينة في عملية إرسال واستقبال البيانات بين الأجهزة.

الـ 7 Layers بالترتيب:
1. Application Layer
2. Presentation Layer
3. Session Layer
4. Transport Layer
5. Network Layer
6. Data Link Layer
7. Physical Layer
2. What Happens When We Open a Website?
لما بنفتح Website، البيانات بتمر على الـ Seven Layers، وكل Layer بتضيف جزء معين أو بتنفذ وظيفة معينة.
1. Application Layer
- بنفتح الـ Browser ونستخدم Protocol زي HTTP أو HTTPS.
- البروتوكولات دي بتتعامل مع الـ Web Request اللي بنبعتها للموقع.
يعني: دي الطبقة اللي بيبدأ فيها التعامل مع طلب فتح الـ Website.
2. Presentation Layer
قبل ما الـ Request يخرج من الجهاز، مش بنبعت الـ Hostname مباشرة، لكن لازم نعمل:

Resolve Hostname

وده معناه إننا بنجيب الـ IP Address المرتبط بالـ Domain Name عن طريق الـ DNS (Domain Name System).

عملية الـ DNS Resolution بتمر بالمراحل دي:
1. DNS Recursive Resolver
2. Root Name Server
3. TLD Name Server
4. Authoritative Name Server
بما إننا بنستخدم HTTPS، لازم البيانات تكون Encrypted عن طريق TLS أو SSL، وده مسؤول عن عملية التشفير (Encryption).
3. Session Layer
بعد كده بنطلب من الـ Operating System إنه ينشئ Network Socket.

وده بيكون بداية الـ Connection الحقيقي.

الـ Socket عبارة عن Object بيجمع معلومات عن:
- مين بيكلم مين؟
- الاتصال بيتم عن طريق إيه؟
- إيه الـ Ports المستخدمة؟
ودي بيانات الـ Operating System بيحتفظ بيها عشان نقدر نبعت ونستقبل البيانات من خلالها.

وظيفة الـ Socket:
- بنحدد الـ Destination Port اللي عايزين نتواصل معاه.
- الـ Operating System بيخصص لنا Source Port مفتوح نستخدمه.
- بنستقبل الرد على الـ Source Port ده.
- بنحدد الـ Properties والبروتوكول اللي هنستخدمه بعد كده.
4. Transport Layer
بعد كده بنتعامل مع بروتوكول TCP (Transmission Control Protocol).

بناخد الـ HTTP Data ونضيف عليها TCP Header، فالناتج بيكون:

TCP Segment = Data + TCP Header

وبنحدد فيه الـ Source والـ Destination Ports.

كمان الـ TCP بيساعدنا نضمن وصول البيانات بالترتيب، وده عن طريق:
- Sequence Number: بنستخدمه لترتيب أجزاء البيانات.
- Acknowledgment Number: بنستخدمه عشان نعرف إذا كانت البيانات وصلت ولا لأ.
ولو البيانات موصلتش، بنقدر نعرف إن فيه جزء محتاج إعادة إرسال.
5. Network Layer
بعد كده بنستلم الـ TCP Segment ونضيف عليه IP Header، فالناتج بيكون:

IP Packet = TCP Segment + IP Header

الـ IP Header بيحتوي على:
- Source IP Address: عنوان الـ IP الخاص بالمصدر.
- Destination IP Address: عنوان الـ IP الخاص بالوجهة.
وده كله بيحصل في الـ Network Layer.
6. Data Link Layer
بعد كده البيانات بتطلع من الـ IP وتروح للـ Ethernet.

الـ Ethernet بيضيف:
- Ethernet Header
- Ethernet Footer
وبكده بتتحول البيانات إلى:

Ethernet Frame

والـ Ethernet Header بيحتوي على:
- Preamble
- Destination MAC Address
- Source MAC Address
- EtherType or Size
الـ MAC Address أو Physical Address بيحدد الجهاز على مستوى الشبكة المحلية.

وفي المرحلة دي، الـ Frame بيكون عليها الـ MAC Address الخاص بالـ Router بتاعنا كوجهة للانتقال للخطوة التالية.

كمان بنستخدم بروتوكول:

ARP (Address Resolution Protocol)

وده بيكون ضمن الـ Data Link Layer.
7. Physical Layer
دي آخر Layer، وفيها البيانات بتنتقل من خلال الـ Cables في صورة:

Electrical Signals

وبنتعامل هنا مع مفهوم اسمه Line Code.

الـ Line Code هو الـ Pattern اللي بيتم استخدامه لتمثيل الـ Digital Data عن طريق مستويات أو أنماط الجهد الكهربائي (Voltage).
