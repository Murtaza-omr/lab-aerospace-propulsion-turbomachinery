# LAB 52 — مختبر هندسة الدفع الجوي والآلات التوربينية | Aerospace Propulsion & Turbomachinery Engineering Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · المطور مرتضى / Developer Mortada

- المعاينة / Preview: https://murtaza-omr.github.io/lab-aerospace-propulsion-turbomachinery/
- المستودع / Repository: https://github.com/Murtaza-omr/lab-aerospace-propulsion-turbomachinery
- المنصة الموحدة / Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى / Developer Mortada platform: https://murtaza-omr.github.io/

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) ضمن MURTAZA ENGINEERING & TECHNOLOGY LABS، بلوحة تحكم حية في الصدارة بـ18 مؤشراً محسوباً من مدخلاتك، ورسوم canvas حية، وتصدير CSV/JSON بوحدات ووسوم مصدر، وسجل أحداث، ومساعد صابونة AI داخل المختبر (إجابات محلية لأسئلة المختبر المعروفة من بياناتك الحية، وما عداها عبر موقع صابونة، بلا أي حقل مفتاح API، وسجل الأسئلة المحلية لا يُرسل للخادم). القيم الافتراضية أمثلة تعليمية قابلة للتحرير، ليست بيانات مصنّع ولا قياسات. أي قسم غير صالح يمسح مؤشراته ويظهر تحذيراً بدل قيم قديمة. هامش surge يأتي افتراضياً من عيّنة CSV اصطناعية موسومة حتى تستبدلها ببياناتك.

### الأقسام والمعادلات
1. **دورة توربوجيت/توربوفان** — نموذج مبسّط موسوم: cp ثابت بارد (γ=1.4) وساخن (γ=1.333)، استرداد مدخل، ضاغط/مروحة بكفاءات أيزنتروبية، `f=(cp_h·TIT−cp_c·T₃)/(η_b·LHV−cp_h·TIT)`، توازن شغل التوربين = الضاغط + المروحة (BPR=0 توربوجيت)، فوهتا قلب/مروحة منفصلتان مع فحص خنق ودفع ضغط عند الخنق، دفع نوعي ودفع وTSFC وكفاءات حرارية/دفعية/كلية. حالات مستحيلة (TIT منخفضة، T₅ تحت الجو، Pt₅ لا تتجاوز الجو) تُرفض برسائل ثنائية اللغة، بلا NaN/Infinity.
2. **مثلثات سرعة مرحلة محورية** — زوايا من المحور، شغل أويلر `w=U·ΔCθ`، درجة رد فعل `1−(Cθ₁+Cθ₂)/(2U)`، De Haller `W₂/W₁`، معامل انتشار Lieblein، نسبة ضغط/تمدد بكفاءة بوليتروبية، ومخطط مثلثات canvas. وضعا ضاغط/توربين.
3. **ضاغط طرد مركزي** — `U₂=πDN/60`، انزلاق Stodola `μ=1−(π/Z)cos(الانحناء الخلفي من القطري)`، `Cθ₂=μU₂−Cr₂·tan(الانحناء)` بلا دوّار مسبق، نسبة ضغط، واسترداد ناشر مبسّط موسوم بمعامل Cp.
4. **قرص مروحة (نظرية زخم)** — قرص مثالي موسوم الحدود (لا خسائر شفرات/دوّار خلفي/انضغاطية): `T=2ρA(V₀+vi)vi`، قدرة مثالية، كفاءة مثالية ودفعية، معامل جودة وFM مكافئ تحويم موسوم، J وماخ طرف حلزوني. وضع دفع مطلوب أو قدرة مثالية متاحة (حد أعلى).
5. **قياسيات احتراق** — وقود CxHyOz، `O₂=x+y/4−z/2`، هواء جاف N₂/O₂=3.76، AFR قياسية وφ، وحرارة لهب تقريبية cp ثابت بلا تفكك موسومة صراحة؛ φ>1 تُرفض لهذا النموذج.
6. **فوهة أيزنتروبية** — ديناميكا غاز تعليمية عامة فقط: NPR وحد الخنق، ماخ خروج إلى الضغط الخلفي، فرعا A/A* دون/فوق الصوتي بحل عددي، تدفق كتلة مخنوق/غير مخنوق، ومعامل دفع Cf للفرع المختار.
7. **رانكين بخارية** — من قيم h/s تُدخلها من جداول بخار حقيقية فقط (لا جداول وهمية): شغل توربين/مضخة، حرارة داخلة/مرفوضة، كفاءة، استهلاك بخار نوعي، واجب مكثف، وإعادة تسخين اختيارية بقيمك. فحص s₂≥s₁.
8. **خريطة ضاغط CSV صارمة** — الترويسة بالضبط `corrected_flow_kg_s,pressure_ratio`: أرقام عشرية منتهية فقط، رفض السالب/الصفر/المكرر/غير الرقمي/أكثر من 5000 صف أو 2MB أو قيم ضخمة (تدفق>1e6 أو نسبة ضغط>1000)، ويلزم 3 صفوف على الأقل مع أرقام الأسطر، بلا تطبيع صامت، اسم ملف آمن من XSS. ملاءمة تربيعية بالمربعات الصغرى مع R²، وهامش surge تقريبي موسوم يعامل الملاءمة كحد surge تقديري عند نفس التدفق. العيّنة المدمجة اصطناعية ببذرة ثابتة وموسومة في الواجهة والتصدير، وتعديل النص بعد التحليل يلغي النتائج.

