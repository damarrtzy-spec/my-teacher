<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Teacher - Belajar Bahasa Inggris</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        /* CSS Variabel untuk Tema Modern */
        :root {
            --primary-color: #4F46E5;
            --secondary-color: #818CF8;
            --bg-color: #F3F4F6;
            --text-color: #1F2937;
            --chat-bg: #FFFFFF;
            --user-msg: #4F46E5;
            --ai-msg: #E5E7EB;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            flex-direction: column;
            min-height: 100vh;
        }

        /* Navigasi */
        header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 1.5rem 2rem;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        header h1 {
            font-weight: 600;
            font-size: 2rem;
            letter-spacing: 1px;
        }

        header p {
            font-weight: 300;
            font-size: 0.9rem;
            opacity: 0.9;
        }

        /* Kontainer Utama */
        main {
            flex: 1;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 2rem;
        }

        /* Desain Kotak Chat */
        .chat-container {
            width: 100%;
            max-width: 800px;
            background: var(--chat-bg);
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.05);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            height: 70vh;
        }

        .chat-header {
            background: var(--chat-bg);
            padding: 1.5rem;
            border-bottom: 1px solid #E5E7EB;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .ai-avatar {
            width: 50px;
            height: 50px;
            background: var(--primary-color);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .chat-header-text h2 {
            font-size: 1.2rem;
            color: var(--text-color);
        }

        .chat-header-text p {
            font-size: 0.8rem;
            color: #6B7280;
        }

        /* Area Pesan */
        .chat-box {
            flex: 1;
            padding: 1.5rem;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 15px;
            background: #FAFAFA;
        }

        .message {
            max-width: 75%;
            padding: 12px 18px;
            border-radius: 15px;
            font-size: 0.95rem;
            line-height: 1.5;
            animation: fadeIn 0.3s ease-in-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .ai-message {
            background: var(--ai-msg);
            color: var(--text-color);
            align-self: flex-start;
            border-bottom-left-radius: 0;
        }

        .user-message {
            background: var(--user-msg);
            color: white;
            align-self: flex-end;
            border-bottom-right-radius: 0;
        }

        /* Area Input & Mic */
        .input-area {
            padding: 1rem 1.5rem;
            background: var(--chat-bg);
            border-top: 1px solid #E5E7EB;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .input-area input {
            flex: 1;
            padding: 12px 20px;
            border: 1px solid #D1D5DB;
            border-radius: 30px;
            outline: none;
            font-size: 1rem;
            transition: all 0.3s;
        }

        .input-area input:focus {
            border-color: var(--primary-color);
            box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.2);
        }

        .btn {
            width: 45px;
            height: 45px;
            border: none;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-mic {
            background: #F3F4F6;
            color: #EF4444;
        }

        .btn-mic:hover {
            background: #FEE2E2;
        }

        .btn-mic.recording {
            background: #EF4444;
            color: white;
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.7); }
            70% { box-shadow: 0 0 0 10px rgba(239, 68, 68, 0); }
            100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }
        }

        .btn-send {
            background: var(--primary-color);
            color: white;
        }

        .btn-send:hover {
            background: #4338CA;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 1rem;
            background: #1F2937;
            color: white;
            font-size: 0.9rem;
        }

        .developer-name {
            color: var(--secondary-color);
            font-weight: 600;
        }
    </style>
