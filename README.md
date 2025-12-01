# Consonance-Survey-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Musical Consonance Listening Test</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 16px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            padding: 40px;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
            font-size: 28px;
        }

        .instructions {
            background: #f0f4ff;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 30px;
            border-left: 4px solid #667eea;
        }

        .instructions p {
            color: #555;
            line-height: 1.6;
            margin-bottom: 10px;
        }

        .instructions strong {
            color: #667eea;
        }

        .sound-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 30px;
        }

        .sound-item {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            transition: all 0.3s ease;
            cursor: pointer;
            border: 2px solid transparent;
        }

        .sound-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
            border-color: #667eea;
        }

        .sound-item.playing {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-color: #764ba2;
        }

        .sound-item.playing .sound-label {
            color: white;
        }

        .sound-item.playing .play-btn {
            background: white;
            color: #667eea;
        }

        .sound-label {
            font-size: 18px;
            font-weight: 600;
            color: #333;
            margin-bottom: 12px;
        }

        .play-btn {
            background: #667eea;
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 25px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            width: 100%;
        }

        .play-btn:hover {
            background: #764ba2;
            transform: scale(1.05);
        }

        .play-btn:active {
            transform: scale(0.95);
        }

        .controls {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 20px;
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            align-items: center;
        }

        .control-group {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .control-group label {
            font-weight: 600;
            color: #555;
        }

        input[type="range"] {
            width: 150px;
        }

        .note-info {
            font-size: 12px;
            color: #666;
            margin-top: 8px;
            font-family: 'Courier New', monospace;
        }

        @media (max-width: 600px) {
            .container {
                padding: 20px;
            }
            
            h1 {
                font-size: 24px;
            }
            
            .sound-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎵 Musical Consonance Listening Test</h1>
        
        <div class="instructions">
            <p><strong>Instructions:</strong></p>
            <p>1. Listen to each sound sample below by clicking the play button</p>
            <p>2. Each sample is labeled with a number (e.g., "Sample 1")</p>
            <p>3. You can replay samples as many times as you need</p>
            <p>4. After listening to a sample, immediately rate it in the survey form</p>
        </div>

        <div class="controls">
            <div class="control-group">
                <label for="duration">Duration:</label>
                <input type="range" id="duration" min="1" max="5" step="0.5" value="2">
                <span id="durationValue">2.0s</span>
            </div>
            <div class="control-group">
                <label for="volume">Volume:</label>
                <input type="range" id="volume" min="0" max="100" value="50">
                <span id="volumeValue">50%</span>
            </div>
        </div>

        <div class="sound-grid" id="soundGrid"></div>
    </div>

    <script>
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        const audioContext = new AudioContext();
        
        const C4 = 261.63;
        
        const intervals = [
            { name: 'Unison', semitones: 0 },
            { name: 'Minor 2nd', semitones: 1 },
            { name: 'Major 2nd', semitones: 2 },
            { name: 'Minor 3rd', semitones: 3 },
            { name: 'Major 3rd', semitones: 4 },
            { name: 'Perfect 4th', semitones: 5 },
            { name: 'Tritone', semitones: 6 },
            { name: 'Perfect 5th', semitones: 7 },
            { name: 'Minor 6th', semitones: 8 },
            { name: 'Major 6th', semitones: 9 },
            { name: 'Minor 7th', semitones: 10 },
            { name: 'Major 7th', semitones: 11 }
        ];
        
        const timbres = ['sine', 'clarinet', 'sawtooth'];
        
        let samples = [];
        intervals.forEach(interval => {
            timbres.forEach(timbre => {
                samples.push({
                    interval: interval.name,
                    semitones: interval.semitones,
                    timbre: timbre
                });
            });
        });
        
        // Use a seeded random shuffle so order is consistent for everyone
        function seededShuffle(array, seed = 12345) {
            const shuffled = [...array];
            let currentSeed = seed;
            
            function seededRandom() {
                currentSeed = (currentSeed * 9301 + 49297) % 233280;
                return currentSeed / 233280;
            }
            
            for (let i = shuffled.length - 1; i > 0; i--) {
                const j = Math.floor(seededRandom() * (i + 1));
                [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
            }
            
            return shuffled;
        }
        
        samples = seededShuffle(samples);
        
        samples = samples.map((sample, index) => ({
            ...sample,
            sampleNumber: index + 1
        }));
        
        let currentlyPlaying = null;
        
        function getHarmonics(fundamental, timbre, numHarmonics = 8) {
            const harmonics = [];
            
            if (timbre === 'sine') {
                harmonics.push({ freq: fundamental, amp: 1.0 });
            } else if (timbre === 'clarinet') {
                for (let i = 1; i <= numHarmonics * 2; i += 2) {
                    harmonics.push({
                        freq: fundamental * i,
                        amp: 1.0 / i
                    });
                }
            } else if (timbre === 'sawtooth') {
                for (let i = 1; i <= numHarmonics; i++) {
                    harmonics.push({
                        freq: fundamental * i,
                        amp: 1.0 / i
                    });
                }
            }
            
            return harmonics;
        }
        
        function playInterval(semitones, timbre, duration) {
            if (currentlyPlaying) {
                currentlyPlaying.forEach(source => {
                    try { source.stop(); } catch(e) {}
                });
            }
            
            if (audioContext.state === 'suspended') {
                audioContext.resume();
            }
            
            const freq1 = C4;
            const freq2 = C4 * Math.pow(2, semitones / 12);
            
            const volume = document.getElementById('volume').value / 100;
            const now = audioContext.currentTime;
            
            const oscillators = [];
            
            const harmonics1 = getHarmonics(freq1, timbre);
            const harmonics2 = getHarmonics(freq2, timbre);
            
            const totalHarmonics = harmonics1.length + harmonics2.length;
            
            harmonics1.forEach(h => {
                const osc = audioContext.createOscillator();
                const gain = audioContext.createGain();
                
                osc.type = 'sine';
                osc.frequency.setValueAtTime(h.freq, now);
                
                const amplitude = (h.amp / totalHarmonics) * volume * 0.5;
                gain.gain.setValueAtTime(0, now);
                gain.gain.linearRampToValueAtTime(amplitude, now + 0.05);
                gain.gain.setValueAtTime(amplitude, now + duration - 0.1);
                gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
                
                osc.connect(gain);
                gain.connect(audioContext.destination);
                
                osc.start(now);
                osc.stop(now + duration + 0.1);
                oscillators.push(osc);
            });
            
            harmonics2.forEach(h => {
                const osc = audioContext.createOscillator();
                const gain = audioContext.createGain();
                
                osc.type = 'sine';
                osc.frequency.setValueAtTime(h.freq, now);
                
                const amplitude = (h.amp / totalHarmonics) * volume * 0.5;
                gain.gain.setValueAtTime(0, now);
                gain.gain.linearRampToValueAtTime(amplitude, now + 0.05);
                gain.gain.setValueAtTime(amplitude, now + duration - 0.1);
                gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
                
                osc.connect(gain);
                gain.connect(audioContext.destination);
                
                osc.start(now);
                osc.stop(now + duration + 0.1);
                oscillators.push(osc);
            });
            
            currentlyPlaying = oscillators;
            
            return oscillators;
        }
        
        const grid = document.getElementById('soundGrid');
        
        samples.forEach(sample => {
            const div = document.createElement('div');
            div.className = 'sound-item';
            div.innerHTML = `
                <div class="sound-label">Sample ${sample.sampleNumber}</div>
                <button class="play-btn">▶ Play</button>
                <div class="note-info">${sample.timbre} | ${sample.interval}</div>
            `;
            
            const button = div.querySelector('.play-btn');
            
            button.addEventListener('click', async (e) => {
                e.stopPropagation();
                
                // Resume audio context on first interaction
                if (audioContext.state === 'suspended') {
                    await audioContext.resume();
                }
                
                const duration = parseFloat(document.getElementById('duration').value);
                
                document.querySelectorAll('.sound-item').forEach(item => {
                    item.classList.remove('playing');
                });
                
                div.classList.add('playing');
                button.textContent = '⏸ Playing';
                
                try {
                    playInterval(sample.semitones, sample.timbre, duration);
                } catch (error) {
                    console.error('Error playing sound:', error);
                }
                
                setTimeout(() => {
                    div.classList.remove('playing');
                    button.textContent = '▶ Play';
                }, duration * 1000);
            });
            
            grid.appendChild(div);
        });
        
        document.getElementById('duration').addEventListener('input', (e) => {
            document.getElementById('durationValue').textContent = e.target.value + 's';
        });
        
        document.getElementById('volume').addEventListener('input', (e) => {
            document.getElementById('volumeValue').textContent = e.target.value + '%';
        });
        
        console.log('Sample Mapping:');
        console.table(samples.map(s => ({
            'Sample #': s.sampleNumber,
            'Interval': s.interval,
            'Timbre': s.timbre,
            'Semitones': s.semitones
        })));
    </script>
</body>
</html>
