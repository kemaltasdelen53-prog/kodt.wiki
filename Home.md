<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GÖKTURAN Knowledge Quiz</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Inter Font -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        /* Quiz Stilleri */
        .quiz-question {
            margin-bottom: 20px;
            padding: 15px;
            background-color: #ffffff;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
            transition: transform 0.2s;
        }
        .quiz-question:hover {
            transform: translateY(-2px);
        }
        .quiz-question p {
            font-size: 1.125rem; /* 18px */
            font-weight: 700;
            color: #1f2937;
            margin-bottom: 15px;
        }
        .quiz-option {
            display: block;
            margin-bottom: 8px;
            padding: 12px;
            background-color: #f9fafb;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.2s, border 0.2s;
            border: 1px solid #e5e7eb;
        }
        .quiz-option:hover {
            background-color: #e5e7eb;
            border-color: #9ca3af;
        }
        .quiz-option input {
            margin-right: 10px;
        }
        /* Buton stili */
        #quizSubmitButton {
            background-color: #3b82f6; /* Mavi */
            transition: background-color 0.2s;
        }
        #quizSubmitButton:hover {
            background-color: #2563eb;
        }
    </style>
</head>
<body>

    <section id="quizSection" class="w-full max-w-4xl bg-white rounded-2xl shadow-2xl p-6 md:p-10">
        <h2 class="text-4xl font-extrabold text-gray-900 text-center mb-10 border-b pb-4">
            GÖKTURAN Knowledge Quiz
        </h2>

        <div id="quizContainer">
            <!-- Sorular buraya JS ile yüklenecek -->
        </div>

        <div class="text-center mt-10">
            <button id="quizSubmitButton" class="text-white font-bold py-3 px-10 rounded-xl transition-colors text-lg">
                Check Answers
            </button>
        </div>

        <div id="quizResult" class="text-center text-3xl font-extrabold mt-8 pt-4 border-t-2 border-dashed"></div>
    </section>

    <script>
        // Bilgi yarışması veri seti (8 soru)
        const quizData = [
            {
                question: "1. What is the capital city of GÖKTURAN?",
                options: ["TANG", "GAZİ", "AESTRON", "ISTANBUL"],
                answer: "GAZİ"
            },
            {
                question: "2. What is the official currency of GÖKTURAN?",
                options: ["Republic Coin", "Gökturan Dollar", "TANG", "Gazi Lira"],
                answer: "TANG"
            },
            {
                question: "3. Who is the President of GÖKTURAN?",
                options: ["Kemal Ekinci", "Mustafa Demir", "Kemal Taşdelen", "Ayşe Yılmaz"],
                answer: "Kemal Taşdelen"
            },
            {
                question: "4. What legendary creature is woven into the nation's folklore?",
                options: ["A Phoenix", "A Mountain Giant", "A Fire Bird", "The Ice Dragon (AESTRON)"],
                answer: "The Ice Dragon (AESTRON)"
            },
            {
                question: "5. What is the system of government?",
                options: ["Monarchy", "Oligarchy", "Republic", "Socialist State"],
                answer: "Republic"
            },
            {
                question: "6. When is the Children's Day celebrated?",
                options: ["The Fifteenth of May", "The Second of December", "The Sixteenth of June", "The First of January"],
                answer: "The Second of December"
            },
            {
                question: "7. What is the core phrase of GÖKTURAN's national motto?",
                options: ["Live Free, Die Proud", "Strength in Unity", "If your dream is to live here, work for it.", "Unity is Power"],
                answer: "If your dream is to live here, work for it."
            },
            {
                question: "8. What is the name of GÖKTURAN's national anthem?",
                options: ["The Song of Gazi", "GÖKTURAN", "The Republic March", "The Tang Song"],
                answer: "GÖKTURAN"
            }
        ];

        const quizContainer = document.getElementById('quizContainer');
        const quizSubmitButton = document.getElementById('quizSubmitButton');
        const quizResult = document.getElementById('quizResult');

        // Yarışmayı yükleme fonksiyonu
        function loadQuiz() {
            let quizHTML = '';
            quizData.forEach((item, index) => {
                quizHTML += `<div class="quiz-question">`;
                // Soruyu başlık olarak ekle
                quizHTML += `<p>${item.question}</p>`;
                // Seçenekleri döngüye al
                item.options.forEach(option => {
                    // Her seçenek için radio butonu ve label oluştur
                    quizHTML += `
                        <label class="quiz-option">
                            <input type="radio" name="question${index}" value="${option}">
                            ${option}
                        </label>
                    `;
                });
                quizHTML += `</div>`;
            });
            quizContainer.innerHTML = quizHTML;
        }

        // Cevapları kontrol etme fonksiyonu
        quizSubmitButton.addEventListener('click', () => {
            let score = 0;
            const totalQuestions = quizData.length;

            quizData.forEach((item, index) => {
                // Seçilen cevabı bul
                const selected = document.querySelector(`input[name="question${index}"]:checked`);
                
                // Cevap doğruysa skoru artır
                if (selected && selected.value === item.answer) {
                    score++;
                }
            });
            
            // Sonucu göster
            quizResult.textContent = `Your score is ${score} out of ${totalQuestions}.`;
            
            // Yüksek skor için özel mesaj
            if (score === totalQuestions) {
                quizResult.textContent += " Congratulations! You are a GÖKTURAN master!";
                quizResult.style.color = "#10b981"; // Emerald Green
            } else if (score >= totalQuestions / 2) {
                 quizResult.textContent += " Well done! You know the basics.";
                quizResult.style.color = "#f59e0b"; // Amber
            } else {
                 quizResult.textContent += " Keep studying the GÖKTURAN lore!";
                quizResult.style.color = "#ef4444"; // Red
            }
        });

        // Sayfa yüklendiğinde yarışmayı başlat
        loadQuiz();

    </script>
</body>
</html>

