

<template>
<link rel="icon" href="/vite.svg">
  <div class="game-container" :class="{ 'dark-theme': darkMode }">
    <!-- Start Screen -->
    <div v-if="!gameStarted" class="start-screen">
      <div class="start-card">
        <h1>🧩 Rwanda History Puzzle</h1>
        <p>Complete 10 levels to learn about Rwanda's historical figures!</p>
        
        <div class="start-options">
          <button @click="startGame" class="start-btn">🎮 Start Game</button>
          <button @click="toggleTheme" class="theme-btn">🌓 Theme</button>
       <button @click="toggleSound" class="sound-btn">
            {{ soundEnabled ? '🔊 Sound On' : '🔇 Sound Off' }}
          </button>
        </div>
        
        <!-- Difficulty Selection -->
        <div class="difficulty-section">
          <label>⚡ Difficulty Level:</label>
          <div class="difficulty-buttons">
            <button @click="setDifficulty('easy')" :class="{ active: difficulty === 'easy' }" class="diff-easy">🌟 Easy</button>
            <button @click="setDifficulty('medium')" :class="{ active: difficulty === 'medium' }" class="diff-medium">⚡ Medium</button>
            <button @click="setDifficulty('hard')" :class="{ active: difficulty === 'hard' }" class="diff-hard">🔥 Hard</button>
          </div>
        </div>
        
        <!-- High Scores -->
        <div class="high-scores-section">
          <h3>🏆 High Scores</h3>
          <div class="scores-list">
            <div v-for="(score, idx) in highScores" :key="idx" class="score-item">
              <span>{{ idx + 1 }}.</span>
              <span>{{ score.name }}</span>
              <span>{{ score.score }} pts</span>
              <span>{{ score.level }} levels</span>
            </div>
            <p v-if="highScores.length === 0" class="no-scores">No scores yet. Play now!</p>
          </div>
        </div>
        
        <div class="instructions">
          <h3>📖 How to Play</h3>
          <p>• Click on tiles next to the empty space to move them</p>
          <p>• Arrange all tiles in the correct order (1-8)</p>
          <p>• Complete each level faster for higher score!</p>
          <p>• Learn about Rwanda's history as you progress</p><br><br>
          <p style="yellow";>🌟⭐🌟⭐TUMENYE AMATEKA YURWANDA BICIYE MUMIKINO</P>
        </div>
      </div>
    </div>
    
    <!-- Main Game -->
    <div v-else class="container">
      <div class="game-header">
        <h1>🧩 Rwanda History Puzzle</h1>
        <button @click="showDifficultyMenu = !showDifficultyMenu" class="btn-diff">
          ⚡ {{ difficulty.toUpperCase() }}
        </button>
      </div>
      
      <!-- Stats -->
      <div class="stats">
        <div class="stat-card">
          <span class="stat-label">Level</span>
          <span class="stat-value">{{ currentLevel + 1 }}/10</span>
        </div>
        <div class="stat-card">
          <span class="stat-label">Score</span>
          <span class="stat-value">{{ score }}</span>
        </div>
        <div class="stat-card">
          <span class="stat-label">Moves</span>
          <span class="stat-value">{{ moveCount }}</span>
        </div>
        <div class="stat-card">
          <span class="stat-label">Time</span>
          <span class="stat-value">{{ formattedTime }}</span>
        </div>
      </div>
      
      <!-- Progress Bar -->
      <div class="progress-section">
        <div class="progress-label">
          <span>Level Progress</span>
          <span>{{ currentLevel + 1 }}/10</span>
        </div>
        <div class="progress-bar">
          <div class="progress-fill" :style="{ width: ((currentLevel + 1) / 10 * 100) + '%' }"></div>
        </div>
      </div>
      
      <!-- Puzzle Board -->
      <div class="board-wrapper">
        <div class="board">
          <div v-for="(tile, index) in tiles" 
               :key="index"
               class="tile"
               :class="{ 'move-animation': lastMoveIndex === index, 'correct-tile': isTileCorrect(tile, index) }"
               @click="moveTile(index)">
            <div v-if="tile !== 0" 
                 class="piece" 
                 :style="getTileStyle(tile)">
              <div class="number">{{ tile }}</div>
            </div>
            <div v-else class="empty"></div>
          </div>
        </div>
      </div>
      
      <!-- Control Buttons -->
      <div class="buttons">
        <button @click="shuffleTiles" class="btn btn-secondary">🔀 Shuffle</button>
        <button @click="resetGame" class="btn btn-primary">🔄 Reset Level</button>
        <button @click="toggleSound" class="btn btn-secondary">
          {{ soundEnabled ? '🔊' : '🔇' }}
        </button>
        <button @click="toggleBgMusic" class="btn btn-secondary">
          {{ bgMusicPlaying ? '🎵' : '🎵🔴' }}
        </button>
      </div>
      
      <!-- Audio Buttons -->
      <div class="audio-buttons">
        <button @click="playCustomAudio(1)" class="btn audio-btn audio-btn-1">
          🎵 Audio 1 - Umurimo w'umwami
        </button>
        <button @click="playCustomAudio(2)" class="btn audio-btn audio-btn-2">
          🎵 Audio 2 - Inkovu y'igihugu
        </button>
        <button @click="playCustomAudio(3)" class="btn audio-btn audio-btn-3">
          🎵 Audio 3 - Amashyo y'inka
        </button>
      </div>
      
      <!-- History Card -->
      <div class="history-card">
        <div class="history-icon">📜</div>
        <div class="history-content">
          <h3>Historical Fact</h3>
          <p>{{ currentLevelFact }}</p>
        </div>
      </div>
      
      <!-- Fun Fact -->
      <div class="fun-fact">
        <h3>📖 Fun Fact</h3>
        <p>{{ currentFact || 'Complete the level to learn more!' }}</p>
      </div>
      
      <!-- Next Level Button -->
      <button 
        v-if="won && currentLevel < 9" 
        @click="nextLevel" 
        class="btn btn-success">
        🔓 Unlock Next Picture
      </button>
      
      <!-- Complete Game Button -->
      <button 
        v-else-if="won && currentLevel === 9 && !gameCompleted" 
        @click="completeGame" 
        class="btn btn-success">
        🏁 Complete Game
      </button>
      
      <!-- Victory Modal with Confetti -->
      <div v-if="won && !gameCompleted && currentLevel < 10" class="modal-overlay">
        <div class="trophy-screen">
          <div class="trophy-icon">🏆</div>
          <h2>Level {{ currentLevel + 1 }} Complete!</h2>
          <p>You completed the puzzle!</p>
          <div class="level-stats">
            <p>⭐ Level Score: {{ lastLevelScore }}</p>
            <p>⏱️ Time: {{ formattedTime }}</p>
            <p>🖱️ Moves: {{ moveCount }}</p>
          </div>
          <div class="fun-fact">
            <h3>📖 Did You Know?</h3>
            <p>{{ currentFact }}</p>
          </div>
          <button v-if="currentLevel < 9" @click="nextLevel" class="btn btn-success">
            Next Level →
          </button>
          <button v-else-if="currentLevel === 9" @click="completeGame" class="btn btn-success">
            🏁 Complete Game
          </button>
        </div>
      </div>
      
      <!-- Completion Screen -->
      <div v-if="gameCompleted" class="completion-screen">
        <canvas ref="confettiCanvas" class="confetti-canvas"></canvas>
        <h2>🏆 You Completed All 10 Levels! 🏆</h2>
        <p>Final Score: {{ score }}</p>
        <p>Total Time: {{ totalFormattedTime }}</p>
        <p>Total Moves: {{ totalMoves }}</p>
        
        <!-- Save High Score -->
        <div class="save-score" v-if="!scoreSaved">
          <input v-model="playerName" placeholder="Enter your name" maxlength="15">
          <button @click="saveHighScore" class="btn btn-primary">💾 Save Score</button>
        </div>
        
        <button @click="resetGame" class="btn btn-primary">
          🎮 Play Again
        </button>
      </div>
    </div>
  </div>
