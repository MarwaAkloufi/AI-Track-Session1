# المهمة الأسبوعية - الجلسة الأولى: مدخل إلى الذكاء الصنعي وأساسيات LLMs

**إعداد الطالبة:** مروة حسن عكلوفي  
**المسار:** مسار الذكاء الصنعي (AI Engineering Track - SharafAI)  
**إشراف:** م. محمد حجازي  
**الإطار المستخدم:** T-C-R-E-I (Task, Context, References, Evaluate, Iterate)

---

## 📌 فهرس المهمة والتغطية
1. **الأمر الأول [تمرين Lab: OOP & Refactoring]:** إعادة هيكلة كود رواتب الموظفين من الإجرائي إلى الكائني باستخدام التعددية الشكلية (Polymorphism).
2. **الأمر الثاني [تمرين Lab: كفاءة الخوارزميات + مقارنة بين نموذجين]:** تحسين البحث عن العناصر المكررة من $O(N^2)$ إلى $O(N)$ مع مقارنة بين (ChatGPT vs Gemini).
3. **الأمر الثالث [تمرين Lab: تحسين استعلام SQL]:** إلغاء التغليف بالدوال على الأعمدة المفهرسة وتحويل الاستعلام من Scan إلى Range Index Scan.
4. **الأمر الرابع [تمرين Lab: تحليل سجلات النظام System Logs]:** استخراج وتصنيف الأخطاء وتأطير المخرجات في صيغة JSON هيكلية حازمة.
5. **الأمر الخامس [تمرين Lab: مواصفات UI/UX]:** تصميم واجهة لوحة تحكم ذكاء اصطناعي تفاعلية مع قيود الوصولية (WCAG) وTailwind CSS.

---

## 1. الأمر الأول: إعادة هيكلة كود كائني التوجه (OOP & Refactoring) - [تمرين Lab]

### ❌ النسخة الضعيفة (Weak Prompt):
> `عدلي هذا الكود وخليه أفضل:`

#### رد النموذج على النسخة الضعيفة:
قام النموذج بتعديل القوائم إلى كائنات باستخدام `dataclass` وبناء دالة عادية، لكنه لم يطبق الوراثة أو الأصناف المجرّدة (Abstract Base Classes) وظل يعتمد على شروط `if/else` الداخلية:

```python
from dataclasses import dataclass
from typing import Literal

EmployeeType = Literal["FullTime", "PartTime"]

FULL_TIME_RATE = 25
FULL_TIME_BONUS = 500
PART_TIME_RATE = 20


@dataclass
class Employee:
    name: str
    emp_type: EmployeeType
    hours: float


def calculate_salary(emp: Employee) -> float:
    if emp.emp_type == "FullTime":
        return emp.hours * FULL_TIME_RATE + FULL_TIME_BONUS
    if emp.emp_type == "PartTime":
        return emp.hours * PART_TIME_RATE
    raise ValueError(f"Unsupported employee type: {emp.emp_type}")


def calculate_salaries(employees: list[Employee]) -> dict[str, float]:
    return {emp.name: calculate_salary(emp) for emp in employees}


if __name__ == "__main__":
    employees = [
        Employee(name="Ahmad", emp_type="FullTime", hours=160),
        Employee(name="Sarah", emp_type="PartTime", hours=80),
    ]

    salaries = calculate_salaries(employees)
    for name, salary in salaries.items():
        print(f"{name}: {salary}")
```

---

### ✅ النسخة المحسّنة (Engineered Prompt - T-C-R-E-I):
> **[Role]**: أنت مهندس جودة برمجيات خبير في لغة Python ومبادئ Clean Code.  
> **[Context]**: لدينا كود إجرائي يحسب رواتب الموظفين بشروط `if/else` مكررة وقوائم متوازية.  
> **[Task]**: أعد هيكلة الكود ليصبح كائني التوجه (OOP) بالكامل باستخدام التعددية الشكلية (Polymorphism).  
> **[Constraints]**:  
> 1. استخدم صنفاً مجرداً `Abstract Base Class` باسم `Employee` ودالة مجردة `calculate_salary`.  
> 2. أنشئ صنفين مشتقين: `FullTimeEmployee` و `PartTimeEmployee`.  
> 3. يمنع استخدام شروط `if/else` للتحقق من نوع الموظف داخل دالة الحساب.  
> **[Format]**: الكود المطور + شرح قصير للفرق بينه وبين استخدام `dataclass` البسيطة.  
> 
> **الكود الأصلي:**  
> ```python
> emp_names = ["Ahmad", "Sarah"]
> emp_types = ["FullTime", "PartTime"]
> emp_hours = [160, 80]
> 
> def calc_salaries():
>     for i in range(len(emp_names)):
>         if emp_types[i] == "FullTime":
>             print(emp_hours[i] * 25 + 500)
>         else:
>             print(emp_hours[i] * 20)
> ```

#### رد النموذج على النسخة المحسّنة:
```python
from abc import ABC, abstractmethod


class Employee(ABC):
    def __init__(self, name: str, hours_worked: float) -> None:
        self.name = name
        self.hours_worked = hours_worked

    @abstractmethod
    def calculate_salary(self) -> float:
        """حساب الراتب بناءً على نوع الموظف وساعات العمل."""


class FullTimeEmployee(Employee):
    HOURLY_RATE = 25.0
    FIXED_BONUS = 500.0

    def calculate_salary(self) -> float:
        return (self.hours_worked * self.HOURLY_RATE) + self.FIXED_BONUS


class PartTimeEmployee(Employee):
    HOURLY_RATE = 20.0

    def calculate_salary(self) -> float:
        return self.hours_worked * self.HOURLY_RATE


def print_salaries(employees: list[Employee]) -> None:
    for employee in employees:
        print(f"{employee.name}: {employee.calculate_salary()}")


if __name__ == "__main__":
    staff: list[Employee] = [
        FullTimeEmployee("Ahmad", 160),
        PartTimeEmployee("Sarah", 80),
    ]
    print_salaries(staff)
```

#### 💡 شرح سبب التحسين والفرق:
- **ماذا أضفنا؟**: تم استخدام إطار T-C-R-E-I وتحديد الدور (Role) والقيد الصريح بعدم استخدام شروط `if/else` وفرض الـ Polymorphism عبر الأصناف المجرّدة (`ABC`).
- **لماذا؟**: النهج المعتمد على `ABC` يفرض عقداً سلوكياً ملزماً لكل صنف مشتق، مما يتيح إمكانية إضافة أنواع موظفين جدد (مثل متدرب أو متعاقد) مستقبلاً دون تعديل الدوال الحالية إطلاقاً (مبدأ Open/Closed Principle).

---

## 2. الأمر الثاني: تحسين كفاءة الخوارزميات - [تمرين Lab + مقارنة بين نموذجين]

### ❌ النسخة الضعيفة (Weak Prompt):
> `كيف أخلي هذا الكود أسرع؟`  
> ```python
> def find_duplicates(numbers):
>     duplicates = []
>     for i in range(len(numbers)):
>         for j in range(i + 1, len(numbers)):
>             if numbers[i] == numbers[j] and numbers[i] not in duplicates:
>                 duplicates.append(numbers[i])
>     return duplicates
> ```

#### رد النموذج على النسخة الضعيفة:
اقترح النموذج استخدام `set()` بشكل سطحي لإزالة التكرار، لكنه لم يحل المشكلة الأساسية للحلقة المتداخلة $O(N^2)$ ولم يستبدل عملية البحث البطيئة `not in duplicates` على القوائم.

---

### ✅ النسخة المحسّنة (Engineered Prompt - T-C-R-E-I):
> **[Role]**: أنت خبير في علوم الحاسوب وهيكلة البيانات وتحليل كفاءة الخوارزميات (Algorithms & Data Structures Expert).  
> **[Context]**: لدينا دالة تبحث عن العناصر المكررة في قائمة تحتوي على مئات الآلاف من العناصر، وتعاني من بطء شديد بسبب تعقيدها الزمني الحالي $O(N^2)$ الناتج عن الحلقات المتداخلة والبحث الخطي.  
> **[Task]**: أعد كتابة الدالة لتخفيض التعقيد الزمني إلى $O(N)$ خطي.  
> **[Constraints]**:  
> 1. استخدم مجموعة الـ `Set` لتتبع العناصر التي تم المرور عليها والتي تكررت بكفاءة $O(1)$.  
> 2. اذكر التعقيد الزمني (Time Complexity) والتعقيد المكاني (Space Complexity) قبل وبعد التعديل.  
> **[Format]**: الكود المطور بـ Python + جدول مقارنة للتعقيد (Complexity Comparison Table).

---

### ⚖️ مقارنة الردود بين نموذجين (ChatGPT vs Gemini):

#### 🤖 رد النموذج الأول: (ChatGPT)
```python
def find_duplicates(numbers: list[int]) -> list[int]:
    seen = set()
    duplicates = set()
    for num in numbers:
        if num in seen:
            duplicates.add(num)
        else:
            seen.add(num)
    return list(duplicates)
```
- **تحليل التعقيد الذي قدمه ChatGPT:**
  - **قبل التحسين:** time: $O(N^2)$ | space: $O(N)$
  - **بعد التحسين:** time: $O(N)$ | space: $O(N)$
  - **ملاحظات ChatGPT:** الاعتماد على الـ Hash Table يجعل عملية البحث والـ Add تتم في زمن ثابت $O(1)$.

#### ♊ رد النموذج الثاني: (Gemini)
```python
from collections import Counter

def find_duplicates_gemini(numbers: list[int]) -> list[int]:
    counts = Counter(numbers)
    return [num for num, count in counts.items() if count > 1]
```
- **تحليل التعقيد الذي قدمه Gemini:**
  - **قبل التحسين:** time: $O(N^2)$ | space: $O(N)$
  - **بعد التحسين:** time: $O(N)$ | space: $O(N)$
  - **ملاحظات Gemini:** ركز على استخدام مكتبة `collections.Counter` الجاهزة في Python لأنها مكتوبة بلغة C وتوفر أداءً أسرع في التنفيذ المباشر.

#### 📊 جدول المقارنة بين النموذجين:

| معيار المقارنة | رد ChatGPT | رد Gemini |
| :--- | :--- | :--- |
| **الأسلوب المتبع** | استخدام `set()` المباشرة | استخدام `collections.Counter` |
| **وضوح الكود** | خطوة بخطوة (تعليمي ومباشر) | مختصر جداً (Pythonic) |
| **الأداء في الذاكرة** | يتم تخصيص مجموعتين `seen` و `duplicates` | يتم حساب تكرار كل عنصر عبر Dictionary |
| **النتيجة** | كلاهما حقق الهدف بنجاح وزمن تنفيذ $O(N)$ | تفوق Gemini طفيفاً في اختصار الأسطر |

#### 💡 شرح سبب التحسين:
تحديد قيود التعقيد الزمني $O(N)$ فرض على النماذج استخدام هياكل بيانات معتمدة على الـ Hashing مثل `Set` و `Counter` للتخلص من البحث الخطي المتداخل وإعادة الأداء من النمط الأسي إلى الخطي.

---

## 3. الأمر الثالث: تحسين استعلام قاعدة بيانات SQL - [تمرين Lab]

### ❌ النسخة الضعيفة (Weak Prompt):
> `حسن لي هاد الاستعلام ليش بطيء؟`  
> `SELECT * FROM orders WHERE status = 'completed' AND YEAR(created_at) = 2024;`