### طريقة الاستخدام خطوة بخطوة
1. افتح رابط المعاينة؛ اللوحة الحية في الأعلى تعرض 18 مؤشراً من القيم الافتراضية التعليمية.
2. بدّل اللغة بزر English/العربية أعلى الصفحة إن أردت.
3. عدّل أي مدخل في أي قسم — تتحدث النتائج واللوحة والرسوم فوراً. القيم خارج المدى أو غير الرقمية أو الحالات المستحيلة تظهر تحذيراً بلغة الواجهة وتمسح مؤشرات قسمها حتى تُصحَّح.
4. في الدورة جرّب BPR=0 للتوربوجيت أو ارفع TIT وراقب TSFC والكفاءة الكلية والخنق.
5. في المرحلة بدّل ضاغط/توربين وراقب مثلثات السرعة وDe Haller ومعامل الانتشار.
6. في CSV: الصق بياناتك ثم «حلّل CSV» (الرفع يحلّل تلقائياً)، أو جرّب العيّنة الاصطناعية الموسومة لترى الشكل المتوقع.
7. اسأل صابونة AI (الكرة الحمراء) عن الدفع أو المرحلة أو الخريطة — تجيب محلياً من قيمك الحية؛ الأسئلة العامة تذهب لخادم صابونة.
8. نزّل نتائجك CSV أو JSON من قسم التصدير (مدخلات وأوضاع ونقاط خريطة ونتائج بالوحدات ووسوم المصدر؛ الأقسام غير الصالحة تُصدَّر بلا نتائج قديمة؛ خلايا مهربة من حقن الصيغ).

### الحدود
تعليمي فقط: ليس تصميم محرك ولا تصنيعاً ولا اعتماد سلامة، وليس بيانات مصنّع، ولا بديل مهندس دفع/توربينات مرخّص واختبار فعلي. النماذج مبسطة موسومة بمدخلات قابلة للتحرير. التفاصيل في `docs/MODEL_NOTES.md` والمراجع في `docs/REFERENCES.md`.

### التواصل
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA

## English

A bilingual (Arabic RTL / English LTR) interactive university lab in MURTAZA ENGINEERING & TECHNOLOGY LABS, with a prominent live dashboard of 18 indicators computed from your inputs, live canvas charts, CSV/JSON export with units and source labels, a session event log, and the Sabouna AI assistant inside the lab (local answers for recognised lab questions from your live data, anything else via the Sabouna site, never an API-key field, and local Q&A history is never sent to the server). Defaults are editable educational examples, not manufacturer data or measurements. An invalid section clears its indicators and shows a warning instead of stale values. Surge margin comes by default from the labelled synthetic CSV sample until you replace it with your data.