</template>

<script>
// ============================================================
// AMAJWI YOSE (MP3 FILES)
// ============================================================
import clickSound from '../assets/sounds/click.mp3'
import moveSound from '../assets/sounds/move.mp3'
import errorSound from '../assets/sounds/error.mp3'
import winSound from '../assets/sounds/win.mp3'
import shuffleSound from '../assets/sounds/shuffle.mp3'
import levelupSound from '../assets/sounds/levelup.mp3'
import completeSound from '../assets/sounds/complete.mp3'

// MASAMBA BACKGROUND MUSIC - Traditional Rwandan Beat
import bgMusicFile from '../assets/sounds/background.mp3'

// Custom audio za Masamba
import audio1 from '../assets/sounds/audio (1).mp3'
import audio2 from '../assets/sounds/audio (2).mp3'
import audio3 from '../assets/sounds/audio (3).mp3'

// Images
import picture1 from '../assets/picture1.jpg'
import picture2 from '../assets/picture2.jpg'
import picture3 from '../assets/picture3.jpg'
import picture4 from '../assets/picture4.jpg'
import picture5 from '../assets/picture5.jpg'
import picture6 from '../assets/picture6.jpg'
import picture7 from '../assets/picture7.jpg'
import picture8 from '../assets/picture8.jpg'
import picture9 from '../assets/picture9.jpg'
import picture10 from '../assets/picture10.jpg'

