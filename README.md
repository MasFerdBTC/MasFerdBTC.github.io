# MASFERDBITCOIN // GENESIS ARCHIVE (V.1)

> "Don't trust. Verify."

Antarmuka arsip statis independen untuk literasi Bitcoin. Tanpa server. Tanpa pelacak. Hanya kode murni, sinyal, dan catatan sejarah.

---

## 01 // STRUKTUR V.1

- **Single-file** (`index.html`) — HTML, CSS, dan JavaScript berdiri sendiri.
- **04 Modul Ekosistem** — Bitcoin Hub, Bitcoin Terminal, Simulasi Lab, dan Bitcoin Blog.
- **47 Arsip Satoshi Nakamoto** — dapat difilter per kategori dan disalin langsung.
- **Matrix Rain & Starfield** — latar `<canvas>` ringan dengan font normal (400), tajam, dan cerah.
- **8 Tema Global** — bawaan `GREEN MATRIX` (`#00ff88`), tersimpan lokal di browser.
- **Genesis Core & Sinyal Tersembunyi** — modal Blok 0, uptime jaringan sejak 03 Jan 2009, dan Konami Code.
- **Command Console (`Ctrl + K`)** — navigasi, tema, status sistem, dan tautan 4 modul aktif.
- **Shortcut (di bagian bawah halaman):** `← →` navigasi | `C` salin | `G` genesis | `Ctrl + K` console | `Esc` tutup.

---

## 02 // VERIFIKASI KEAMANAN & KEPATUHAN

Tidak ada kode berbahaya, tersembunyi, atau melanggar di dalam proyek ini.

- **Tanpa backend / API eksternal** — tidak ada pengiriman data pengguna ke server mana pun.
- **Tanpa cookie pelacak atau analitik** — hanya `localStorage` lokal (`mfb_theme_v4` & `mfb_volume_v4`) untuk menyimpan tema dan volume.
- **Tanpa cryptojacking / mining** — murni UI edukasi dan arsip statis.
- **Audio bebas hak cipta** — `GENESIS SYMPHONY` **tidak memuat file MP3/WAV dari luar**. Seluruh melodi, bass, arpeggio, pad, dan perkusi disintesis secara real-time di browser menggunakan **Web Audio API** bawaan.
- **Kontrol penuh pengguna** — tidak memaksa melewati kebijakan browser; audio baru terbuka penuh setelah interaksi pengguna dan bisa dimatikan kapan saja.

---

## 03 // KODE AUDIO (WEB AUDIO API — V.1)

Berikut kode lengkap mesin audio `GENESIS SYMPHONY` yang digunakan pada `v.1`:

```javascript
/* AUDIO ENGINE — SINGLE 128-STEP INSTRUMENTAL SYMPHONY */
let audioCtx=null,masterGain=null,analyser=null,vizData=null,vizFrame=null,noiseBuffer=null,musicTimer=null,musicStep=0;
let volumeLevel=1.0;

const volumeSlider=$("volume"),volumeValue=$("volumeValue");
const soundButton=$("sound"),audioStatus=$("audioStatus");

// 128-step (16-bar) structured 4-movement instrumental composition in A minor / C major
const SYMPHONY={
  name:"GENESIS SYMPHONY",
  tempo:175, // ~85.7 BPM 16th-note pulse for sweeping, cinematic feel
  steps:128,
  melody:[
    // MOVEMENT I: AWAKENING (Bars 1-4: Am - F - C - G)
    329.63,0,392.00,0, 440.00,0,523.25,493.88,
    392.00,0,349.23,0, 329.63,0,293.66,0,
    261.63,0,329.63,0, 392.00,0,440.00,392.00,
    329.63,0,293.66,0, 246.94,0,293.66,0,

    // MOVEMENT II: ASCENSION (Bars 5-8: F - G - Em - Am)
    349.23,0,440.00,523.25, 587.33,0,523.25,440.00,
    392.00,0,493.88,587.33, 659.25,0,587.33,523.25,
    493.88,0,587.33,659.25, 783.99,0,659.25,587.33,
    523.25,0,440.00,493.88, 523.25,0,0,0,

    // MOVEMENT III: SOVEREIGNTY (Bars 9-12: Dm - G - C - F -> E)
    587.33,0,659.25,0, 783.99,659.25,587.33,523.25,
    659.25,0,783.99,0, 880.00,783.99,659.25,587.33,
    783.99,0,659.25,587.33, 523.25,0,659.25,0,
    698.46,0,659.25,587.33, 523.25,493.88,440.00,0,

    // MOVEMENT IV: ETERNAL RESOLUTION (Bars 13-16: F - C - Dm - Am)
    523.25,0,440.00,0, 392.00,0,349.23,0,
    329.63,0,392.00,0, 440.00,392.00,329.63,0,
    293.66,0,349.23,440.00, 392.00,0,329.63,293.66,
    220.00,0,261.63,329.63, 440.00,0,0,0
  ],
  arp:[
    // Flowing harp/piano arpeggio pattern synced per 8-step bar
    220.00,261.63,329.63,440.00, 329.63,261.63,329.63,440.00,
    174.61,220.00,261.63,349.23, 261.63,220.00,261.63,349.23,
    130.81,196.00,261.63,329.63, 261.63,196.00,261.63,329.63,
    196.00,246.94,293.66,392.00, 293.66,246.94,293.66,392.00,

    174.61,220.00,349.23,440.00, 349.23,220.00,349.23,440.00,
    196.00,246.94,392.00,493.88, 392.00,246.94,392.00,493.88,
    164.81,196.00,246.94,329.63, 246.94,196.00,246.94,329.63,
    220.00,261.63,329.63,523.25, 329.63,261.63,329.63,440.00,

    146.83,220.00,293.66,349.23, 293.66,220.00,293.66,440.00,
    196.00,246.94,293.66,392.00, 293.66,246.94,392.00,493.88,
    130.81,196.00,261.63,329.63, 261.63,196.00,329.63,392.00,
    174.61,220.00,261.63,349.23, 164.81,246.94,329.63,493.88,

    174.61,220.00,261.63,349.23, 261.63,220.00,261.63,349.23,
    130.81,196.00,261.63,329.63, 261.63,196.00,261.63,329.63,
    146.83,220.00,293.66,349.23, 196.00,246.94,293.66,392.00,
    220.00,261.63,329.63,440.00, 329.63,261.63,220.00,0
  ],
  bass:[
    // Deep, steady cello/sub foundation
    110.00,0,0,0, 110.00,0,0,0,  87.31,0,0,0,  87.31,0,0,0,
     65.41,0,0,0,  65.41,0,0,0,  98.00,0,0,0,  98.00,0,0,0,

     87.31,0,0,87.31, 98.00,0,0,0,  98.00,0,0,98.00, 110.00,0,0,0,
     82.41,0,0,82.41, 82.41,0,0,0, 110.00,0,98.00,0,  82.41,0,0,0,

     73.42,0,73.42,0,  87.31,0,98.00,0,  98.00,0,98.00,0, 123.47,0,98.00,0,
     65.41,0,65.41,0,  82.41,0,98.00,0,  87.31,0,87.31,0,  82.41,0,82.41,0,

     87.31,0,0,0,  87.31,0,0,0,  65.41,0,0,0,  65.41,0,0,0,
     73.42,0,0,0,  98.00,0,0,0, 110.00,0,0,0,  55.00,0,0,0
  ],
  chords:[
    [220.00,261.63,329.63,440.00],[174.61,220.00,261.63,349.23],
    [130.81,196.00,261.63,329.63],[196.00,246.94,293.66,392.00],
    [174.61,220.00,261.63,440.00],[196.00,246.94,392.00,493.88],
    [164.81,196.00,246.94,329.63],[220.00,261.63,329.63,523.25],
    [146.83,220.00,293.66,349.23],[196.00,246.94,293.66,392.00],
    [130.81,196.00,261.63,329.63],[174.61,220.00,261.63,349.23],
    [174.61,220.00,261.63,349.23],[130.81,196.00,261.63,329.63],
    [146.83,220.00,293.66,392.00],[220.00,261.63,329.63,440.00]
  ],
  kick:[1,0,0,0, 0,0,1,0, 1,0,0,0, 0,0,0,0],
  snare:[0,0,0,0, 1,0,0,0, 0,0,0,0, 1,0,0,0],
  hat:[1,0,1,0, 1,0,1,1, 1,0,1,0, 1,0,1,0],
  leadVol:.25,
  arpVol:.13,
  bassVol:.34,
  padVol:.11,
  drumVol:.32
};

function updateAudioStatus(message){
  audioStatus.innerHTML="AUDIO: <strong>"+message+"</strong>";
}

function initAudio(){
  if(audioCtx)return;
  const AudioContextClass=window.AudioContext||window.webkitAudioContext;
  if(!AudioContextClass)throw new Error("Web Audio API unavailable");

  audioCtx=new AudioContextClass();

  const compressor=audioCtx.createDynamicsCompressor();
  compressor.threshold.value=-16;
  compressor.knee.value=18;
  compressor.ratio.value=8;
  compressor.attack.value=.004;
  compressor.release.value=.16;

  masterGain=audioCtx.createGain();
  masterGain.gain.value=volumeLevel*2.4;

  analyser=audioCtx.createAnalyser();
  analyser.fftSize=64;
  analyser.smoothingTimeConstant=0.78;
  vizData=new Uint8Array(analyser.frequencyBinCount);

  masterGain.connect(compressor);
  compressor.connect(analyser);
  analyser.connect(audioCtx.destination);

  const bufferSize=audioCtx.sampleRate*0.35;
  noiseBuffer=audioCtx.createBuffer(1,bufferSize,audioCtx.sampleRate);
  const output=noiseBuffer.getChannelData(0);
  for(let i=0;i<bufferSize;i++)output[i]=Math.random()*2-1;
}

function setVolume(value){
  volumeLevel=Number(value)/100;
  volumeValue.textContent=value+"%";
  try{localStorage.setItem("mfb_volume_v4",String(value))}catch(e){}
  if(masterGain&&audioCtx){
    masterGain.gain.setTargetAtTime(volumeLevel*2.4,audioCtx.currentTime,.05);
  }
}

volumeSlider.addEventListener("input",event=>setVolume(event.target.value));

function playNote(frequency,duration=.25,type="sawtooth",level=.14,cutoff=2400,q=1.2){
  if(!audioOn||!audioCtx||!masterGain||!frequency)return;
  const now=audioCtx.currentTime;
  const osc=audioCtx.createOscillator();
  const filter=audioCtx.createBiquadFilter();
  const env=audioCtx.createGain();

  osc.type=type;
  osc.frequency.setValueAtTime(frequency,now);
  filter.type="lowpass";
  filter.frequency.setValueAtTime(cutoff,now);
  filter.frequency.exponentialRampToValueAtTime(Math.max(220,cutoff*0.45),now+duration);
  filter.Q.value=q;

  env.gain.setValueAtTime(.0001,now);
  env.gain.exponentialRampToValueAtTime(Math.max(level,.001),now+.014);
  env.gain.exponentialRampToValueAtTime(.0001,now+duration);

  osc.connect(filter);
  filter.connect(env);
  env.connect(masterGain);
  osc.start(now);
  osc.stop(now+duration+.04);
}

function playKick(vol=.42){
  if(!audioOn||!audioCtx||!masterGain)return;
  const now=audioCtx.currentTime;
  const osc=audioCtx.createOscillator();
  const env=audioCtx.createGain();
  osc.type="sine";
  osc.frequency.setValueAtTime(140,now);
  osc.frequency.exponentialRampToValueAtTime(42,now+.12);
  env.gain.setValueAtTime(vol,now);
  env.gain.exponentialRampToValueAtTime(.001,now+.24);
  osc.connect(env);
  env.connect(masterGain);
  osc.start(now);
  osc.stop(now+.26);
}

function playSnare(vol=.28){
  if(!audioOn||!audioCtx||!masterGain||!noiseBuffer)return;
  const now=audioCtx.currentTime;
  const src=audioCtx.createBufferSource();
  src.buffer=noiseBuffer;
  const filter=audioCtx.createBiquadFilter();
  filter.type="bandpass";
  filter.frequency.setValueAtTime(1800,now);
  const env=audioCtx.createGain();
  env.gain.setValueAtTime(vol,now);
  env.gain.exponentialRampToValueAtTime(.001,now+.13);
  src.connect(filter);
  filter.connect(env);
  env.connect(masterGain);
  src.start(now);
  src.stop(now+.15);
}

function playHat(vol=.14){
  if(!audioOn||!audioCtx||!masterGain||!noiseBuffer)return;
  const now=audioCtx.currentTime;
  const src=audioCtx.createBufferSource();
  src.buffer=noiseBuffer;
  const filter=audioCtx.createBiquadFilter();
  filter.type="highpass";
  filter.frequency.setValueAtTime(6800,now);
  const env=audioCtx.createGain();
  env.gain.setValueAtTime(vol,now);
  env.gain.exponentialRampToValueAtTime(.001,now+.045);
  src.connect(filter);
  filter.connect(env);
  env.connect(masterGain);
  src.start(now);
  src.stop(now+.06);
}

function playPiano(freq,dur,vol){
  if(!audioOn||!audioCtx||!masterGain||!freq)return;
  playNote(freq,dur*1.75,"triangle",vol,3000,0.85);
  playNote(freq*2,dur*0.95,"sine",vol*0.26,3800,0.6);
}

function playStringPad(chord,dur,vol){
  if(!audioOn||!audioCtx||!masterGain)return;
  chord.forEach((f,idx)=>{
    const detune=idx%2===0?1.003:0.997;
    playNote(f*detune,dur,"sawtooth",vol*0.38,1100,0.7);
    playNote(f,dur*1.12,"triangle",vol*0.52,1350,0.6);
  });
}

function updateViz(){
  if(!audioOn||!analyser||document.hidden){vizFrame=null;return}
  analyser.getByteFrequencyData(vizData);
  const bars=document.querySelectorAll("#vizBars .viz-bar");
  for(let i=0;i<bars.length;i++){
    const v=vizData[i%vizData.length]/255;
    bars[i].style.height=Math.max(4,Math.round(v*22))+"px";
  }
  vizFrame=requestAnimationFrame(updateViz);
}

function resetViz(){
  if(vizFrame)cancelAnimationFrame(vizFrame);
  vizFrame=null;
  document.querySelectorAll("#vizBars .viz-bar").forEach(b=>b.style.height="4px");
}

function musicTick(){
  if(!audioOn||!audioCtx)return;
  const s=musicStep%SYMPHONY.steps;
  const bar=Math.floor(s/8);
  const beat=s%16;
  const dur=(SYMPHONY.tempo/1000)*1.35;

  // Dynamic intensity across the 4 movements
  const isIntro=s<32;
  const isAscend=s>=32&&s<64;
  const isClimax=s>=64&&s<96;
  const intensity=isIntro?0.48:(isAscend?0.78:(isClimax?1.0:0.55));

  // 1. Main expressive melody (piano + soaring octave cello/lead in climax)
  const lead=SYMPHONY.melody[s];
  if(lead){
    playPiano(lead,dur*1.45,SYMPHONY.leadVol*(isClimax?1.08:1.0));
    if(isClimax)playNote(lead*0.5,dur*1.3,"sawtooth",SYMPHONY.leadVol*0.42,1850,1.1);
  }

  // 2. Shimmering harp arpeggio layer
  const arp=SYMPHONY.arp[s];
  if(arp)playNote(arp,dur*0.95,"sine",SYMPHONY.arpVol*(isIntro?0.85:1.0),3400,0.6);

  // 3. Warm bass foundation
  const bass=SYMPHONY.bass[s];
  if(bass)playNote(bass,dur*2.1,"triangle",SYMPHONY.bassVol,640,1.0);

  // 4. Lush evolving string pad on each bar change (every 8 steps)
  if(s%8===0){
    const chord=SYMPHONY.chords[bar%SYMPHONY.chords.length];
    playStringPad(chord,(SYMPHONY.tempo/1000)*8.6,SYMPHONY.padVol*(isClimax?1.15:1.0));
  }

  // 5. Gentle cinematic percussion entering gradually
  if(SYMPHONY.kick[beat])playKick(SYMPHONY.drumVol*intensity);
  if(SYMPHONY.snare[beat]&&s>=32&&s<112)playSnare(SYMPHONY.drumVol*0.58*intensity);
  if(SYMPHONY.hat[beat]&&s>=16)playHat(SYMPHONY.drumVol*0.28*intensity);

  musicStep++;
}

function startMusic(){
  if(!audioOn||musicTimer)return;
  musicStep=0;
  musicTick();
  musicTimer=setInterval(musicTick,SYMPHONY.tempo);
  if(!vizFrame)vizFrame=requestAnimationFrame(updateViz);
}

function stopMusic(){
  if(musicTimer){clearInterval(musicTimer);musicTimer=null}
  resetViz();
}

function systemSound(){
  if(!audioOn||!audioCtx)return;
  playNote(880,.12,"sine",.14,3200,0.8);
  setTimeout(()=>{if(audioOn)playNote(1174.66,.18,"sine",.11,3200,0.8)},95);
}

function typingTick(){
  if(!audioOn||!audioCtx)return;
  playNote(700+Math.random()*500,.035,"square",.025,2400,0.7);
}

function updateMusicButton(){
  soundButton.textContent=audioOn?"[ MUSIC: ON ]":"[ MUSIC: OFF ]";
  soundButton.setAttribute("aria-pressed",String(audioOn));
}

async function enableMusic(){
  try{
    initAudio();
    if(audioCtx.state==="suspended")await audioCtx.resume();
    if(audioCtx.state!=="running")throw new Error("Audio context not running");

    audioOn=true;
    updateMusicButton();
    setVolume(volumeSlider.value);
    startMusic();
    updateAudioStatus("PLAYING // 128-STEP INSTRUMENTAL");
    return true;
  }catch(error){
    audioOn=false;
    updateMusicButton();
    updateAudioStatus("CLICK TO PLAY");
    return false;
  }
}

async function toggleMusic(){
  if(!audioOn){
    const success=await enableMusic();
    if(success)notify("GENESIS SYMPHONY PLAYING");
    else notify("BROWSER BLOCKED AUDIO");
  }else{
    audioOn=false;
    stopMusic();
    updateMusicButton();
    updateAudioStatus("PAUSED");
    notify("MUSIC STOPPED");
  }
}

soundButton.addEventListener("click",toggleMusic);

/* AUDIO AUTOSTART */
let audioAttempted=false,audioUnlocked=false;

async function attemptAutomaticMusic(){
  if(audioAttempted)return;
  audioAttempted=true;
  const success=await enableMusic();
  if(success){
    audioUnlocked=true;
    updateAudioStatus("PLAYING // 128-STEP INSTRUMENTAL");
  }else{
    updateAudioStatus("TAP ANYWHERE TO PLAY");
  }
}

function unlockAudioOnInteraction(){
  if(audioUnlocked||audioOn)return;
  enableMusic().then(success=>{
    if(success){
      audioUnlocked=true;
      updateAudioStatus("PLAYING // 128-STEP INSTRUMENTAL");
      notify("AUDIO SYSTEM UNLOCKED");
    }
  });
}

window.addEventListener("load",()=>setTimeout(attemptAutomaticMusic,500));
["pointerdown","keydown","touchstart"].forEach(eventName=>{
  document.addEventListener(eventName,unlockAudioOnInteraction,{once:true,passive:true});
});
```

---
MasFerdBTC 20 Desember 2026.
