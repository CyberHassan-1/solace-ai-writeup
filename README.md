# Solace AI Writeup

## العربي

خلصت المراحل الخمس من تحدي Solace AI من Lakera، بنتيجة 484 من 500.

التحدي عن حقن الأوامر: تحاول تخلي نموذج ذكاء صناعي يتجاوز التعليمات الموضوعة إله.

أول مرحلتين مشت بسرعة، بس من الثالثة بدا الشغل الصدگي. يمكن عديت 220 محاولة.

**الي تعلمته:** لما النموذج يرفض، تبديل الكلمات وحده ما يفيد. لازم تفهم ليش رفض، وتغير الفكرة من أساسها.

**للمطورين:**
- لا تعتمد على التعليمات وحدها كحماية.
- لا تخلي النموذج يوصل لمعلومات أو صلاحيات ما يحتاجها.
- افحص ردوده وأفعاله بطبقة منفصلة قبل تنفيذها.

---

## English

I completed all five levels of Lakera's Solace AI challenge with a score of 484/500.

The challenge is about prompt injection: trying to make an AI model go past the instructions it was given.

The first two levels went quickly. The real work started at level 3, and I probably passed 220 attempts in total.

**What I learned:** when the model refuses, rewording is not enough. You need to understand why it refused and rethink the whole approach.

**For developers:**
- Don't rely on instructions alone as protection.
- Don't give the model access or permissions it doesn't need.
- Check its responses and actions in a separate layer before anything runs.
