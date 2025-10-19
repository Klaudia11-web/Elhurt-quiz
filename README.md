# Elhurt-quiz
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gra Elektryczna - Elhurt Bielsk Podlaski</title>
    
    <!-- Meta tagi dla social mediów -->
    <meta name="description" content="Interaktywna gra edukacyjna o terminach elektrycznych. Sprawdź swoją wiedzę! Sklep Elhurt - Bielsk Podlaski">
    <meta name="keywords" content="gra elektryczna, terminy elektryczne, Elhurt, Bielsk Podlaski, sklep elektryczny, edukacja">
    
    <!-- Open Graph dla Facebooka -->
    <meta property="og:title" content="🔌 Gra Elektryczna - Elhurt Quiz">
    <meta property="og:description" content="⚡ Sprawdź swoją wiedzę elektryczną! Interaktywna gra z terminami elektrycznymi dla klientów sklepu Elhurt w Bielsku Podlaskim.">
    <meta property="og:type" content="website">
    <meta property="og:image" content="https://via.placeholder.com/1200x630/1e3a8a/ffffff?text=🔌+ELHURT+QUIZ+⚡">
    <meta property="og:site_name" content="Elhurt - Sklep Elektryczny">
    
    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="🔌 Gra Elektryczna - Elhurt Quiz">
    <meta name="twitter:description" content="⚡ Sprawdź swoją wiedzę elektryczną! Gra edukacyjna dla klientów Elhurt.">
    <meta name="twitter:image" content="https://via.placeholder.com/1200x630/1e3a8a/ffffff?text=🔌+ELHURT+QUIZ+⚡">
    
    <style>
        body {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 20px;
            background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 50%, #fbbf24 100%);
            min-height: 100%;
            color: #333;
        }

        html {
            height: 100%;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
            border-bottom: 3px solid #fbbf24;
            padding-bottom: 20px;
        }

        .logo-area {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            margin-bottom: 15px;
        }

        .title {
            font-size: 2.5rem;
            font-weight: bold;
            background: linear-gradient(45deg, #1e3a8a, #3b82f6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin: 0;
        }

        .subtitle {
            color: #666;
            font-size: 1.1rem;
            margin-top: 10px;
        }

        .shop-info {
            background: linear-gradient(135deg, #fbbf24, #f59e0b);
            color: #92400e;
            padding: 15px;
            border-radius: 12px;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 600;
            border: 2px solid #d97706;
        }

        .game-area {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            margin-bottom: 30px;
        }

        .column {
            background: #f0f9ff;
            border-radius: 15px;
            padding: 20px;
            border: 2px solid #3b82f6;
        }

        .column-title {
            font-size: 1.3rem;
            font-weight: bold;
            text-align: center;
            margin-bottom: 20px;
            color: #1e3a8a;
        }

        .term, .definition {
            background: white;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1rem;
            line-height: 1.4;
            position: relative;
            overflow: hidden;
        }

        .term:hover, .definition:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(59, 130, 246, 0.2);
            border-color: #3b82f6;
        }

        .term.selected {
            border-color: #1e3a8a;
            background: linear-gradient(135deg, #1e3a8a, #3b82f6);
            color: white;
            transform: scale(1.02);
        }

        .definition.selected {
            border-color: #fbbf24;
            background: linear-gradient(135deg, #fbbf24, #f59e0b);
            color: #92400e;
            transform: scale(1.02);
        }

        .term.matched, .definition.matched {
            background: linear-gradient(135deg, #10b981, #059669);
            color: white;
            border-color: #10b981;
            cursor: default;
            animation: matchSuccess 0.6s ease;
        }

        @keyframes matchSuccess {
            0% { transform: scale(1); }
            50% { transform: scale(1.1) rotate(2deg); }
            100% { transform: scale(1) rotate(0deg); }
        }

        .lightning {
            position: absolute;
            width: 8px;
            height: 8px;
            background: #fbbf24;
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
            animation: lightning 1s ease-out forwards;
        }

        @keyframes lightning {
            0% {
                opacity: 1;
                transform: scale(0) rotate(0deg);
            }
            100% {
                opacity: 0;
                transform: scale(1.5) rotate(180deg);
            }
        }

        .controls {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .btn {
            background: linear-gradient(135deg, #1e3a8a, #3b82f6);
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(30, 58, 138, 0.3);
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(30, 58, 138, 0.4);
        }

        .btn:active {
            transform: translateY(0);
        }

        .btn.hint {
            background: linear-gradient(135deg, #fbbf24, #f59e0b);
            color: #92400e;
            box-shadow: 0 4px 15px rgba(251, 191, 36, 0.3);
        }

        .btn.hint:hover {
            box-shadow: 0 6px 20px rgba(251, 191, 36, 0.4);
        }

        .btn.share {
            background: linear-gradient(135deg, #10b981, #059669);
            box-shadow: 0 4px 15px rgba(16, 185, 129, 0.3);
        }

        .btn.share:hover {
            box-shadow: 0 6px 20px rgba(16, 185, 129, 0.4);
        }

        .progress {
            background: #e2e8f0;
            border-radius: 10px;
            height: 20px;
            margin-bottom: 20px;
            overflow: hidden;
            border: 2px solid #3b82f6;
        }

        .progress-bar {
            background: linear-gradient(135deg, #10b981, #059669);
            height: 100%;
            width: 0%;
            transition: width 0.5s ease;
            border-radius: 8px;
        }

        .score {
            text-align: center;
            font-size: 1.2rem;
            font-weight: bold;
            color: #1e3a8a;
        }

        .message {
            text-align: center;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
            font-weight: 600;
            opacity: 0;
            transform: translateY(-10px);
            transition: all 0.3s ease;
        }

        .message.show {
            opacity: 1;
            transform: translateY(0);
        }

        .message.success {
            background: #d1fae5;
            color: #065f46;
            border: 2px solid #10b981;
        }

        .message.hint {
            background: #fef3c7;
            color: #92400e;
            border: 2px solid #fbbf24;
        }

        .message.complete {
            background: #dbeafe;
            color: #1e3a8a;
            border: 2px solid #3b82f6;
        }

        .footer {
            text-align: center;
            margin-top: 30px;
            padding-top: 20px;
            border-top: 2px solid #e2e8f0;
            color: #666;
            font-size: 0.9rem;
        }

        .share-info {
            background: #f0f9ff;
            border: 2px solid #3b82f6;
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 20px;
            text-align: center;
            color: #1e3a8a;
            font-weight: 600;
        }

        @media (max-width: 768px) {
            .game-area {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .title {
                font-size: 2rem;
            }
            
            .container {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <main class="container">
        <header class="header">
            <div class="logo-area">
                <span style="font-size: 3rem;">⚡</span>
                <h1 class="title">Elhurt Quiz</h1>
                <span style="font-size: 3rem;">🔌</span>
            </div>
            <p class="subtitle">Sprawdź swoją wiedzę elektryczną!</p>
            <div class="shop-info">
                🏪 Sklep Elektryczny ELHURT - Bielsk Podlaski 🏪<br>
                Twój partner w świecie elektryki!
            </div>
        </header>

        <div class="share-info">
            📱 Podoba Ci się gra? Kliknij "Udostępnij" i podziel się nią ze znajomymi! 📱
        </div>

        <div class="message" id="message"></div>

        <div class="progress">
            <div class="progress-bar" id="progressBar"></div>
        </div>

        <div class="score" id="score">Postęp: 0/8 dopasowań</div>

        <div class="controls">
            <button class="btn" onclick="resetGame()">🔄 Nowa Gra</button>
            <button class="btn hint" onclick="showHint()">💡 Podpowiedź</button>
            <button class="btn" onclick="shuffleItems()">🔀 Wymieszaj</button>
            <button class="btn share" onclick="shareGame()">📱 Udostępnij</button>
        </div>

        <div class="game-area">
            <div class="column">
                <h2 class="column-title">⚡ Terminy Elektryczne</h2>
                <div id="termsColumn"></div>
            </div>
            <div class="column">
                <h2 class="column-title">📋 Definicje</h2>
                <div id="definitionsColumn"></div>
            </div>
        </div>

        <footer class="footer">
            <p>💡 Dziękujemy za grę! Odwiedź nas w Bielsku Podlaskim po najlepsze produkty elektryczne! 💡</p>
            <p><strong>📍 Sklep Elhurt - Bielsk Podlaski | 📞 Zadzwoń po więcej informacji</strong></p>
        </footer>
    </main>

    <script>
        const gameData = [
            {
                term: "Wyłącznik różnicowo-prądowy",
                definition: "Urządzenie zabezpieczające przed porażeniem prądem elektrycznym, reaguje na różnicę prądów"
            },
            {
                term: "Bezpiecznik",
                definition: "Element zabezpieczający instalację przed przeciążeniem i zwarciem"
            },
            {
                term: "Przewód uziemiający",
                definition: "Żółto-zielony przewód łączący urządzenia z ziemią dla bezpieczeństwa"
            },
            {
                term: "Gniazdko z bolcem",
                definition: "Gniazdko elektryczne z trzecim kontaktem uziemiającym (typu Schuko)"
            },
            {
                term: "Rozdzielnica",
                definition: "Szafa lub skrzynka zawierająca aparaturę rozdzielczą i zabezpieczającą"
            },
            {
                term: "Kabel YDY",
                definition: "Przewód instalacyjny o izolacji PVC, używany w instalacjach domowych"
            },
            {
                term: "Łącznik schodowy",
                definition: "Przełącznik umożliwiający włączanie światła z dwóch miejsc"
            },
            {
                term: "Transformator",
                definition: "Urządzenie zmieniające napięcie prądu przemiennego na wyższe lub niższe"
            }
        ];

        let selectedTerm = null;
        let selectedDefinition = null;
        let matches = 0;
        let totalPairs = gameData.length;
        let usedHints = [];

        function initGame() {
            matches = 0;
            usedHints = [];
            selectedTerm = null;
            selectedDefinition = null;
            updateScore();
            updateProgress();
            renderGame();
            hideMessage();
        }

        function renderGame() {
            const termsColumn = document.getElementById('termsColumn');
            const definitionsColumn = document.getElementById('definitionsColumn');
            
            // Shuffle arrays for random order
            const shuffledTerms = [...gameData].sort(() => Math.random() - 0.5);
            const shuffledDefinitions = [...gameData].sort(() => Math.random() - 0.5);
            
            termsColumn.innerHTML = '';
            definitionsColumn.innerHTML = '';
            
            shuffledTerms.forEach((item, index) => {
                const termDiv = document.createElement('div');
                termDiv.className = 'term';
                termDiv.textContent = item.term;
                termDiv.dataset.id = gameData.indexOf(item);
                termDiv.onclick = () => selectTerm(termDiv);
                termsColumn.appendChild(termDiv);
            });
            
            shuffledDefinitions.forEach((item, index) => {
                const defDiv = document.createElement('div');
                defDiv.className = 'definition';
                defDiv.textContent = item.definition;
                defDiv.dataset.id = gameData.indexOf(item);
                defDiv.onclick = () => selectDefinition(defDiv);
                definitionsColumn.appendChild(defDiv);
            });
        }

        function selectTerm(element) {
            if (element.classList.contains('matched')) return;
            
            // Clear previous selection
            document.querySelectorAll('.term.selected').forEach(el => el.classList.remove('selected'));
            
            selectedTerm = element;
            element.classList.add('selected');
            
            checkMatch();
        }

        function selectDefinition(element) {
            if (element.classList.contains('matched')) return;
            
            // Clear previous selection
            document.querySelectorAll('.definition.selected').forEach(el => el.classList.remove('selected'));
            
            selectedDefinition = element;
            element.classList.add('selected');
            
            checkMatch();
        }

        function checkMatch() {
            if (!selectedTerm || !selectedDefinition) return;
            
            const termId = selectedTerm.dataset.id;
            const defId = selectedDefinition.dataset.id;
            
            if (termId === defId) {
                // Correct match!
                selectedTerm.classList.add('matched');
                selectedDefinition.classList.add('matched');
                selectedTerm.classList.remove('selected');
                selectedDefinition.classList.remove('selected');
                
                // Add lightning animation
                createLightning(selectedTerm);
                createLightning(selectedDefinition);
                
                matches++;
                updateScore();
                updateProgress();
                
                showMessage(`⚡ Świetnie! "${gameData[termId].term}" zostało poprawnie dopasowane!`, 'success');
                
                if (matches === totalPairs) {
                    setTimeout(() => {
                        showMessage('🏆 Gratulacje! Jesteś prawdziwym ekspertem elektrycznym! Zapraszamy do sklepu Elhurt! 🔌', 'complete');
                    }, 1000);
                }
                
                selectedTerm = null;
                selectedDefinition = null;
            } else {
                // Incorrect match
                setTimeout(() => {
                    selectedTerm.classList.remove('selected');
                    selectedDefinition.classList.remove('selected');
                    selectedTerm = null;
                    selectedDefinition = null;
                }, 1000);
            }
        }

        function createLightning(element) {
            for (let i = 0; i < 6; i++) {
                const lightning = document.createElement('div');
                lightning.className = 'lightning';
                lightning.style.left = Math.random() * element.offsetWidth + 'px';
                lightning.style.top = Math.random() * element.offsetHeight + 'px';
                element.appendChild(lightning);
                
                setTimeout(() => lightning.remove(), 1000);
            }
        }

        function updateScore() {
            document.getElementById('score').textContent = `Postęp: ${matches}/${totalPairs} dopasowań`;
        }

        function updateProgress() {
            const percentage = (matches / totalPairs) * 100;
            document.getElementById('progressBar').style.width = percentage + '%';
        }

        function showMessage(text, type) {
            const messageEl = document.getElementById('message');
            messageEl.textContent = text;
            messageEl.className = `message ${type} show`;
            
            setTimeout(() => {
                messageEl.classList.remove('show');
            }, 3000);
        }

        function hideMessage() {
            document.getElementById('message').classList.remove('show');
        }

        function resetGame() {
            initGame();
            showMessage('🔌 Nowa gra rozpoczęta! Sprawdź swoją wiedzę elektryczną!', 'success');
        }

        function shuffleItems() {
            renderGame();
            showMessage('⚡ Elementy zostały wymieszane!', 'hint');
        }

        function showHint() {
            const unmatchedTerms = document.querySelectorAll('.term:not(.matched)');
            const unmatchedDefs = document.querySelectorAll('.definition:not(.matched)');
            
            if (unmatchedTerms.length === 0) {
                showMessage('🎉 Wszystkie pary zostały już dopasowane!', 'complete');
                return;
            }
            
            // Find a pair that hasn't been hinted yet
            let hintPair = null;
            for (let i = 0; i < gameData.length; i++) {
                if (!usedHints.includes(i)) {
                    const termEl = document.querySelector(`.term[data-id="${i}"]:not(.matched)`);
                    const defEl = document.querySelector(`.definition[data-id="${i}"]:not(.matched)`);
                    if (termEl && defEl) {
                        hintPair = i;
                        break;
                    }
                }
            }
            
            if (hintPair !== null) {
                usedHints.push(hintPair);
                const hintTerm = gameData[hintPair].term;
                showMessage(`💡 Podpowiedź: Poszukaj definicji dla "${hintTerm}"`, 'hint');
            } else {
                showMessage('🤔 Wszystkie dostępne podpowiedzi zostały już wykorzystane!', 'hint');
            }
        }

        function shareGame() {
            const gameUrl = window.location.href;
            const shareText = "🔌⚡ Sprawdź swoją wiedzę elektryczną! Interaktywna gra od sklepu Elhurt w Bielsku Podlaskim! ⚡🔌";
            
            if (navigator.share) {
                // Native sharing API (mobile)
                navigator.share({
                    title: '🔌 Elhurt Quiz - Gra Elektryczna',
                    text: shareText,
                    url: gameUrl
                }).catch(err => console.log('Błąd udostępniania:', err));
            } else {
                // Fallback - copy to clipboard
                const fullText = `${shareText}\n\n🎮 Zagraj tutaj: ${gameUrl}`;
                navigator.clipboard.writeText(fullText).then(() => {
                    showMessage('📋 Link skopiowany! Możesz go wkleić na Facebooku lub gdzie chcesz!', 'success');
                }).catch(() => {
                    // Manual fallback
                    const textArea = document.createElement('textarea');
                    textArea.value = fullText;
                    document.body.appendChild(textArea);
                    textArea.select();
                    document.execCommand('copy');
                    document.body.removeChild(textArea);
                    showMessage('📋 Link skopiowany! Możesz go wkleić na Facebooku!', 'success');
                });
            }
        }

        // Initialize game on load
        initGame();
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'990e052f34e8b659',t:'MTc2MDg1MzI2MS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