### Sections & equations
1. **Turbojet/turbofan cycle** — labelled simplified model: constant cold (γ=1.4) and hot (γ=1.333) cp, inlet recovery, compressor/fan isentropic efficiencies, `f=(cp_h·TIT−cp_c·T₃)/(η_b·LHV−cp_h·TIT)`, turbine work balance = compressor + fan (BPR=0 is a turbojet), separate core/fan nozzles with choking check and pressure thrust when choked, specific thrust, thrust, TSFC, thermal/propulsive/overall efficiency. Impossible states (TIT too low, T₅ below ambient, Pt₅ not exceeding ambient) are rejected with bilingual messages, never NaN/Infinity.
2. **Axial stage velocity triangles** — angles from axial, Euler work `w=U·ΔCθ`, reaction `1−(Cθ₁+Cθ₂)/(2U)`, De Haller `W₂/W₁`, Lieblein diffusion factor, pressure/expansion ratio via polytropic efficiency, canvas triangle diagram. Compressor/turbine modes.
3. **Centrifugal compressor** — `U₂=πDN/60`, Stodola slip `μ=1−(π/Z)cos(backsweep from radial)`, `Cθ₂=μU₂−Cr₂·tan(backsweep)` with no pre-whirl, pressure ratio, labelled simplified diffuser recovery via Cp.
4. **Propeller actuator disk** — labelled ideal-disk limits (no blade losses, wake rotation, or compressibility): `T=2ρA(V₀+vi)vi`, ideal power, ideal and propulsive efficiency, figure of merit plus labelled hover-equivalent FM, advance ratio J and helical tip Mach. Required-thrust or ideal-power-available (upper bound) modes.
5. **Combustion stoichiometry** — fuel CxHyOz, `O₂=x+y/4−z/2`, dry air N₂/O₂=3.76, stoichiometric AFR and φ, explicitly labelled constant-cp no-dissociation flame-temperature approximation; φ>1 is rejected for this model.
6. **Isentropic nozzle** — generic educational gas dynamics only: NPR and choking limit, exit Mach to back pressure, sub/supersonic A/A* branches solved numerically, choked/unchoked mass flow, thrust coefficient Cf for the selected branch.
7. **Steam Rankine** — only from h/s values you enter from real steam tables (no fake tables): turbine/pump work, heat in/out, efficiency, specific steam consumption, condenser duty, optional reheat with your values. s₂≥s₁ checked.
8. **Strict compressor-map CSV** — exact header `corrected_flow_kg_s,pressure_ratio`: finite decimal numbers only; negative/zero/duplicate/non-numeric rows and >5000 rows, >2MB, or oversize magnitudes (flow>1e6 or PR>1000) rejected; at least 3 rows required with line numbers, no silent normalisation, XSS-safe filename handling. Quadratic least-squares fit with R² and a labelled approximate surge margin treating the fit as an estimated surge boundary at the same corrected flow. The built-in sample is synthetic with a fixed seed, labelled in UI and exports; editing the text after analysis invalidates results.

### Step-by-step usage
1. Open the preview link; the live dashboard at the top shows 18 indicators from the educational defaults.
2. Switch language with the English/العربية button if you wish.
3. Edit any input in any section — results, dashboard, and charts update instantly. Out-of-range, non-numeric, or impossible states show a warning in the interface language and clear that section's indicators until fixed.
4. In the cycle, try BPR=0 for a turbojet or raise TIT and watch TSFC, overall efficiency, and choking.
5. In the stage, switch compressor/turbine and watch the velocity triangles, De Haller, and diffusion factor.
6. In CSV: paste your data then "Analyse CSV" (uploads analyse automatically), or try the labelled synthetic sample to see the expected shape.
7. Ask Sabouna AI (the red sphere) about thrust, the stage, or the map — she answers locally from your live values; general questions go to the Sabouna server.
8. Download CSV or JSON from the Export section (inputs, modes, map points, and results with units and source labels; invalid sections export with no stale results; formula-injection-safe cells).

### Limits
Educational only: not engine design, manufacturing, or safety certification, not manufacturer data, and no substitute for a licensed propulsion/turbomachinery engineer and real testing. Labelled simplified models with editable inputs. Details in `docs/MODEL_NOTES.md`, references in `docs/REFERENCES.md`.

### Contact
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA
