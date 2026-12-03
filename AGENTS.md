# وصف المشروع
تحليل أداء شركة توصيل وجبات جاهزة: أين يتركز الطلب، وما الذي يحركه (العروض البريدية، الظهور في الصفحة الرئيسية، الخصم)، وأي الوجبات طلبها متذبذب ويحتاج مخزوناً احتياطياً. الجمهور: عميل غير تقني.

# البيانات (في data/raw/)
- train.csv: id, week, week_start, week_end, center_id, meal_id, checkout_price, base_price, emailer_for_promotion, homepage_featured, num_orders
- fulfilment_center_info.csv: center_id, center_type, op_area (وغيرها)
- meal_info.csv: meal_id, category, cuisine
الربط: train مع المراكز عبر center_id، ومع الوجبات عبر meal_id.

# بنية المشروع
data/raw/ (البيانات، لا تُرفع)، notebooks/ (الدفاتر)، reports/figures/ (الرسوم PNG)، docs/ (جداول القرارات)، .github/skills/ (المهارات)، .github/instructions/ (القواعد).

# قواعد العمل
- القواعد التفصيلية في .github/instructions/ (معايير الكود، وقواعد التقرير).
- لا تعدّل ملفات data/raw/ أبداً.
- نفّذ مهمة واحدة في كل مرة، وانتظر مراجعتي قبل الانتقال للتالية.