</head>
<body>

    <header>
        <h1><i class="fa-solid fa-graduation-cap"></i> My Teacher</h1>
        <p>Platform Belajar Bahasa Inggris Interaktif Berbasis AI</p>
    </header>

    <main>
        <div class="chat-container">
            <div class="chat-header">
                <div class="ai-avatar"><i class="fa-solid fa-robot"></i></div>
                <div class="chat-header-text">
                    <h2>Guru AI</h2>
                    <p>Siap membantu bahasa Inggrismu! (Status: Online)</p>
                </div>
            </div>

            <div class="chat-box" id="chat-box">
                <div class="message ai-message">
                    Hello! Welcome to <strong>My Teacher</strong>. Saya adalah asisten AI yang siap membantu Anda belajar bahasa Inggris. Anda bisa mengetik pertanyaan atau menekan ikon mikrofon untuk berbicara. What do you want to learn today?
                </div>
            </div>

            <div class="input-area">
                <button class="btn btn-mic" id="mic-btn" title="Gunakan Suara (Bicara dalam bahasa Inggris/Indonesia)"><i class="fa-solid fa-microphone"></i></button>
                <input type="text" id="user-input" placeholder="Type your message here..." autocomplete="off">
                <button class="btn btn-send" id="send-btn" title="Kirim Pesan"><i class="fa-solid fa-paper-plane"></i></button>
            </div>
        </div>
    </main>

    <footer>
        <p>&copy; 2026 My Teacher | Dibuat dengan bangga oleh <span class="developer-name">Damar Wahyu</span></p>
    </footer>

    <script>
        const chatBox = document.getElementById('chat-box');
        const userInput = document.getElementById('user-input');
        const sendBtn = document.getElementById('send-btn');
        const micBtn = document.getElementById('mic-btn');

        // Fungsi Menambahkan Pesan ke Layar
        function appendMessage(sender, text) {
            const msgDiv = document.createElement('div');
            msgDiv.classList.add('message');
            msgDiv.classList.add(sender === 'user' ? 'user-message' : 'ai-message');
            msgDiv.innerHTML = text;
            chatBox.appendChild(msgDiv);
            chatBox.scrollTop = chatBox.scrollHeight; // Auto-scroll ke bawah
        }

        // Fungsi Simulasi Jawaban AI
        function generateAIResponse(userText) {
            const lowerText = userText.toLowerCase();
            let response = "";

            // Simulasi respon (Karena ini front-end statis, kita pakai logika dasar)
            // Di masa depan, bagian ini bisa diganti dengan Fetch API ke server OpenAI/Gemini
            if (lowerText.includes("hello") || lowerText.includes("halo")) {
                response = "Hello there! How can I help you improve your English today?";
            } else if (lowerText.includes("belajar") || lowerText.includes("learn")) {
                response = "That's great! Let's start. Do you want to practice grammar, vocabulary, or speaking?";
            } else if (lowerText.includes("nama")) {
                response = "I am your AI English Teacher on the 'My Teacher' platform built by Damar Wahyu!";
            } else {
                response = "That's interesting! Can you try to explain that more in English? Let's practice! <br><br><i>(Catatan: Untuk AI yang benar-benar cerdas, sambungkan web ini ke API AI nyata di backend nanti ya!)</i>";
            }

            // Tunda sedikit seolah-olah AI sedang "mengetik"
            setTimeout(() => {
                appendMessage('ai', response);
            }, 1000);
        }

        // Event Listener Tombol Kirim
        function handleSend() {
            const text = userInput.value.trim();
            if (text !== '') {
                appendMessage('user', text);
                userInput.value = '';
                generateAIResponse(text);
            }
        }

        sendBtn.addEventListener('click', handleSend);
        userInput.addEventListener('keypress', function(e) {
            if (e.key === 'Enter') handleSend();
        });

        // KONFIGURASI MIKROFON (Web Speech API)
        // Mengecek dukungan browser
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        
        if (SpeechRecognition) {
            const recognition = new SpeechRecognition();
            // recognition.lang = 'en-US'; // Ubah ke 'id-ID' jika ingin mendeteksi bahasa Indonesia
            recognition.continuous = false;
            recognition.interimResults = false;

            micBtn.addEventListener('click', () => {
                recognition.start();
                micBtn.classList.add('recording');
                userInput.placeholder = "Mendengarkan...";
            });

            recognition.onresult = (event) => {
                const transcript = event.results[0][0].transcript;
                userInput.value = transcript;
                handleSend(); // Otomatis mengirim setelah selesai bicara
            };

            recognition.onspeechend = () => {
                recognition.stop();
            };

            recognition.onend = () => {
                micBtn.classList.remove('recording');
                userInput.placeholder = "Type your message here...";
            };

            recognition.onerror = (event) => {
                console.error("Kesalahan mikrofon: " + event.error);
                micBtn.classList.remove('recording');
                userInput.placeholder = "Error mikrofon. Coba lagi.";
                setTimeout(() => userInput.placeholder = "Type your message here...", 2000);
            };
        } else {
            micBtn.addEventListener('click', () => {
                alert("Maaf, browser Anda tidak mendukung fitur mikrofon (Web Speech API). Gunakan Google Chrome.");
            });
        }
    </script>
</body>
</html>
