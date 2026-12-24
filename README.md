# LAB 10 — مختبر أبحاث الديناميكا الهوائية الفضائية | Aerospace Aerodynamics Research Lab

مختبر جامعي تفاعلي ضمن **MURTAZA ENGINEERING & TECHNOLOGY LABS** — المطور مرتضى / Developer Mortada.

- **المعاينة Live Preview:** https://murtaza-omr.github.io/lab-aerodynamics/
- **المستودع Repository:** https://github.com/Murtaza-omr/lab-aerodynamics
- **المنصة الموحدة Unified Platform:** https://murtaza-omr.github.io/murtaza-engineering-labs/
- **منصة المطور Mortada Platform:** https://murtaza-omr.github.io/

## ماذا يفعل؟ What it does
- مقاطع NACA رباعية الأرقام (جاهزة أو مخصصة m/p/t) تُحلّ فعلياً بطريقة اللوحات Source/Vortex Panel Method (Hess & Smith) مع شرط كوتا: توزيع ضغط Cp، معامل رفع Cl، معامل عزم Cm,c/4.
- نموذج لزج تجريبي **موسوم**: احتكاك سطحي صفحي/مضطرب مختلط، عامل شكل Hoerner، تصحيح رفع لزج، زاوية انهيار تقديرية وسلوك ما بعد الانهيار.
- جناح محدود الباع: CL وCD مع السحب المستحث CL²/(π·AR·e) وقوى رفع/سحب بالنيوتن.
- غلاف جوي ISA + لزوجة سوذرلاند: Re وMach وq وتصحيح برانتل–غلاويرت (M<0.7).
- طبقة حدية صفيحة مستوية (بلاسيوس / قانون 1/7) وموضع انتقال تقديري.
- نفق هواء تعليمي: جسيمات تُدفع بحقل السرعة المحسوب من حل اللوحات.
- مقارنة مقطع ثانٍ، استيراد قطبية CSV مقاسة مع RMS، تصدير المسح CSV/JSON ومنحنى Cp بصيغة PNG، لوحة تحكم 12 مؤشراً، ثنائي اللغة عربي RTL/إنجليزي، مساعد صابونة AI.

NACA 4-digit sections (presets or custom m/p/t) solved live with a Hess & Smith source/vortex panel method and Kutta condition: Cp distribution, Cl, Cm,c/4. A **labelled** empirical viscous model (mixed skin friction, Hoerner form factor, viscous lift correction, estimated stall and post-stall behaviour), finite-wing CL/CD with induced drag and lift/drag forces in newtons, ISA atmosphere with Sutherland viscosity (Re, Mach, q, Prandtl–Glauert for M<0.7), flat-plate boundary layer (Blasius / 1/7-power) with estimated transition, an educational wind tunnel whose particles ride the computed panel velocity field, second-section comparison, measured-polar CSV import with RMS, sweep CSV/JSON export and Cp-chart PNG export, a 12-indicator dashboard, Arabic RTL/English, and the Sabouna AI assistant.

## طريقة الاستخدام How to use
1. اختر مقطع NACA أو خصّص m/p/t. Pick a NACA section or customise m/p/t.
2. حرّك زاوية الهجوم α والسرعة والارتفاع والوتر والباع والكفاءة والخشونة. Move α, speed, altitude, chord, span, efficiency and roughness.
3. راقب لوحة التحكم ونفق الهواء ومنحنيات Cp والقطبية والطبقة الحدية. Watch the dashboard, tunnel, Cp, polars and boundary layer.
4. قارن مقطعاً ثانياً، واستورد CSV بصيغة `alpha,cl,cd`، وصدّر المسح CSV/JSON أو منحنى Cp PNG. Compare a second section, import an `alpha,cl,cd` CSV, export the sweep (CSV/JSON) or the Cp chart (PNG).
5. اسأل صابونة AI عن بياناتك الحالية. Ask Sabouna AI about your current data.

## حدود النموذج Model limits
نموذج تعليمي مبسّط موسوم صراحة: **ليس CFD ولا قياسات نفق هواء حقيقية، ولا يُستخدم لتصميم طائرة فعلية.** الانسياب كامن لا لزج (لا انفصال محسوب)، السحب والانهيار تقديرات تجريبية، الطبقة الحدية لصفيحة مستوية، الجناح مستطيل بلا التواء.
Explicitly labelled simplified teaching model: **not CFD, not real wind-tunnel measurements, never for designing a real aircraft.** Inviscid potential flow (no computed separation), empirical drag/stall estimates, flat-plate boundary layer, rectangular untwisted wing.

المراجع References: Anderson, *Fundamentals of Aerodynamics*; Abbott & Von Doenhoff, *Theory of Wing Sections*; Hess & Smith (1967); Hoerner, *Fluid-Dynamic Drag*; ISA atmosphere.

## التواصل Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada**