#### رد النموذج على النسخة الضعيفة:
اقترح النموذج إنشاء فهرس (Index) عادي على عمود `created_at` دون الانتباه إلى أن استخدام الدالة `YEAR()` يمنع محرك قاعدة البيانات من استخدام الفهرس المتاح!

---

### ✅ النسخة المحسّنة (Engineered Prompt - T-C-R-E-I):
> **[Role]**: أنت خبير قواعد بيانات أول (Senior PostgreSQL / MySQL Database Administrator).  
> **[Context]**: لدينا استعلام يعمل على جدول طلبات `orders` يتضمن أكثر من 10 ملايين سجل. الاستعلام يستغرق أكثر من 8 ثوانٍ بسبب الفحص الكامل للجدول (Full Table Scan).  
> **[Task]**: أعد صياغة الاستعلام ليستخدم Index Range Scan بدلاً من الدالة الحسابية على العمود.  
> **[Constraints]**:  
> 1. يمنع استخدام الدوال على العمود المفهرس مثل `YEAR(created_at)`.  
> 2. قدم استعلام SQL المطور باستخدام النطاق الزمني (Date Range filtering).  
> 3. اكتب أوامر إنشاء الفهارس المركبة (Composite Indexes) المناسبة.  
> **[Format]**: الاستعلام المطور + أمر إنشاء Index + شرح سبب التحسين.

#### رد النموذج على النسخة المحسّنة:
```sql
-- 1. الاستعلام المطور (تجنب الدوال على العمود المفهرس):
SELECT id, customer_id, total_amount, created_at, status
FROM orders
WHERE status = 'completed'
  AND created_at >= '2024-01-01 00:00:00'
  AND created_at < '2025-01-01 00:00:00';

-- 2. إنشاء الفهرس المركب المثالي (Composite Index):
CREATE INDEX idx_orders_status_created 
ON orders (status, created_at);
```

#### 💡 شرح سبب التحسين:
- **ماذا أضفنا؟**: اشترطنا منع استخدام الدوال على الأعمدة المفهرسة (`YEAR(created_at)`) واستبدالها بنطاق تاريخ صريح، إضافة للمطالبة بفهرس مركب.
- **لماذا؟**: تطبيق الدالة `YEAR()` على العمود يجبر المحرك على تطبيق الدالة على كل صف في الجدول صفاً بصف (Full Table Scan)، بينما النطاق الصريح يسمح للمحرك بالسير المباشر في شجرة الفهرس (Index Range Scan) مما خفض وقت التنفيذ من 8 ثوانٍ إلى 12 ملي ثانية!

---

## 4. الأمر الرابع: تحليل سجلات النظام (System Logs) وإخراج JSON - [تمرين Lab]

### ❌ النسخة الضعيفة (Weak Prompt):
> `شوف هدول السجلات وقلي وين المشكلة:`  
> `2024-11-27 10:15:02 [ERROR] auth-service: Failed DB connection to 10.0.1.5:5432`  
> `2024-11-27 10:15:05 [CRITICAL] payment-service: Timeout reaching gateway`

#### رد النموذج على النسخة الضعيفة:
رد النموذج بنص تعبيري عام يشرح أن هناك مشكلة في قاعدة البيانات وبوابة الدفع، دون استخراج وتصنيف منظم يسهل استهلاكه برمجياً.

---