export default {
  name: 'PuzzleGame',

  data() {
    return {
      // Game State
      gameStarted: false,
      gameCompleted: false,
      won: false,
      darkMode: false,
      soundEnabled: true,
      
      // Difficulty
      difficulty: 'medium',
      showDifficultyMenu: false,
      
      // High Scores
      highScores: [],
      playerName: '',
      scoreSaved: false,
      
      // Audio objects
      audioClick: null,
      audioMove: null,
      audioError: null,
      audioWin: null,
      audioShuffle: null,
      audioLevelup: null,
      audioComplete: null,
      audioCustom1: null,
      audioCustom2: null,
      audioCustom3: null,
      backgroundMusic: null,
      bgMusicPlaying: false,      // ✅ HINDURE: NTA autoplay mbere
      bgMusicStarted: false,      // ✅ Ingero nyinshi yo kutangiza rimwe
      
      // Scores & Stats
      score: 0,
      currentLevel: 0,
      moveCount: 0,
      lastLevelScore: 0,
      
      // Timer
      timer: null,
      elapsedSeconds: 0,
      totalElapsedSeconds: 0,
      
      // Puzzle
      tiles: [1, 2, 3, 4, 5, 6, 7, 8, 0],
      lastMoveIndex: null,
      
      // Images
      images: [picture1, picture2, picture3, picture4, picture5, picture6, picture7, picture8, picture9, picture10],
      
      // Confetti
      confettiInterval: null,
      
      // Historical Facts
      facts: [
        "King Kigeli V Ndahindurwa was the last king of Rwanda, ruling briefly in 1959-1961 before the monarchy was abolished.",
        "Agathe Uwilingiyimana was Rwanda's first female Prime Minister, serving in 1993 before her tragic assassination.",
        "Mutara III Rudahigwa was a beloved king who converted to Catholicism and helped modernize Rwanda in the 1930s-1950s.",
        "Alexis Kagame was a famous Rwandan historian, philosopher, and priest who preserved Rwandan oral traditions.",
        "Rosalie Gicanda was the last queen of Rwanda, remembered for her dignity and tragic death during the 1994 genocide.",
        "Ruganzu Ndoli is remembered as a legendary king from the 16th century who expanded the Rwandan kingdom.",
        "Felicite Niyitegeka is remembered for her courage in saving lives during the 1994 genocide before being martyred.",
        "Kanjogera played a major role in the royal court as the queen mother in the late 19th and early 20th century.",
        "Yuhi V Musinga was one of Rwanda's kings who ruled from 1896 to 1931 during the German and Belgian colonial period.",
        "Historical figures help us understand Rwanda's past - the country has over 10 documented kings in its monarchy history."
      ],
      
      currentFact: "",
      currentLevelFact: ""
    }
  },

  computed: {
    formattedTime() {
      const minutes = Math.floor(this.elapsedSeconds / 60)
      const seconds = this.elapsedSeconds % 60
      return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
    },
    
    totalFormattedTime() {
      const minutes = Math.floor(this.totalElapsedSeconds / 60)
      const seconds = this.totalElapsedSeconds % 60
      return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
    },
    
    totalMoves() {
      return this.moveCount
    }
  },

  mounted() {
    const savedTheme = localStorage.getItem('puzzle-theme')
    if (savedTheme === 'dark') this.darkMode = true
    
    const savedSound = localStorage.getItem('puzzle-sound')
    if (savedSound !== null) this.soundEnabled = savedSound === 'true'
    
    const savedDifficulty = localStorage.getItem('puzzle-difficulty')
    if (savedDifficulty) this.difficulty = savedDifficulty
    
    this.currentLevelFact = this.facts[0]
    this.loadHighScores()
    this.initAudio()
  },

  beforeDestroy() {
    this.stopTimer()
    this.stopConfetti()
    if (this.backgroundMusic) {
      this.backgroundMusic.pause()
    }
  },

  methods: {
    // ========== DIFFICULTY ==========
    setDifficulty(level) {
      this.difficulty = level
      localStorage.setItem('puzzle-difficulty', level)
      this.playSound('click')
    },
    
    getShuffleCount() {
      switch(this.difficulty) {
        case 'easy': return 30
        case 'medium': return 60
        case 'hard': return 100
        default: return 60
      }
    },
    
    // ========== HIGH SCORES ==========
    loadHighScores() {
      const saved = localStorage.getItem('puzzle-highscores')
      if (saved) {
        this.highScores = JSON.parse(saved)
      } else {
        this.highScores = []
      }
    },
    
    saveHighScore() {
      if (!this.playerName.trim()) this.playerName = "Anonymous"
      
      const newScore = {
        name: this.playerName,
        score: this.score,
        level: this.currentLevel + 1,
        date: new Date().toLocaleDateString()
      }
      
      this.highScores.push(newScore)
      this.highScores.sort((a, b) => b.score - a.score)
      this.highScores = this.highScores.slice(0, 10)
      
      localStorage.setItem('puzzle-highscores', JSON.stringify(this.highScores))
      this.scoreSaved = true
      this.playSound('win')
    },
    
    // ========== CONFETTI ==========
    startConfetti() {
      const canvas = this.$refs.confettiCanvas
      if (!canvas) return
      
      canvas.width = window.innerWidth
      canvas.height = window.innerHeight
      const ctx = canvas.getContext('2d')
      
      const particles = []
      const colors = ['#ff0000', '#11e952', '#0000ff', '#ffff00', '#ff00ff', '#00ffff', '#ffa500', '#ff69b4']
      
      for (let i = 0; i < 150; i++) {
        particles.push({
          x: Math.random() * canvas.width,
          y: Math.random() * canvas.height - canvas.height,
          size: Math.random() * 8 + 4,
          color: colors[Math.floor(Math.random() * colors.length)],
          speedX: (Math.random() - 0.5) * 4,
          speedY: Math.random() * 8 + 5,
          rotation: Math.random() * 360,
          rotationSpeed: (Math.random() - 0.5) * 15
        })
      }
      
      let animationFrame
      let startTime = Date.now()
      
      const animate = () => {
        ctx.clearRect(0, 0, canvas.width, canvas.height)
        
        let allDead = true
        for (let p of particles) {
          if (p.y < canvas.height + 100) {
            allDead = false
            p.x += p.speedX
            p.y += p.speedY
            p.rotation += p.rotationSpeed
            
            ctx.save()
            ctx.translate(p.x, p.y)
            ctx.rotate(p.rotation * Math.PI / 180)
            ctx.fillStyle = p.color
            ctx.fillRect(-p.size/2, -p.size/2, p.size, p.size)
            ctx.restore()
          }
        }
        
        if (!allDead && Date.now() - startTime < 4000) {
          animationFrame = requestAnimationFrame(animate)
        } else {
          ctx.clearRect(0, 0, canvas.width, canvas.height)
          cancelAnimationFrame(animationFrame)
        }
      }
      
      animate()
      
      setTimeout(() => {
        if (animationFrame) cancelAnimationFrame(animationFrame)
        ctx.clearRect(0, 0, canvas.width, canvas.height)
      }, 4000)
    },
    
    stopConfetti() {
      if (this.confettiInterval) {
        clearInterval(this.confettiInterval)
        this.confettiInterval = null
      }
    },
    
    // ========== MASAMBA BACKGROUND MUSIC ==========
    toggleBgMusic() {
      if (!this.backgroundMusic) return
      
      if (this.bgMusicPlaying) {
        this.backgroundMusic.pause()
        this.bgMusicPlaying = false
      } else {
        this.backgroundMusic.play().catch(e => console.log('🎵 Masamba music error:', e))
        this.bgMusicPlaying = true
      }
    },
    
    // ========== AUDIO INIT ==========
    initAudio() {
      this.audioClick = new Audio(clickSound)
      this.audioMove = new Audio(moveSound)
      this.audioError = new Audio(errorSound)
      this.audioWin = new Audio(winSound)
      this.audioShuffle = new Audio(shuffleSound)
      this.audioLevelup = new Audio(levelupSound)
      this.audioComplete = new Audio(completeSound)
      
      this.audioCustom1 = new Audio(audio1)
      this.audioCustom2 = new Audio(audio2)
      this.audioCustom3 = new Audio(audio3)
      
      this.backgroundMusic = new Audio(bgMusicFile)
      this.backgroundMusic.loop = true
      this.backgroundMusic.volume = 0.25
      
      const gameSounds = [this.audioClick, this.audioMove, this.audioError, this.audioWin, 
                          this.audioShuffle, this.audioLevelup, this.audioComplete]
      gameSounds.forEach(sound => {
        if (sound) sound.volume = 0.5
      })
      
      if (this.audioCustom1) this.audioCustom1.volume = 0.7
      if (this.audioCustom2) this.audioCustom2.volume = 0.7
      if (this.audioCustom3) this.audioCustom3.volume = 0.7
      
      // ✅ WAKUREHO autoplay yose hano - nta kizakina kugeza ukanda Start
    },
    
    playSound(soundType) {
      if (!this.soundEnabled) return
      
      let sound = null
      switch(soundType) {
        case 'click': sound = this.audioClick; break
        case 'move': sound = this.audioMove; break
        case 'error': sound = this.audioError; break
        case 'win': sound = this.audioWin; break
        case 'shuffle': sound = this.audioShuffle; break
        case 'levelup': sound = this.audioLevelup; break
        case 'complete': sound = this.audioComplete; break
      }
      
      if (sound) {
        sound.currentTime = 0
        sound.play().catch(e => console.log('Audio error:', e))
      }
    },
    
    playCustomAudio(audioNumber) {
      if (!this.soundEnabled) return
      
      let sound = null
      switch(audioNumber) {
        case 1: sound = this.audioCustom1; break
        case 2: sound = this.audioCustom2; break
        case 3: sound = this.audioCustom3; break
      }
      
      if (sound) {
        sound.currentTime = 0
        sound.play().catch(e => console.log('Custom audio error:', e))
      }
      this.playSound('click')
    },
    
    isTileCorrect(tile, index) {
      return tile !== 0 && tile === index + 1
    },
    
    startGame() {
      this.gameStarted = true
      this.resetGameState()
      this.startTimer()
      this.playSound('click')
      
      // ✅ TANGIZA BACKGROUND MUSIC GUSA NYUMA Y'UKANDA START (rimwe gusa)
      if (this.backgroundMusic && !this.bgMusicStarted) {
        this.bgMusicStarted = true
        this.bgMusicPlaying = true
        this.backgroundMusic.currentTime = 0
        this.backgroundMusic.play().catch(e => console.log('🎵 Masamba started after Start button!', e))
      }
    },
    
    resetGameState() {
      this.score = 0
      this.currentLevel = 0
      this.moveCount = 0
      this.totalElapsedSeconds = 0
      this.won = false
      this.gameCompleted = false
      this.scoreSaved = false
      this.playerName = ''
      this.tiles = [1, 2, 3, 4, 5, 6, 7, 8, 0]
      this.currentLevelFact = this.facts[0]
      this.currentFact = ""
      this.shuffleTiles()
    },
    
    resetGame() {
      this.stopTimer()
      this.resetGameState()
      this.startTimer()
      this.playSound('click')
      
      // ✅ Iyo ukina bundi, niba background yari ihagaritse, isubiremo
      if (this.gameCompleted && this.backgroundMusic && !this.bgMusicPlaying) {
        this.bgMusicPlaying = true
        this.backgroundMusic.currentTime = 0
        this.backgroundMusic.play().catch(e => console.log('🎵 Masamba restarted', e))
      }
      
      this.gameCompleted = false
    },
    
    startTimer() {
      this.stopTimer()
      this.elapsedSeconds = 0
      this.timer = setInterval(() => {
        if (!this.won && this.gameStarted && !this.gameCompleted) {
          this.elapsedSeconds++
          
          // Time limit based on difficulty
          let timeLimit = 0
          switch(this.difficulty) {
            case 'easy': timeLimit = 120; break
            case 'medium': timeLimit = 90; break
            case 'hard': timeLimit = 60; break
          }
          
          if (timeLimit > 0 && this.elapsedSeconds >= timeLimit && !this.won) {
            this.playSound('error')
            this.shuffleTiles()
            this.elapsedSeconds = 0
          }
        }
      }, 1000)
    },
    
    stopTimer() {
      if (this.timer) {
        clearInterval(this.timer)
        this.timer = null
      }
    },
    
    shuffleTiles() {
      this.won = false
      this.lastMoveIndex = null
      
      const shuffleCount = this.getShuffleCount()
      for (let s = 0; s < shuffleCount; s++) {
        const emptyIndex = this.tiles.indexOf(0)
        const neighbors = this.getNeighbors(emptyIndex)
        if (neighbors.length > 0) {
          const randomNeighbor = neighbors[Math.floor(Math.random() * neighbors.length)]
          ;[this.tiles[emptyIndex], this.tiles[randomNeighbor]] = [this.tiles[randomNeighbor], this.tiles[emptyIndex]]
        }
      }
      
      while (!this.isSolvable()) {
        const i = Math.floor(Math.random() * 8)
        const j = Math.floor(Math.random() * 8)
        if (i !== j && this.tiles[i] !== 0 && this.tiles[j] !== 0) {
          ;[this.tiles[i], this.tiles[j]] = [this.tiles[j], this.tiles[i]]
        }
      }
      
      this.moveCount = 0
      this.playSound('shuffle')
    },
    
    getNeighbors(index) {
      const neighbors = []
      const row = Math.floor(index / 3)
      const col = index % 3
      
      if (row > 0) neighbors.push(index - 3)
      if (row < 2) neighbors.push(index + 3)
      if (col > 0) neighbors.push(index - 1)
      if (col < 2) neighbors.push(index + 1)
      
      return neighbors
    },
    
    isSolvable() {
      let inversionCount = 0
      for (let i = 0; i < this.tiles.length - 1; i++) {
        for (let j = i + 1; j < this.tiles.length; j++) {
          if (this.tiles[i] !== 0 && this.tiles[j] !== 0 && this.tiles[i] > this.tiles[j]) {
            inversionCount++
          }
        }
      }
      return inversionCount % 2 === 0
    },
    
    moveTile(index) {
      if (this.won || this.gameCompleted) return
      
      const emptyIndex = this.tiles.indexOf(0)
      
      if (this.isAdjacent(index, emptyIndex)) {
        [this.tiles[index], this.tiles[emptyIndex]] = [this.tiles[emptyIndex], this.tiles[index]]
        
        this.moveCount++
        this.lastMoveIndex = index
        setTimeout(() => { this.lastMoveIndex = null }, 200)
        this.playSound('move')
        
        this.checkWin()
      } else {
        this.playSound('error')
      }
    },
    
    isAdjacent(index, emptyIndex) {
      const row1 = Math.floor(index / 3)
      const col1 = index % 3
      const row2 = Math.floor(emptyIndex / 3)
      const col2 = emptyIndex % 3
      
      return (Math.abs(row1 - row2) + Math.abs(col1 - col2)) === 1
    },
    
    calculateLevelScore() {
      const timeBonus = Math.max(0, 120 - this.elapsedSeconds) * 5
      const moveBonus = Math.max(0, 150 - this.moveCount) * 3
      let difficultyMultiplier = 1
      
      switch(this.difficulty) {
        case 'easy': difficultyMultiplier = 1; break
        case 'medium': difficultyMultiplier = 1.5; break
        case 'hard': difficultyMultiplier = 2; break
      }
      
      let levelScore = (200 + timeBonus + moveBonus) * difficultyMultiplier
      levelScore = Math.max(50, Math.min(2000, levelScore))
      
      return Math.floor(levelScore)
    },
    
    checkWin() {
      const correct = [1, 2, 3, 4, 5, 6, 7, 8, 0]
      
      if (JSON.stringify(this.tiles) === JSON.stringify(correct)) {
        this.won = true
        this.lastLevelScore = this.calculateLevelScore()
        this.score += this.lastLevelScore
        this.currentFact = this.facts[this.currentLevel]
        this.totalElapsedSeconds += this.elapsedSeconds
        
        this.playSound('win')
        this.startConfetti()
        this.stopTimer()
      }
    },
    
    nextLevel() {
      this.won = false
      this.currentLevel++
      this.moveCount = 0
      this.currentLevelFact = this.facts[this.currentLevel]
      this.tiles = [1, 2, 3, 4, 5, 6, 7, 8, 0]
      this.shuffleTiles()
      this.startTimer()
      this.playSound('levelup')
    },
    
    completeGame() {
      this.gameCompleted = true
      this.won = true
      this.stopTimer()
      this.playSound('complete')
      this.startConfetti()
      
      // ✅ HAGARIKA BACKGROUND MUSIC IYO GAME IRANGIYE
      if (this.backgroundMusic && this.bgMusicPlaying) {
        this.backgroundMusic.pause()
        this.bgMusicPlaying = false
      }
    },
    
    toggleSound() {
      this.soundEnabled = !this.soundEnabled
      localStorage.setItem('puzzle-sound', this.soundEnabled)
      if (this.soundEnabled) this.playSound('click')
    },
    
    toggleTheme() {
      this.darkMode = !this.darkMode
      localStorage.setItem('puzzle-theme', this.darkMode ? 'dark' : 'light')
      this.playSound('click')
    },
    
    getTileStyle(tile) {
      const image = this.images[this.currentLevel]
      
      const positions = {
        1: { x: 0, y: 0 }, 2: { x: -100, y: 0 }, 3: { x: -200, y: 0 },
        4: { x: 0, y: -100 }, 5: { x: -100, y: -100 }, 6: { x: -200, y: -100 },
        7: { x: 0, y: -200 }, 8: { x: -100, y: -200 }
      }
      
      return {
        backgroundImage: `url(${image})`,
        backgroundSize: '300px 300px',
        backgroundPosition: `${positions[tile]?.x || 0}px ${positions[tile]?.y || 0}px`,
        backgroundRepeat: 'no-repeat'
      }
    }
  }
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.game-container {
  min-height: 100vh;
  transition: all 0.3s ease;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.game-container.dark-theme {
  background: linear-gradient(135deg, #1aa052 0%, #811369 100%);
  color: #eee;
}

.game-container:not(.dark-theme) {
  background: linear-gradient(135deg, #182e92 0%, #4a1c77 100%);
  color: #333;
}

.start-screen {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
}

.start-card {
  max-width: 600px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 40px;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: slideUp 0.5s ease;
}

.dark-theme .start-card {
  background: rgba(30, 30, 46, 0.95);
  color: #eee;
}

.start-card h1 {
  font-size: 2rem;
  margin-bottom: 15px;
  color: #667eea;
}

.start-options {
  display: flex;
  gap: 15px;
  justify-content: center;
  margin: 30px 0;
  flex-wrap: wrap;
}

.start-btn, .theme-btn, .sound-btn {
  padding: 12px 24px;
  border: none;
  border-radius: 25px;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.start-btn {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
}

.theme-btn {
  background: #ffd700;
  color: #333;
}

.sound-btn {
  background: #4a5568;
  color: white;
}

.start-btn:hover, .theme-btn:hover, .sound-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

/* Difficulty Section */
.difficulty-section {
  margin: 20px 0;
  padding: 15px;
  background: rgba(0, 0, 0, 0.05);
  border-radius: 15px;
}

.difficulty-section label {
  font-weight: bold;
  display: block;
  margin-bottom: 10px;
}

.difficulty-buttons {
  display: flex;
  gap: 10px;
  justify-content: center;
}

.difficulty-buttons button {
  padding: 8px 16px;
  border: none;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.2s;
}

.diff-easy { background: #2ecc71; color: white; }
.diff-medium { background: #f39c12; color: white; }
.diff-hard { background: #e74c3c; color: white; }
.difficulty-buttons button.active { transform: scale(1.05); box-shadow: 0 0 10px currentColor; }

/* High Scores */
.high-scores-section {
  margin: 20px 0;
  padding: 15px;
  background: rgba(0, 0, 0, 0.05);
  border-radius: 15px;
}

.high-scores-section h3 {
  margin-bottom: 10px;
  color: #ffd700;
}

.scores-list {
  max-height: 200px;
  overflow-y: auto;
}

.score-item {
  display: grid;
  grid-template-columns: 30px 1fr 80px 60px;
  gap: 10px;
  padding: 8px;
  border-bottom: 1px solid rgba(0, 0, 0, 0.1);
  font-size: 0.85rem;
}

.no-scores {
  text-align: center;
  padding: 20px;
  color: #999;
}

/* Game Header */
.game-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.btn-diff {
  background: #ffd700;
  color: #333;
  padding: 8px 16px;
  border: none;
  border-radius: 20px;
  cursor: pointer;
  font-weight: bold;
}

/* Correct Tile Animation */
.correct-tile {
  animation: correctFlash 0.3s ease;
}

@keyframes correctFlash {
  0%, 100% { filter: brightness(1); }
  50% { filter: brightness(1.3); box-shadow: 0 0 10px gold; }
}

/* Confetti Canvas */
.confetti-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1001;
}

.save-score {
  margin: 20px 0;
  display: flex;
  gap: 10px;
  justify-content: center;
}

.save-score input {
  padding: 10px;
  border-radius: 25px;
  border: 1px solid #ddd;
  font-size: 1rem;
}

/* Rest of your existing styles */
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  text-align: center;
}

.stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin-bottom: 20px;
}

.stat-card {
  background: rgba(0, 0, 0, 0.1);
  border-radius: 12px;
  padding: 10px;
}

.stat-label { display: block; font-size: 0.75rem; opacity: 0.8; }
.stat-value { display: block; font-size: 1.25rem; font-weight: bold; }

@media (min-width: 768px) {
  .stat-value { font-size: 1.5rem; }
}

.progress-section { margin-bottom: 20px; }
.progress-label { display: flex; justify-content: space-between; margin-bottom: 8px; font-size: 0.85rem; }
.progress-bar { height: 10px; background: rgba(0, 0, 0, 0.2); border-radius: 10px; overflow: hidden; }
.progress-fill { height: 100%; background: linear-gradient(90deg, #667eea, #764ba2); border-radius: 10px; transition: width 0.3s ease; }

.board-wrapper { display: flex; justify-content: center; margin: 20px 0; }
.board { width: 300px; height: 300px; display: grid; grid-template-columns: repeat(3, 100px); grid-template-rows: repeat(3, 100px); box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2); border-radius: 10px; overflow: hidden; }

.tile { width: 100%; height: 100%; border: 1px solid rgba(255, 255, 255, 0.2); overflow: hidden; cursor: pointer; transition: transform 0.05s linear; }
.tile:active { transform: scale(0.98); }
.move-animation { animation: tileMove 0.2s ease; }

@keyframes tileMove {
  0% { transform: scale(1); }
  50% { transform: scale(0.95); }
  100% { transform: scale(1); }
}

.piece { width: 100%; height: 100%; background-size: 300px 300px; background-repeat: no-repeat; position: relative; }
.empty { background: rgba(0, 0, 0, 0.1); }
.number { position: absolute; top: 5px; left: 5px; background: rgba(0, 0, 0, 0.7); color: white; padding: 2px 6px; border-radius: 4px; font-size: 10px; font-weight: bold; }

.buttons { display: flex; gap: 10px; justify-content: center; margin: 20px 0; flex-wrap: wrap; }
.audio-buttons { display: flex; gap: 12px; justify-content: center; margin: 15px 0; flex-wrap: wrap; }

.audio-btn { padding: 10px 20px; font-size: 0.9rem; border-radius: 25px; transition: all 0.2s ease; cursor: pointer; border: none; font-weight: bold; }
.audio-btn-1 { background: linear-gradient(135deg, #e74c3c, #c0392b); color: white; }
.audio-btn-2 { background: linear-gradient(135deg, #2ecc71, #27ae60); color: white; }
.audio-btn-3 { background: linear-gradient(135deg, #3498db, #2980b9); color: white; }
.audio-btn:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2); }

.btn { padding: 12px 24px; border: none; border-radius: 25px; font-size: 1rem; cursor: pointer; transition: all 0.2s; }
.btn-primary { background: linear-gradient(135deg, #667eea, #764ba2); color: white; }
.btn-secondary { background: #ffd700; color: #333; padding: 12px 18px; }
.btn-success { background: linear-gradient(135deg, #11998e, #38ef7d); color: white; }
.btn:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2); }

.history-card { display: flex; align-items: center; gap: 15px; background: rgba(0, 0, 0, 0.1); border-radius: 15px; padding: 15px; margin: 20px 0; text-align: left; }
.history-icon { font-size: 2rem; }
.history-content h3 { font-size: 1rem; margin-bottom: 5px; color: #ffd700; }
.history-content p { font-size: 0.85rem; line-height: 1.4; }

.modal-overlay { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0, 0, 0, 0.8); display: flex; justify-content: center; align-items: center; z-index: 1000; padding: 20px; }
.trophy-screen { background: white; border-radius: 30px; padding: 30px; max-width: 500px; width: 100%; text-align: center; animation: popIn 0.4s ease; }
.dark-theme .trophy-screen { background: #2d2d44; color: white; }
.trophy-icon { font-size: 4rem; animation: bounce 0.5s ease; }

.fun-fact { margin: 20px 0; padding: 15px; background: linear-gradient(135deg, #667eea20, #764ba220); border-radius: 15px; }
.fun-fact h3 { color: #667eea; margin-bottom: 10px; }

.completion-screen { margin-top: 20px; padding-top: 20px; border-top: 2px solid #ffd700; position: relative; }
.completion-screen h2 { color: #ffd700; margin-bottom: 15px; }

@keyframes slideUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}
@keyframes popIn {
  from { opacity: 0; transform: scale(0.8); }
  to { opacity: 1; transform: scale(1); }
}
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}

@media (max-width: 768px) {
  .container { padding: 15px; }
  .stats { gap: 8px; }
  .stat-card { padding: 8px; }
  .btn { padding: 10px 20px; font-size: 0.9rem; }
  .audio-btn { padding: 8px 16px; font-size: 0.8rem; }
}

@media (max-width: 480px) {
  .board { width: 270px; height: 270px; grid-template-columns: repeat(3, 90px); grid-template-rows: repeat(3, 90px); }
  .tile { width: 90px; height: 90px; }
  .stats { grid-template-columns: repeat(2, 1fr); }
  .audio-btn { padding: 6px 12px; font-size: 0.7rem; }
}
</style>