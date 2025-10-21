<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>دليلك المتكامل لإدارة المال</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Tajawal', sans-serif;
            scroll-behavior: smooth;
        }
        .gradient-text {
            background-image: linear-gradient(to right, #3b82f6, #1e40af);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-fill-color: transparent;
        }
        .loader {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #3498db;
            border-radius: 50%;
            width: 30px;
            height: 30px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        .tab-btn {
            padding: 0.75rem 1.5rem;
            font-size: 1rem;
            font-weight: 700;
            border-radius: 9999px;
            transition: all 0.3s ease;
            background-color: #e5e7eb; /* gray-200 */
            color: #374151; /* gray-700 */
            border: 2px solid transparent;
        }
        .tab-btn.active-tab {
            background-color: #3b82f6; /* blue-500 */
            color: white;
            box-shadow: 0 4px 14px 0 rgba(0, 118, 255, 0.39);
        }
        .tab-content {
            animation: fadeIn 0.5s;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <div class="container mx-auto px-4 py-8 md:py-12">

        <!-- Header Section -->
        <header class="text-center mb-10">
            <h1 class="text-4xl md:text-6xl font-bold mb-4 gradient-text">دليلك المتكامل لإدارة أموالك</h1>
            <p class="text-lg md:text-xl text-gray-600 max-w-3xl mx-auto">أدوات تفاعلية ونصائح ذكية لبناء مستقبل مالي آمن ومستقر.</p>
        </header>

        <!-- Main Content -->
        <main>
            <!-- Tab Navigation -->
            <div id="tab-nav" class="flex flex-wrap justify-center gap-2 md:gap-4 mb-8">
                <button data-target="budgetingContent" class="tab-btn active-tab">الميزانية</button>
                <button data-target="savingContent" class="tab-btn">الادخار</button>
                <button data-target="investingContent" class="tab-btn">الاستثمار</button>
                <button data-target="debtContent" class="tab-btn">إدارة الديون</button>
            </div>

            <!-- Tab Content Area -->
            <div id="tab-content-area" class="bg-white rounded-2xl shadow-xl p-6 md:p-10 min-h-[400px]">
                
                <!-- Budgeting Content -->
                <div id="budgetingContent" class="tab-content">
                    <h2 class="text-3xl font-bold mb-4 text-blue-600">تخطيط الميزانية</h2>
                    <p class="mb-6 text-gray-600">الميزانية هي خريطة طريقك المالية. استخدم قاعدة 50/30/20 لتقسيم دخلك بفعالية.</p>
                    <div class="bg-blue-50 p-6 rounded-lg">
                        <h3 class="text-2xl font-bold mb-4">حاسبة الميزانية (قاعدة 50/30/20)</h3>
                        <div class="mb-4">
                            <label for="monthlyIncome" class="block text-lg font-medium mb-2">أدخل دخلك الشهري:</label>
                            <input type="number" id="monthlyIncome" placeholder="3000" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500">
                        </div>
                        <button id="calculateBudgetBtn" class="w-full bg-blue-600 text-white font-bold py-3 px-6 rounded-lg hover:bg-blue-700 transition">احسب الميزانية</button>
                        <div id="budgetResult" class="mt-6 grid grid-cols-1 md:grid-cols-3 gap-4 text-center">
                            <!-- Results will be injected here -->
                        </div>
                    </div>
                </div>

                <!-- Saving Content -->
                <div id="savingContent" class="tab-content hidden">
                    <h2 class="text-3xl font-bold mb-4 text-green-600">الادخار للأهداف</h2>
                    <p class="mb-6 text-gray-600">الادخار هو تخصيص المال لتحقيق أهدافك. ابدأ بصندوق الطوارئ ثم خطط لأهدافك الكبيرة.</p>
                    <div class="bg-green-50 p-6 rounded-lg">
                        <h3 class="text-2xl font-bold mb-4">حاسبة أهداف الادخار</h3>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <label for="savingGoal" class="block text-lg font-medium mb-2">المبلغ المستهدف:</label>
                                <input type="number" id="savingGoal" placeholder="10000" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-green-500">
                            </div>
                            <div>
                                <label for="monthlySaving" class="block text-lg font-medium mb-2">المبلغ المدخر شهرياً:</label>
                                <input type="number" id="monthlySaving" placeholder="500" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-green-500">
                            </div>
                        </div>
                        <button id="calculateSavingBtn" class="w-full bg-green-600 text-white font-bold py-3 px-6 rounded-lg hover:bg-green-700 transition">احسب المدة</button>
                        <div id="savingResult" class="mt-6 text-center text-xl font-semibold">
                            <!-- Results will be injected here -->
                        </div>
                    </div>
                </div>
                
                <!-- Investing Content -->
                <div id="investingContent" class="tab-content hidden">
                     <h2 class="text-3xl font-bold mb-4 text-purple-600">الاستثمار الذكي</h2>
                    <p class="mb-6 text-gray-600">الاستثمار هو محرك نمو ثروتك. استخدم الذكاء الاصطناعي لوضع خطة استثمارية تناسبك.</p>
                    <div class="bg-purple-50 p-6 rounded-lg">
                        <h3 class="text-2xl font-bold text-center mb-2 text-gray-900">مخطط الأهداف الاستثمارية بالذكاء الاصطناعي</h3>
                        <p class="text-center text-gray-600 mb-6">صف هدفك المالي وسيقوم Gemini بتقديم اقتراحات استثمارية مبسطة.</p>
                        <textarea id="goalInput" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-purple-500 transition" rows="3" placeholder="مثال: أريد شراء سيارة جديدة خلال 3 سنوات، وميزانيتي الشهرية للاستثمار 500 ريال."></textarea>
                        <button id="getPlanBtn" class="mt-4 w-full bg-purple-600 text-white font-bold py-3 px-6 rounded-lg hover:bg-purple-700 transition flex items-center justify-center">
                            ✨ احصل على خطة استثمارية
                        </button>
                        <div id="planResult" class="mt-6 text-right"></div>
                    </div>
                </div>

                <!-- Debt Management Content -->
                <div id="debtContent" class="tab-content hidden">
                    <h2 class="text-3xl font-bold mb-4 text-red-600">التخلص من الديون</h2>
                    <p class="mb-6 text-gray-600">إدارة ديونك بفعالية تحرر أموالك وتمنحك راحة البال. طريقتي "كرة الثلج" و "الانهيار الجليدي" هما أشهر استراتيجيتين.</p>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div class="bg-red-50 p-6 rounded-lg">
                            <h3 class="text-2xl font-bold mb-2">طريقة كرة الثلج</h3>
                            <p>ابدأ بسداد أصغر ديونك أولاً بغض النظر عن سعر الفائدة. هذا يمنحك انتصارات سريعة وتحفيزاً للاستمرار.</p>
                        </div>
                        <div class="bg-orange-50 p-6 rounded-lg">
                            <h3 class="text-2xl font-bold mb-2">طريقة الانهيار الجليدي</h3>
                            <p>ابدأ بسداد الدين الأعلى سعراً للفائدة أولاً. هذه الطريقة توفر عليك أكبر قدر من المال على المدى الطويل.</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Gemini Feature: Financial Tip of the Day -->
            <section class="bg-gradient-to-r from-green-400 to-blue-500 rounded-2xl shadow-lg p-8 my-12 text-white">
                <h2 class="text-3xl font-bold text-center mb-4">نصيحة اليوم المالية</h2>
                <div id="tipResult" class="text-center text-xl font-medium min-h-[60px] flex items-center justify-center px-4"></div>
                <div class="text-center mt-6">
                    <button id="getTipBtn" class="bg-white text-blue-600 font-bold py-2 px-6 rounded-full hover:bg-gray-100 transition-colors duration-300">
                       ✨ نصيحة جديدة
                    </button>
                </div>
            </section>
        </main>
        
        <!-- Footer -->
        <footer class="text-center text-gray-500 mt-12">
            <p>&copy; 2025 كل الحقوق محفوظه ل Atef Oweis</p>
        </footer>
    </div>

    <script>
        // --- DOM Elements ---
        const tabButtons = document.querySelectorAll('.tab-btn');
        const tabContents = document.querySelectorAll('.tab-content');
        const calculateBudgetBtn = document.getElementById('calculateBudgetBtn');
        const calculateSavingBtn = document.getElementById('calculateSavingBtn');
        const getPlanBtn = document.getElementById('getPlanBtn');
        const getTipBtn = document.getElementById('getTipBtn');

        // --- Gemini API Configuration ---
        const apiKey = ""; // API key is handled by the environment.
        const apiUrl = `https://generativelace.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

        // --- Functions ---

        // Function to show a loading spinner
        const showLoader = (element) => {
            element.innerHTML = '<div class="loader"></div>';
        };

        // Tab switching logic
        tabButtons.forEach(button => {
            button.addEventListener('click', () => {
                const targetId = button.dataset.target;

                // Update button styles
                tabButtons.forEach(btn => btn.classList.remove('active-tab'));
                button.classList.add('active-tab');

                // Show/hide content
                tabContents.forEach(content => {
                    if (content.id === targetId) {
                        content.classList.remove('hidden');
                    } else {
                        content.classList.add('hidden');
                    }
                });
            });
        });
        
        // Budget Calculator Logic
        calculateBudgetBtn.addEventListener('click', () => {
            const income = parseFloat(document.getElementById('monthlyIncome').value);
            const budgetResult = document.getElementById('budgetResult');
            if (isNaN(income) || income <= 0) {
                budgetResult.innerHTML = '<p class="text-red-500 col-span-3">الرجاء إدخال مبلغ صحيح للدخل.</p>';
                return;
            }
            const needs = (income * 0.5).toFixed(2);
            const wants = (income * 0.3).toFixed(2);
            const savings = (income * 0.2).toFixed(2);
            budgetResult.innerHTML = `
                <div class="bg-blue-100 p-4 rounded-lg">
                    <h4 class="text-lg font-bold">50% للاحتياجات</h4>
                    <p class="text-2xl font-bold text-blue-800">${needs}</p>
                </div>
                <div class="bg-yellow-100 p-4 rounded-lg">
                    <h4 class="text-lg font-bold">30% للرغبات</h4>
                    <p class="text-2xl font-bold text-yellow-800">${wants}</p>
                </div>
                <div class="bg-green-100 p-4 rounded-lg">
                    <h4 class="text-lg font-bold">20% للادخار</h4>
                    <p class="text-2xl font-bold text-green-800">${savings}</p>
                </div>
            `;
        });

        // Saving Goal Calculator Logic
        calculateSavingBtn.addEventListener('click', () => {
            const goal = parseFloat(document.getElementById('savingGoal').value);
            const monthly = parseFloat(document.getElementById('monthlySaving').value);
            const savingResult = document.getElementById('savingResult');

            if (isNaN(goal) || isNaN(monthly) || goal <= 0 || monthly <= 0) {
                 savingResult.innerHTML = '<p class="text-red-500">الرجاء إدخال مبالغ صحيحة.</p>';
                 return;
            }
            const months = Math.ceil(goal / monthly);
            const years = Math.floor(months / 12);
            const remainingMonths = months % 12;

            let resultText = `ستصل إلى هدفك خلال: `;
            if (years > 0) {
                resultText += `${years} سنة`;
            }
            if (remainingMonths > 0) {
                if(years > 0) resultText += ` و `;
                resultText += `${remainingMonths} شهر`;
            }
            savingResult.innerHTML = `<p class="text-green-800">${resultText}</p>`;
        });


        // --- Gemini API Functions ---

        // Generic function to call Gemini API with exponential backoff
        async function callGeminiAPI(prompt, maxRetries = 3) {
            let attempt = 0;
            let delay = 1000;
            while (attempt < maxRetries) {
                try {
                    const payload = { contents: [{ parts: [{ text: prompt }] }] };
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
                    const result = await response.json();
                    const candidate = result.candidates?.[0];
                    if (candidate && candidate.content?.parts?.[0]?.text) {
                        return candidate.content.parts[0].text;
                    } else {
                        return "لم يتمكن الذكاء الاصطناعي من إنشاء رد. حاول مرة أخرى.";
                    }
                } catch (error) {
                    console.error(`Attempt ${attempt + 1} failed:`, error);
                    attempt++;
                    if (attempt >= maxRetries) {
                        return "حدث خطأ أثناء الاتصال بالخادم. حاول مرة أخرى لاحقاً.";
                    }
                    await new Promise(res => setTimeout(res, delay));
                    delay *= 2;
                }
            }
        }

        // Investment Plan Logic
        getPlanBtn.addEventListener('click', async () => {
            const goal = document.getElementById('goalInput').value.trim();
            const planResult = document.getElementById('planResult');
            if (!goal) {
                planResult.innerHTML = '<p class="text-red-500 text-center">الرجاء إدخال هدفك المالي أولاً.</p>';
                return;
            }
            showLoader(planResult);
            getPlanBtn.disabled = true;
            getPlanBtn.classList.add('opacity-50', 'cursor-not-allowed');

            const prompt = `بصفتك مستشاراً مالياً، قدم خطة استثمارية مبسطة جداً ومناسبة للمبتدئين باللغة العربية لشخص هدفه هو: "${goal}". يجب أن تكون الخطة على شكل نقاط واضحة وقابلة للتنفيذ. ركز على مفاهيم مثل التنويع، والاستثمار طويل الأجل، وأدوات استثمارية منخفضة المخاطر نسبياً. اشرح كل نقطة ببساطة. ابدأ الرد مباشرة بالخطة المقترحة.`;
            
            const responseText = await callGeminiAPI(prompt);
            const formattedResponse = responseText
                .replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')
                .replace(/\* (.*?)(?=\n\*|\n\n|$)/g, '<li class="flex items-start mb-2"><svg class="w-5 h-5 text-green-500 ml-2 shrink-0 mt-1" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg><span>$1</span></li>')
                .replace(/(<li.*?>.*?<\/li>)+/g, '<ul class="space-y-2">$1</ul>');
            
            planResult.innerHTML = `<div class="p-4 bg-gray-100 rounded-lg">${formattedResponse}</div>`;
            getPlanBtn.disabled = false;
            getPlanBtn.classList.remove('opacity-50', 'cursor-not-allowed');
        });
        
        // Financial Tip Logic
        const getFinancialTip = async () => {
             const tipResult = document.getElementById('tipResult');
             showLoader(tipResult);
             getTipBtn.disabled = true;
             getTipBtn.classList.add('opacity-50');

             const prompt = "أعطني نصيحة مالية قصيرة جداً (جملة واحدة أو اثنتين)، عملية، ومشجعة للمبتدئين باللغة العربية.";
             const tipText = await callGeminiAPI(prompt);
             tipResult.textContent = tipText;

             getTipBtn.disabled = false;
             getTipBtn.classList.remove('opacity-50');
        };

        // --- Initial Load ---
        getTipBtn.addEventListener('click', getFinancialTip);
        window.addEventListener('load', getFinancialTip);

    </script>
</body>
</html>

# -
استثمارك