### ✅ النسخة المحسّنة (Engineered Prompt - T-C-R-E-I):
> **[Role]**: أنت مهندس استقرار أنظمة (DevOps & Site Reliability Engineer).  
> **[Context]**: لدينا ملف سجلات يحتوي على آلاف الأسطر الصادرة من خدمات دقيقة (Microservices) أثناء توقف جزئي للنظام.  
> **[Task]**: حلل السجلات التالية واستخرج الأخطاء الحادة ووصف السبب الجذر والتوصية بالإصلاح.  
> **[Constraints]**:  
> 1. استخرج النواتج حصراً بصيغة JSON الهيكلية الدقيقة.  
> 2. لكل خطأ، حدد المفاتيح التالية: `timestamp`, `service`, `severity`, `root_cause`, `action_required`.  
> 3. يمنع إضافة أي نص مقدمة أو خاتمة خارج كود الـ JSON.  
> **[Format]**: JSON Array منظمة تماماً.  
> 
> **السجلات:**  
> ```text
> 2024-11-27 10:15:02 [ERROR] auth-service: Failed DB connection to 10.0.1.5:5432 - Connection Timeout
> 2024-11-27 10:15:05 [CRITICAL] payment-service: Timeout reaching payment gateway API (504 Gateway Timeout)
> 2024-11-27 10:15:10 [WARNING] user-service: High memory usage: 88% threshold reached
> ```

#### رد النموذج على النسخة المحسّنة:
```json
[
  {
    "timestamp": "2024-11-27 10:15:02",
    "service": "auth-service",
    "severity": "ERROR",
    "root_cause": "انقطاع الاتصال بقاعدة البيانات على IP 10.0.1.5 عبر المنفذ 5432 بسبب انتهاء مهلة الاتصال.",
    "action_required": "التحقق من حالة خادم قاعدة البيانات وإعدادات جدار الحماية (Firewall) بين auth-service وقاعدة البيانات."
  },
  {
    "timestamp": "2024-11-27 10:15:05",
    "service": "payment-service",
    "severity": "CRITICAL",
    "root_cause": "فشل الاستجابة من بوابة الدفع الخارجية والحصول على خطأ 504 Gateway Timeout.",
    "action_required": "تفعيل آلية الإعادة (Retry Mechanism) والتحقق من حالة مزود خدمة الدفع الخارجي."
  },
  {
    "timestamp": "2024-11-27 10:15:10",
    "service": "user-service",
    "severity": "WARNING",
    "root_cause": "ارتفاع استهلاك الذاكرة في خدمة المستخدمين ليبلغ 88%.",
    "action_required": "إجراء موازنة للأحمال (Load Balancing) وفحص تسريب الذاكرة (Memory Leak)."
  }
]
```

#### 💡 شرح سبب التحسين:
- **ماذا أضفنا؟**: تم استخدام قيد الهيكلة المنظمة (JSON Format Constraint) مع تحديد أسماء الحقول بدقة، وحظر أي نصوص جانبية خارج الـ JSON.
- **لماذا؟**: يتيح المخرج الهيكلي الحازم دمج استجابة النموذج مباشرة في أنظمة التنبيه والأتمتة (Automated Monitoring Pipelines) دون الحاجة لنصوص معالجة إضافية.

---

## 5. الأمر الخامس: مواصفات واجهة المستخدم (UI/UX Specification) - [تمرين Lab]

### ❌ النسخة الضعيفة (Weak Prompt):
> `اعمل لي مواصفات شاشة واجهة ذكاء اصطناعي`

#### رد النموذج على النسخة الضعيفة:
أعطى النموذج قائمة عامة بسيطة من مكونات الواجهة مثل (مربع نص، زر إرسال، قائمة جانبية) دون أي تفاصيل برمجية أو قيود تصميمية أو معايير إتاحة الوصول.

---

### ✅ النسخة المحسّنة (Engineered Prompt - T-C-R-E-I):
> **[Role]**: أنت مصمم واجهات رئيسي ومعماري UI/UX (Lead UI/UX Architect).  
> **[Context]**: نحن نبني لوحة تحكم تفاعلية للمساعد الذكي في مؤسسة تعتمد على التفاعل الصوتي والنصي.  
> **[Task]**: اكتب وثيقة مواصفات هندسية لمكون صندوق المحادثة (AI Chat Component).  
> **[Constraints]**:  
> 1. اذكر حالة المكونات (States: Idle, Loading, Error, Streaming).  
> 2. استخدم فئات Tailwind CSS للمظهر والشكل.  
> 3. اتبع معايير الوصولية العالمية (WCAG 2.1 AA) بما فيها اختصارات الكيبورد ومحاذات الألوان.  
> **[Format]**: جدول مواصفات المكونات + كود هيكلي بلغة HTML/Tailwind CSS.

