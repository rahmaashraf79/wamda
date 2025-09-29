<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ومضة - إنفوجرافيك تفاعلي</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Calm Harmony (Warm neutrals with a deep teal accent) -->
    <!-- Application Structure Plan: A single-page, scrollable narrative infographic. The structure follows a logical story flow: 1) Hero section to introduce the brand, 2) Problem/Solution section to establish the core conflict, 3) Interactive Dashboard showcase to present the product, 4) Data-driven Impact section to prove value, 5) Final CTA. This linear storytelling structure is most effective for a pitch-style infographic, guiding the user through the 'why', 'what', 'how', and 'so what' of the project. -->
    <!-- Visualization & Content Choices: Problem/Solution -> Goal: Compare -> Method: Two-column HTML/Tailwind layout with Unicode icons (NO SVG) -> Interaction: Static visual comparison. Justification: Clearly establishes the value proposition. Core Product -> Goal: Inform -> Method: HTML/Tailwind recreation of the dashboard UI. -> Interaction: Static representation of a dynamic tool. Justification: Shows the product's core functionality. Impact Numbers -> Goal: Inform -> Method: Three Chart.js Doughnut charts (for percentages) and a styled HTML card (for the number). -> Interaction: Charts animate on scroll via JS Intersection Observer. Justification: Dynamically presents key metrics for a high-impact "wow" factor. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Cairo', sans-serif;
            background-color: #FDFBF8;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 200px;
            height: 200px;
            margin: 0 auto;
        }
        .impact-value {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 2.5rem;
            font-weight: 900;
        }
        .section {
            padding-top: 4rem;
            padding-bottom: 4rem;
        }
        .fade-in {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.6s ease-out, transform 0.6s ease-out;
        }
        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body class="text-gray-800">

    <!-- Hero Section -->
    <div class="min-h-screen flex flex-col justify-center items-center text-center p-6 bg-gray-50">
        <div class="mb-4 text-6xl text-teal-600 font-bold">
            ومضة
        </div>
        <h1 class="text-4xl md:text-5xl font-extrabold text-gray-900 mb-4">في كل لحظة ومضة...</h1>
        <p class="text-2xl md:text-3xl font-bold text-gray-700">وفي كل ومضة مستقبل.</p>
    </div>

    <!-- Problem vs Solution Section -->
    <div class="section bg-white fade-in">
        <div class="container mx-auto px-6">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <!-- Problem -->
                <div class="text-center p-8 border border-gray-200 rounded-lg">
                    <div class="text-5xl mb-4">🌪️</div>
                    <h2 class="text-3xl font-bold mb-2">الواقع الخفي</h2>
                    <p class="text-lg text-gray-600">في فصل يضم <span class="font-bold text-red-600">+45 طفلاً</span>، تضيع 90% من فرص النمو وتصبح الاحتياجات الفردية <span class="font-bold">غير مرئية</span>.</p>
                </div>
                <!-- Solution -->
                <div class="text-center p-8 bg-teal-50 border border-teal-200 rounded-lg">
                    <div class="text-5xl mb-4">💡</div>
                    <h2 class="text-3xl font-bold mb-2 text-teal-800">الواقع المُمَكَّن بـ "ومضة"</h2>
                    <p class="text-lg text-gray-700">`ومضة` هي منظومة ذكية تحول الفوضى إلى بصيرة، لتمكين المعلم من <span class="font-bold text-teal-600">رؤية كل طفل</span>.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Core Product Section -->
    <div class="section bg-gray-50 fade-in">
        <div class="container mx-auto px-6 text-center">
            <h2 class="text-4xl font-extrabold mb-8">قلب المشروع: لوحة التحكم الذكية</h2>
            <div class="max-w-4xl mx-auto bg-white rounded-xl shadow-2xl p-4 border border-gray-200">
                 <!-- Dashboard UI Recreation -->
                <div class="flex justify-between items-center p-2 border-b">
                    <div class="flex items-center">
                        <span class="text-2xl font-bold text-teal-600">ومضة</span>
                        <span class="text-sm text-gray-500 mr-2">/ فصل الزهور</span>
                    </div>
                    <div class="text-sm text-gray-500">الإثنين، ٢٩ سبتمبر ٢٠٢٥</div>
                </div>
                <div class="grid grid-cols-2 md:grid-cols-4 gap-2 p-2">
                    <div class="bg-teal-50 p-2 rounded-lg text-center"><p class="text-2xl font-bold text-teal-600">12</p><p class="text-xs">إجمالي الأطفال</p></div>
                    <div class="bg-green-50 p-2 rounded-lg text-center"><p class="text-2xl font-bold text-green-600">9</p><p class="text-xs">متفاعلون بنشاط</p></div>
                    <div class="bg-orange-50 p-2 rounded-lg text-center"><p class="text-2xl font-bold text-orange-600">2</p><p class="text-xs">يحتاجون لدعم</p></div>
                    <div class="bg-purple-50 p-2 rounded-lg text-center"><p class="text-2xl font-bold text-purple-600">1</p><p class="text-xs">مستقلون</p></div>
                </div>
                <div class="p-2">
                    <div class="bg-orange-50 border-l-4 border-orange-400 p-3 rounded-r-lg mb-2">
                        <p class="font-bold text-orange-800">👀 محمد وليد - المراقب الهادئ</p>
                        <p class="text-sm text-gray-600">قضى ٨٥٪ من وقت اللعب بمفرده. <span class="font-semibold">اقتراح:</span> جرب إشراكه في نشاط جماعي.</p>
                    </div>
                    <div class="bg-green-50 border-l-4 border-green-400 p-3 rounded-r-lg">
                        <p class="font-bold text-green-800">🦋 سارة أحمد - الفراشة الاجتماعية</p>
                        <p class="text-sm text-gray-600">تفاعلت مع ٦ أطفال مختلفين اليوم.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Impact Section -->
    <div class="section bg-white fade-in">
        <div class="container mx-auto px-6 text-center">
            <h2 class="text-4xl font-extrabold mb-12">الأثر بالأرقام</h2>
            <div class="grid md:grid-cols-3 gap-10">
                <div class="impact-card">
                    <div class="chart-container">
                        <canvas class="impact-chart" data-value="40" data-color="#0d9488"></canvas>
                        <div class="impact-value text-teal-600">40%</div>
                    </div>
                    <h3 class="text-xl font-bold mt-4">توفير في وقت الملاحظة</h3>
                    <p class="text-gray-600">يتم تحرير وقت المعلمة للتركيز على التدريس الفعلي.</p>
                </div>
                <div class="impact-card">
                    <div class="chart-container">
                        <canvas class="impact-chart" data-value="75" data-color="#ea580c"></canvas>
                         <div class="impact-value text-orange-600">75%</div>
                    </div>
                    <h3 class="text-xl font-bold mt-4">زيادة في فرص التدخل المبكر</h3>
                    <p class="text-gray-600">يتم كشف الأطفال "غير المرئيين" قبل فوات الأوان.</p>
                </div>
                <div class="impact-card">
                    <div class="bg-gray-100 rounded-lg p-6 h-full flex flex-col justify-center">
                        <div class="text-6xl font-black text-blue-600">3</div>
                        <h3 class="text-xl font-bold mt-2">أشهر تعلم إضافي</h3>
                        <p class="text-gray-600">هو العائد التعليمي المحتمل بفضل الاهتمام الفردي.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- CTA Section -->
    <div class="section bg-teal-700 text-white text-center fade-in">
        <div class="container mx-auto px-6">
            <h2 class="text-4xl font-extrabold mb-4">هل أنتم مستعدون لرؤية المستقبل؟</h2>
            <p class="text-lg mb-8 max-w-2xl mx-auto">"ومضة" ليس مجرد أداة، بل هو استثمار في الجيل القادم. اكتشفوا كيف يمكننا تمكين معلميكم ورؤية كل طفل في فصولكم الدراسية.</p>
            <a href="#" class="bg-white text-teal-700 font-bold py-3 px-8 rounded-full text-lg hover:bg-gray-200 transition-colors">اطلب عرضًا تجريبيًا</a>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const chartElements = document.querySelectorAll('.impact-chart');
            const observerOptions = {
                root: null,
                rootMargin: '0px',
                threshold: 0.5
            };

            const observer = new IntersectionObserver((entries, observer) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const canvas = entry.target;
                        const value = parseInt(canvas.dataset.value);
                        const color = canvas.dataset.color;
                        
                        new Chart(canvas.getContext('2d'), {
                            type: 'doughnut',
                            data: {
                                datasets: [{
                                    data: [value, 100 - value],
                                    backgroundColor: [color, '#e5e7eb'],
                                    borderColor: '#ffffff',
                                    borderWidth: 4,
                                    cutout: '80%'
                                }]
                            },
                            options: {
                                responsive: true,
                                maintainAspectRatio: false,
                                animation: {
                                    animateScale: true,
                                    animateRotate: true
                                },
                                plugins: {
                                    tooltip: { enabled: false }
                                }
                            }
                        });
                        observer.unobserve(canvas);
                    }
                });
            }, observerOptions);

            chartElements.forEach(el => observer.observe(el));
            
            const fadeElements = document.querySelectorAll('.fade-in');
            const fadeObserver = new IntersectionObserver((entries, observer) => {
                 entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                        observer.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.1 });
            
            fadeElements.forEach(el => fadeObserver.observe(el));
        });
    </script>
</body>
</html>