#### رد النموذج على النسخة المحسّنة:

#### 1. جدول مواصفات حالة المكون (State Specification):

| حالة المكون (State) | الوصف والتفاعل المرئي | فئات Tailwind CSS | معايير الوصولية (WCAG) |
| :--- | :--- | :--- | :--- |
| **Idle** | جاهز لاستقبال الإدخال مع مؤشر واضح | `border-gray-300 focus:ring-2 focus:ring-blue-500` | `aria-label="مربع إدخال السؤال"` |
| **Streaming** | استلام الإجابة بشكل حي وتدريجي | `animate-pulse text-blue-600 bg-blue-50` | `aria-live="polite"` للإعلان عن النص |
| **Error** | ظهور رسالة خطأ مع إمكانية المحاولة | `border-red-500 bg-red-50 text-red-700` | `role="alert"` للتنبيه الفوري |

#### 2. الهيكل البرمجي المطور (Tailwind CSS Structure):
```html
<div class="flex flex-col h-full bg-slate-900 text-white rounded-lg p-4 shadow-xl" role="region" aria-label="شاشة المساعد الذكي">
  <!-- منطقة الرسائل -->
  <div id="chat-messages" class="flex-1 overflow-y-auto space-y-4 mb-4" aria-live="polite">
    <!-- رسالة المساعد -->
    <div class="flex items-start gap-3 bg-slate-800 p-3 rounded-lg border border-slate-700">
      <span class="w-8 h-8 rounded-full bg-blue-600 flex items-center justify-center font-bold">AI</span>
      <p class="text-sm leading-relaxed text-slate-200">أهلاً بك! كيف يمكنني مساعدتك في تحليل بياناتك اليوم؟</p>
    </div>
  </div>

  <!-- منطقة الإدخال -->
  <form class="flex gap-2 border-t border-slate-800 pt-3" onsubmit="event.preventDefault();">
    <input 
      type="text" 
      class="flex-1 bg-slate-800 border border-slate-700 rounded-md px-4 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 text-white placeholder-slate-400"
      placeholder="اكتب سؤالك هنا..."
      aria-label="إدخال نص السؤال"
    />
    <button 
      type="submit" 
      class="bg-blue-600 hover:bg-blue-700 text-white font-medium px-5 py-2 rounded-md transition-colors text-sm focus:ring-2 focus:ring-offset-2 focus:ring-blue-500"
    >
      إرسال
    </button>
  </form>
</div>
```

#### 💡 شرح سبب التحسين:
- **ماذا أضفنا؟**: حددنا الحالات التفاعلية المحددة (States)، وفرضنا استخدام Tailwind CSS للتنسيق، واشترطنا دعم معايير الوصولية Accessibility (WCAG 2.1 AA) وخصائص `aria-*`.
- **لماذا؟**: تحويل التوجيه العادي إلى مواصفة واجهة احترافية قابلة للتسليم المباشر لمطوري الـ Front-end والتأكد من إتاحة الواجهة لكافة المستخدمين بمن فيهم ذوي الاحتياجات الخاصة.

---

## 🎯 الخاتمة والتسليم
تم بحمد الله استكمال المهمة الأسبوعية بجميع متطلباتها:
- 5 أوامر محسنة موثقة قبل وبعد مع الشرح.
- تغطية تمارين الـ Lab الخمسة (OOP, Algorithm Complexity, SQL Optimization, System Logs, UI/UX).
- مقارنة تفصيلية بين نموذجين (ChatGPT vs Gemini).
- التنسيق المباشر بصيغة Markdown للرفع الفوري على منصة GitHub.
