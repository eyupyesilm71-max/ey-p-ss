# ey-p-ss
sterlinn
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Marvel vs DC — Kozmik Işın Çarpışması Simülatörü (Evrensel Web Uygulaması)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <style>body { background-color: #090d16; color: #f8fafc; margin: 0; font-family: system-ui, -apple-system, sans-serif; }</style>
</head>
<body>
  <div id="root"></div>
  <script type="text/babel">
    const { useState, useEffect, useRef } = React;
    // 1. DÜZENLEME ALANI: Karakterlerin MW güçlerini, ulti sürelerini veya isimlerini buradan istediğiniz zaman değiştirebilirsiniz!
    const DC_ROSTER = [
  {
    "id": "dc-1",
    "universe": "DC",
    "rank": 1,
    "name": "The Presence (True Form)",
    "powerMW": 10000,
    "primaryColor": "#FDE68A",
    "secondaryColor": "#F59E0B",
    "coreColor": "#FFFBEB",
    "ultName": "MUTLAK YARADAN YARATILIŞ KELAMI!",
    "ultCooldown": 7.4,
    "ultDuration": 3,
    "ultMultiplier": 3.55,
    "archetype": "creator"
  },
  {
    "id": "dc-2",
    "universe": "DC",
    "rank": 2,
    "name": "The Great Darkness (True Form)",
    "powerMW": 9990,
    "primaryColor": "#7C3AED",
    "secondaryColor": "#1E1B4B",
    "coreColor": "#DDD6FE",
    "ultName": "İLKEL HİÇLİK VE KARANLIK YUTUŞU!",
    "ultCooldown": 7.2,
    "ultDuration": 3,
    "ultMultiplier": 3.6,
    "archetype": "abyss"
  },
  {
    "id": "dc-3",
    "universe": "DC",
    "rank": 3,
    "name": "Elaine Belloc (God Form)",
    "powerMW": 9980,
    "primaryColor": "#FCD34D",
    "secondaryColor": "#38BDF8",
    "coreColor": "#FEF9C3",
    "ultName": "YARATILIŞ TAHTI MUTLAK IŞIĞI!",
    "ultCooldown": 7.1,
    "ultDuration": 2.9,
    "ultMultiplier": 3.52,
    "archetype": "angel"
  },
  {
    "id": "dc-4",
    "universe": "DC",
    "rank": 4,
    "name": "Lucifer Morningstar (Full Power)",
    "powerMW": 9950,
    "primaryColor": "#F59E0B",
    "secondaryColor": "#DC2626",
    "coreColor": "#FEF08A",
    "ultName": "İRADE ALEVİ KOZMİK ŞEKİLLENDİRME!",
    "ultCooldown": 6.9,
    "ultDuration": 2.8,
    "ultMultiplier": 3.48,
    "archetype": "angel"
  },
  {
    "id": "dc-5",
    "universe": "DC",
    "rank": 5,
    "name": "Michael Demiurgos (Full Power)",
    "powerMW": 9900,
    "primaryColor": "#38BDF8",
    "secondaryColor": "#FBBF24",
    "coreColor": "#E0F2FE",
    "ultName": "DEMİURGİK DÜNÜŞ PATLAMASI!",
    "ultCooldown": 6.9,
    "ultDuration": 2.8,
    "ultMultiplier": 3.45,
    "archetype": "angel"
  },
  {
    "id": "dc-6",
    "universe": "DC",
    "rank": 6,
    "name": "The Source (True Form)",
    "powerMW": 9850,
    "primaryColor": "#34D399",
    "secondaryColor": "#059669",
    "coreColor": "#ECFDF5",
    "ultName": "KAYNAK DUVARI KOZMİK ÖZÜ!",
    "ultCooldown": 6.7,
    "ultDuration": 2.7,
    "ultMultiplier": 3.4,
    "archetype": "cosmic"
  },
  {
    "id": "dc-7",
    "universe": "DC",
    "rank": 7,
    "name": "Cosmic Armor Superman (Thought Robot)",
    "powerMW": 9800,
    "primaryColor": "#3B82F6",
    "secondaryColor": "#EF4444",
    "coreColor": "#DBEAFE",
    "ultName": "KOZMİK ZIRH HİKAYE ADAPTASYONU!",
    "ultCooldown": 6.6,
    "ultDuration": 2.7,
    "ultMultiplier": 3.42,
    "archetype": "armor"
  },
  {
    "id": "dc-8",
    "universe": "DC",
    "rank": 8,
    "name": "The Darkest Knight (Manhattan Power)",
    "powerMW": 9750,
    "primaryColor": "#22D3EE",
    "secondaryColor": "#1E1B4B",
    "coreColor": "#CFFAFE",
    "ultName": "KRİZ ENERJİSİ MANHATTAN KARANLIĞI!",
    "ultCooldown": 6.5,
    "ultDuration": 2.6,
    "ultMultiplier": 3.36,
    "archetype": "abyss"
  },
  {
    "id": "dc-9",
    "universe": "DC",
    "rank": 9,
    "name": "Perpetua (Full Power)",
    "powerMW": 9700,
    "primaryColor": "#A855F7",
    "secondaryColor": "#EC4899",
    "coreColor": "#F3E8FF",
    "ultName": "ÇOKLU EVREN YARATIM DARBESİ!",
    "ultCooldown": 6.5,
    "ultDuration": 2.6,
    "ultMultiplier": 3.32,
    "archetype": "cosmic"
  },
  {
    "id": "dc-10",
    "universe": "DC",
    "rank": 10,
    "name": "Mandrakk (Dark Monitor)",
    "powerMW": 9650,
    "primaryColor": "#EF4444",
    "secondaryColor": "#7F1D1D",
    "coreColor": "#FEE2E2",
    "ultName": "HİKAYE VAMPİRİ KOZMİK TÜKETİM!",
    "ultCooldown": 6.4,
    "ultDuration": 2.5,
    "ultMultiplier": 3.28,
    "archetype": "demon"
  },
  {
    "id": "dc-11",
    "universe": "DC",
    "rank": 11,
    "name": "The Spectre (Full Power)",
    "powerMW": 9500,
    "primaryColor": "#10B981",
    "secondaryColor": "#064E3B",
    "coreColor": "#D1FAE5",
    "ultName": "TANRININ İNTİKAM ATEŞİ GAZABI!",
    "ultCooldown": 6.3,
    "ultDuration": 2.5,
    "ultMultiplier": 3.24,
    "archetype": "sorcerer"
  },
  {
    "id": "dc-12",
    "universe": "DC",
    "rank": 12,
    "name": "Anti-Monitor (Anti-Matter Form)",
    "powerMW": 9400,
    "primaryColor": "#F97316",
    "secondaryColor": "#1E293B",
    "coreColor": "#FFEDD5",
    "ultName": "ANTİ-MADDE EVREN YIKIM DALGASI!",
    "ultCooldown": 6.2,
    "ultDuration": 2.5,
    "ultMultiplier": 3.2,
    "archetype": "armor"
  },
  {
    "id": "dc-13",
    "universe": "DC",
    "rank": 13,
    "name": "World Forger (Full Power)",
    "powerMW": 9300,
    "primaryColor": "#F59E0B",
    "secondaryColor": "#4338CA",
    "coreColor": "#FEF3C7",
    "ultName": "DÜNYA ÖRSÜ KOZMİK ÇEKİÇ DARBESİ!",
    "ultCooldown": 6.1,
    "ultDuration": 2.4,
    "ultMultiplier": 3.16,
    "archetype": "armor"
  },
  {
    "id": "dc-14",
    "universe": "DC",
    "rank": 14,
    "name": "Doctor Manhattan (Full Power)",
    "powerMW": 9200,
    "primaryColor": "#06B6D4",
    "secondaryColor": "#0284C7",
    "coreColor": "#ECFEFF",
    "ultName": "KUANTUM ZAMAN ÇİZGİSİ SİLİNMESİ!",
    "ultCooldown": 6,
    "ultDuration": 2.4,
    "ultMultiplier": 3.15,
    "archetype": "quantum"
  },
  {
    "id": "dc-15",
    "universe": "DC",
    "rank": 15,
    "name": "Darkseid (True Form)",
    "powerMW": 9100,
    "primaryColor": "#DC2626",
    "secondaryColor": "#334155",
    "coreColor": "#FCA5A5",
    "ultName": "GERÇEK FORM OMEGA YAPTIRIMI!",
    "ultCooldown": 5.9,
    "ultDuration": 2.4,
    "ultMultiplier": 3.12,
    "archetype": "armor"
  },
  {
    "id": "dc-16",
    "universe": "DC",
    "rank": 16,
    "name": "Superman (Strange Visitor)",
    "powerMW": 9000,
    "primaryColor": "#60A5FA",
    "secondaryColor": "#FACC15",
    "coreColor": "#EFF6FF",
    "ultName": "ALTI BOYUTLU UZAY YARIĞI!",
    "ultCooldown": 5.8,
    "ultDuration": 2.3,
    "ultMultiplier": 3.08,
    "archetype": "god"
  },
  {
    "id": "dc-17",
    "universe": "DC",
    "rank": 17,
    "name": "Superman (King Omega)",
    "powerMW": 8950,
    "primaryColor": "#EF4444",
    "secondaryColor": "#2563EB",
    "coreColor": "#FEF2F2",
    "ultName": "KRAL OMEGA KOZMİK GÜNEŞ PATLAMASI!",
    "ultCooldown": 5.7,
    "ultDuration": 2.3,
    "ultMultiplier": 3.05,
    "archetype": "god"
  },
  {
    "id": "dc-18",
    "universe": "DC",
    "rank": 18,
    "name": "Superman (Prime One Million)",
    "powerMW": 8800,
    "primaryColor": "#FBBF24",
    "secondaryColor": "#F59E0B",
    "coreColor": "#FFFBEB",
    "ultName": "SÜPER GÜNEŞ TANRI IŞINI!",
    "ultCooldown": 5.6,
    "ultDuration": 2.3,
    "ultMultiplier": 3.02,
    "archetype": "god"
  },
  {
    "id": "dc-19",
    "universe": "DC",
    "rank": 19,
    "name": "Wally West (Mobius Chair)",
    "powerMW": 8700,
    "primaryColor": "#38BDF8",
    "secondaryColor": "#EF4444",
    "coreColor": "#E0F2FE",
    "ultName": "MOBIUS SANDALYESİ HIZ KUVVETİ!",
    "ultCooldown": 5.4,
    "ultDuration": 2.2,
    "ultMultiplier": 2.98,
    "archetype": "speedster"
  },
  {
    "id": "dc-20",
    "universe": "DC",
    "rank": 20,
    "name": "Trigon (Full Power)",
    "powerMW": 8500,
    "primaryColor": "#E11D48",
    "secondaryColor": "#7F1D1D",
    "coreColor": "#FFE4E6",
    "ultName": "ALTI GÖZ CEHENNEM BOYUT KIYAMETİ!",
    "ultCooldown": 5.4,
    "ultDuration": 2.2,
    "ultMultiplier": 2.95,
    "archetype": "demon"
  }
];
    const MARVEL_ROSTER = [
  {
    "id": "mv-1",
    "universe": "Marvel",
    "rank": 1,
    "name": "The One Above All (True Form)",
    "powerMW": 10000,
    "primaryColor": "#FDE047",
    "secondaryColor": "#F97316",
    "coreColor": "#FEFCE8",
    "ultName": "YARATILIŞ KALEMİ (PROTOLITH)!",
    "ultCooldown": 7.4,
    "ultDuration": 3,
    "ultMultiplier": 3.55,
    "archetype": "creator"
  },
  {
    "id": "mv-2",
    "universe": "Marvel",
    "rank": 2,
    "name": "Beyonder (Pre-Retcon)",
    "powerMW": 9900,
    "primaryColor": "#E2E8F0",
    "secondaryColor": "#38BDF8",
    "coreColor": "#FFFFFF",
    "ultName": "BEYOND REALM GERÇEKLİK SİLGİSİ!",
    "ultCooldown": 7.1,
    "ultDuration": 2.95,
    "ultMultiplier": 3.6,
    "archetype": "quantum"
  },
  {
    "id": "mv-3",
    "universe": "Marvel",
    "rank": 3,
    "name": "Living Tribunal (True Form)",
    "powerMW": 9700,
    "primaryColor": "#FACC15",
    "secondaryColor": "#2563EB",
    "coreColor": "#FEF9C3",
    "ultName": "ÜÇLÜ KOZMİK YARGI MÜHRÜ!",
    "ultCooldown": 7,
    "ultDuration": 2.8,
    "ultMultiplier": 3.5,
    "archetype": "cosmic"
  },
  {
    "id": "mv-4",
    "universe": "Marvel",
    "rank": 4,
    "name": "Thanos (Astral Regulator)",
    "powerMW": 9600,
    "primaryColor": "#A855F7",
    "secondaryColor": "#F59E0B",
    "coreColor": "#F3E8FF",
    "ultName": "ASTRAL REGÜLATÖR KOZMİK EMİLİM!",
    "ultCooldown": 6.8,
    "ultDuration": 2.7,
    "ultMultiplier": 3.45,
    "archetype": "armor"
  },
  {
    "id": "mv-5",
    "universe": "Marvel",
    "rank": 5,
    "name": "Thanos (Heart of the Universe)",
    "powerMW": 9500,
    "primaryColor": "#FBBF24",
    "secondaryColor": "#9333EA",
    "coreColor": "#FEF3C7",
    "ultName": "EVRENİN KALBİ MUTLAK BİRLİK!",
    "ultCooldown": 6.6,
    "ultDuration": 2.7,
    "ultMultiplier": 3.42,
    "archetype": "armor"
  },
  {
    "id": "mv-6",
    "universe": "Marvel",
    "rank": 6,
    "name": "Molecule Man (Full Power)",
    "powerMW": 9300,
    "primaryColor": "#38BDF8",
    "secondaryColor": "#6366F1",
    "coreColor": "#E0F2FE",
    "ultName": "OMNİVERSAL MOLEKÜL PARÇALAMA!",
    "ultCooldown": 6.4,
    "ultDuration": 2.6,
    "ultMultiplier": 3.38,
    "archetype": "quantum"
  },
  {
    "id": "mv-7",
    "universe": "Marvel",
    "rank": 7,
    "name": "Doctor Doom (God Emperor)",
    "powerMW": 9100,
    "primaryColor": "#E2E8F0",
    "secondaryColor": "#10B981",
    "coreColor": "#ECFDF5",
    "ultName": "BEYONDER TANRI İMPARATOR GAZABI!",
    "ultCooldown": 6.3,
    "ultDuration": 2.6,
    "ultMultiplier": 3.34,
    "archetype": "sorcerer"
  },
  {
    "id": "mv-8",
    "universe": "Marvel",
    "rank": 8,
    "name": "Franklin Richards (Adult Peak)",
    "powerMW": 8900,
    "primaryColor": "#38BDF8",
    "secondaryColor": "#2563EB",
    "coreColor": "#E0F2FE",
    "ultName": "CEP EVREN YARATILIŞ PATLAMASI!",
    "ultCooldown": 6.2,
    "ultDuration": 2.5,
    "ultMultiplier": 3.28,
    "archetype": "cosmic"
  },
  {
    "id": "mv-9",
    "universe": "Marvel",
    "rank": 9,
    "name": "Jean Grey (White Phoenix)",
    "powerMW": 8800,
    "primaryColor": "#F8FAFC",
    "secondaryColor": "#F59E0B",
    "coreColor": "#FEF3C7",
    "ultName": "BEYAZ ANKA TAÇ YENİDEN DOĞUŞ!",
    "ultCooldown": 6,
    "ultDuration": 2.5,
    "ultMultiplier": 3.25,
    "archetype": "angel"
  },
  {
    "id": "mv-10",
    "universe": "Marvel",
    "rank": 10,
    "name": "Galactus (Fully Fed)",
    "powerMW": 8400,
    "primaryColor": "#A855F7",
    "secondaryColor": "#3B82F6",
    "coreColor": "#F3E8FF",
    "ultName": "ULTIMATE NULLIFIER VAROLUŞ SİLGİSİ!",
    "ultCooldown": 5.9,
    "ultDuration": 2.4,
    "ultMultiplier": 3.22,
    "archetype": "armor"
  },
  {
    "id": "mv-11",
    "universe": "Marvel",
    "rank": 11,
    "name": "Thor (Rune King)",
    "powerMW": 8100,
    "primaryColor": "#FACC15",
    "secondaryColor": "#DC2626",
    "coreColor": "#FEF08A",
    "ultName": "RÜN KRALI KOZMİK GOD BLAST!",
    "ultCooldown": 5.8,
    "ultDuration": 2.4,
    "ultMultiplier": 3.18,
    "archetype": "god"
  },
  {
    "id": "mv-12",
    "universe": "Marvel",
    "rank": 12,
    "name": "Loki (God of Stories)",
    "powerMW": 7900,
    "primaryColor": "#10B981",
    "secondaryColor": "#FACC15",
    "coreColor": "#D1FAE5",
    "ultName": "HİKAYELER TANRISI YENİDEN YAZIM!",
    "ultCooldown": 5.7,
    "ultDuration": 2.3,
    "ultMultiplier": 3.15,
    "archetype": "sorcerer"
  },
  {
    "id": "mv-13",
    "universe": "Marvel",
    "rank": 13,
    "name": "Scarlet Witch (Life Force)",
    "powerMW": 7700,
    "primaryColor": "#F43F5E",
    "secondaryColor": "#BE123C",
    "coreColor": "#FFE4E6",
    "ultName": "YAŞAM GÜCÜ KAOS GERÇEKLİK BÜKMESİ!",
    "ultCooldown": 5.6,
    "ultDuration": 2.3,
    "ultMultiplier": 3.12,
    "archetype": "sorcerer"
  },
  {
    "id": "mv-14",
    "universe": "Marvel",
    "rank": 14,
    "name": "Thanos (Infinity Gauntlet)",
    "powerMW": 7500,
    "primaryColor": "#A855F7",
    "secondaryColor": "#FACC15",
    "coreColor": "#FEF9C3",
    "ultName": "SONSUZLUK ELDİVENİ PARMAK ŞIKLATMA!",
    "ultCooldown": 5.5,
    "ultDuration": 2.3,
    "ultMultiplier": 3.08,
    "archetype": "armor"
  },
  {
    "id": "mv-15",
    "universe": "Marvel",
    "rank": 15,
    "name": "Knull (King in Black)",
    "powerMW": 7200,
    "primaryColor": "#EF4444",
    "secondaryColor": "#0F172A",
    "coreColor": "#FEE2E2",
    "ultName": "ALL-BLACK NECROSWORD KARANLIĞI!",
    "ultCooldown": 5.4,
    "ultDuration": 2.2,
    "ultMultiplier": 3.05,
    "archetype": "abyss"
  },
  {
    "id": "mv-16",
    "universe": "Marvel",
    "rank": 16,
    "name": "Hulk (World Breaker)",
    "powerMW": 6800,
    "primaryColor": "#22C55E",
    "secondaryColor": "#15803D",
    "coreColor": "#DCFCE7",
    "ultName": "DÜNYA KIRAN SONSUZ GAMMA PATLAMASI!",
    "ultCooldown": 5.3,
    "ultDuration": 2.2,
    "ultMultiplier": 3.02,
    "archetype": "gamma"
  },
  {
    "id": "mv-17",
    "universe": "Marvel",
    "rank": 17,
    "name": "Doctor Strange (Classic Peak)",
    "powerMW": 6500,
    "primaryColor": "#F97316",
    "secondaryColor": "#2563EB",
    "coreColor": "#FFEDD5",
    "ultName": "VISHANTI VE SHUMA-GORATH MÜHRÜ!",
    "ultCooldown": 5.2,
    "ultDuration": 2.1,
    "ultMultiplier": 2.98,
    "archetype": "sorcerer"
  },
  {
    "id": "mv-18",
    "universe": "Marvel",
    "rank": 18,
    "name": "Silver Surfer (Power Cosmic)",
    "powerMW": 6200,
    "primaryColor": "#CBD5E1",
    "secondaryColor": "#38BDF8",
    "coreColor": "#F8FAFC",
    "ultName": "POWER COSMIC YILDIZ SÜPERNOVASI!",
    "ultCooldown": 5,
    "ultDuration": 2.1,
    "ultMultiplier": 2.95,
    "archetype": "quantum"
  },
  {
    "id": "mv-19",
    "universe": "Marvel",
    "rank": 19,
    "name": "Captain Marvel (Binary)",
    "powerMW": 5800,
    "primaryColor": "#FACC15",
    "secondaryColor": "#EF4444",
    "coreColor": "#FEF9C3",
    "ultName": "BEYAZ DELİK BINARY ENERJİ DALGASI!",
    "ultCooldown": 4.9,
    "ultDuration": 2,
    "ultMultiplier": 2.92,
    "archetype": "cosmic"
  },
  {
    "id": "mv-20",
    "universe": "Marvel",
    "rank": 20,
    "name": "Iron Man (Mark 85)",
    "powerMW": 4500,
    "primaryColor": "#EF4444",
    "secondaryColor": "#FACC15",
    "coreColor": "#FEF08A",
    "ultName": "SONSUZLUK TAŞLI UNIBEAM!",
    "ultCooldown": 4.7,
    "ultDuration": 2,
    "ultMultiplier": 2.9,
    "archetype": "armor"
  }
];
    const ALL_CHARACTERS = [...MARVEL_ROSTER, ...DC_ROSTER];
    const ARENAS = [
      { id: "house-of-ideas", name: "Fikirler Evi (House of Ideas)", skyTop: "#1E1B4B", skyBottom: "#312E81", floorBottom: "#0F172A" },
      { id: "overvoid", name: "Overvoid (Mutlak Boşluk)", skyTop: "#0F172A", skyBottom: "#1E293B", floorBottom: "#020617" },
      { id: "source-wall", name: "Kaynak Duvarı (Source Wall)", skyTop: "#064E3B", skyBottom: "#0F172A", floorBottom: "#020617" },
      { id: "apokolips", name: "Apokolips Ateş Çukurları", skyTop: "#450A0A", skyBottom: "#1C1917", floorBottom: "#090D16" },
      { id: "battleworld", name: "Battleworld (Savaş Dünyası)", skyTop: "#1E293B", skyBottom: "#0F172A", floorBottom: "#090D16" },
      { id: "astral-plane", name: "Astral Düzlem (Astral Plane)", skyTop: "#2E1065", skyBottom: "#1E1B4B", floorBottom: "#090D16" },
      { id: "dark-multiverse", name: "Karanlık Çoklu Evren", skyTop: "#18181B", skyBottom: "#09090B", floorBottom: "#020617" }
    ];
    function StandaloneApp() {
      const [screenMode, setScreenMode] = useState("16:9");
      const [battleMode, setBattleMode] = useState("1v1");
      const [arenaId, setArenaId] = useState("house-of-ideas");
      const [left1Id, setLeft1Id] = useState("mv-1");
      const [left2Id, setLeft2Id] = useState("mv-7");
      const [right1Id, setRight1Id] = useState("mv-2");
      const [right2Id, setRight2Id] = useState("dc-4");
      const [voiceEnabled, setVoiceEnabled] = useState(true);
      const [isPlaying, setIsPlaying] = useState(true);
      const [tick, setTick] = useState(0);
      const [winW, setWinW] = useState(typeof window !== "undefined" ? window.innerWidth : 960);
      useEffect(() => { const r = () => setWinW(window.innerWidth); window.addEventListener("resize", r); return () => window.removeEventListener("resize", r); }, []);
      const getChar = (id) => ALL_CHARACTERS.find(c => c.id === id) || ALL_CHARACTERS[0];
      const arena = ARENAS.find(a => a.id === arenaId) || ARENAS[0];
      const left1 = getChar(left1Id), left2 = getChar(left2Id), right1 = getChar(right1Id), right2 = getChar(right2Id);
      const simRef = useRef({ clashPos: 0.5, elapsed: 0, outcome: "ongoing", l1: { cd: 2.4, ult: 0, morale: 1.04, stam: 1.0 }, l2: { cd: 3.1, ult: 0, morale: 1.02, stam: 1.0 }, r1: { cd: 2.2, ult: 0, morale: 1.08, stam: 1.0 }, r2: { cd: 3.0, ult: 0, morale: 1.02, stam: 1.0 }, shoutText: "", shoutTimer: 0, phase: 0 });
      const speakTr = (ch) => { if (!voiceEnabled || !("speechSynthesis" in window)) return; try { window.speechSynthesis.cancel(); const u = new SpeechSynthesisUtterance(ch.ultName.replace(/!/g, "")); u.lang = "tr-TR"; u.rate = 1.08; window.speechSynthesis.speak(u); } catch (e) {} };
      const resetMatch = (cL1 = left1Id, cL2 = left2Id, cR1 = right1Id, cR2 = right2Id) => {
        const a = getChar(cL1), b = getChar(cR1);
        simRef.current = { clashPos: 0.5, elapsed: 0, outcome: "ongoing", l1: { cd: 2.1 + Math.random() * 0.8, ult: 0, morale: a.powerMW < b.powerMW ? 1.14 : 0.96, stam: 1.0 }, l2: { cd: 2.9, ult: 0, morale: 1.04, stam: 1.0 }, r1: { cd: 2.0 + Math.random() * 0.8, ult: 0, morale: b.powerMW < a.powerMW ? 1.14 : 0.96, stam: 1.0 }, r2: { cd: 2.8, ult: 0, morale: 1.04, stam: 1.0 }, shoutText: "", shoutTimer: 0, phase: 0 };
        setTick(t => t + 1);
      };
      const fireUlt = (slot) => {
        const s = simRef.current; if (s.outcome !== "ongoing") resetMatch();
        const ch = slot === "l1" ? left1 : slot === "l2" ? left2 : slot === "r1" ? right1 : right2;
        s[slot].ult = ch.ultDuration; s[slot].cd = ch.ultCooldown; s[slot].morale = Math.min(1.4, s[slot].morale + 0.14);
        s.shoutText = ch.name.split(" (")[0] + ": " + ch.ultName; s.shoutTimer = 2.8; speakTr(ch); setIsPlaying(true); setTick(t => t + 1);
      };
      useEffect(() => {
        if (!isPlaying) return; let last = performance.now(), raf;
        const loop = (now) => {
          const dt = Math.min((now - last) / 1000, 0.08); last = now; const s = simRef.current; s.phase += dt * 11;
          if (s.shoutTimer > 0) { s.shoutTimer = Math.max(0, s.shoutTimer - dt); if (s.shoutTimer === 0) s.shoutText = ""; }
          if (s.outcome === "ongoing") {
            s.elapsed += dt;
            const slots = battleMode === "2v2" ? [["l1", left1], ["l2", left2], ["r1", right1], ["r2", right2]] : [["l1", left1], ["r1", right1]];
            for (const [k, ch] of slots) { const st = s[k]; st.stam = Math.max(0.6, Math.min(1, st.stam - (st.ult > 0 ? -0.02 : 0.016) * dt)); if (st.ult > 0) { st.ult = Math.max(0, st.ult - dt); } else { st.cd = Math.max(0, st.cd - dt); if (st.cd === 0) { st.ult = ch.ultDuration; st.cd = ch.ultCooldown; st.morale = Math.min(1.4, st.morale + 0.12); s.shoutText = ch.name.split(" (")[0] + ": " + ch.ultName; s.shoutTimer = 2.8; speakTr(ch); } } }
            const pL = left1.powerMW * s.l1.morale * s.l1.stam * (s.l1.ult > 0 ? left1.ultMultiplier : 1) + (battleMode === "2v2" ? left2.powerMW * s.l2.morale * s.l2.stam * (s.l2.ult > 0 ? left2.ultMultiplier : 1) : 0);
            const pR = right1.powerMW * s.r1.morale * s.r1.stam * (s.r1.ult > 0 ? right1.ultMultiplier : 1) + (battleMode === "2v2" ? right2.powerMW * s.r2.morale * s.r2.stam * (s.r2.ult > 0 ? right2.ultMultiplier : 1) : 0);
            const ratio = pL / Math.max(1, pL + pR);
            s.clashPos = Math.max(0.08, Math.min(0.92, s.clashPos + ((ratio - 0.5) * 0.88 + Math.sin(s.phase) * 0.018) * dt));
            if (s.clashPos >= 0.91) s.outcome = "leftWin"; if (s.clashPos <= 0.09) s.outcome = "rightWin";
          }
          setTick(t => t + 1); raf = requestAnimationFrame(loop);
        };
        raf = requestAnimationFrame(loop); return () => cancelAnimationFrame(raf);
      }, [isPlaying, battleMode, left1Id, left2Id, right1Id, right2Id]);
      const s = simRef.current;
      const w = screenMode === "16:9" ? Math.min(winW, 1280) : Math.min(Math.max(320, winW - 24), 400);
      const h = screenMode === "16:9" ? Math.round((w * 9) / 16) : Math.round((w * 16) / 9);
      const pL = left1.powerMW * s.l1.morale * s.l1.stam * (s.l1.ult > 0 ? left1.ultMultiplier : 1) + (battleMode === "2v2" ? left2.powerMW * s.l2.morale * s.l2.stam * (s.l2.ult > 0 ? left2.ultMultiplier : 1) : 0);
      const pR = right1.powerMW * s.r1.morale * s.r1.stam * (s.r1.ult > 0 ? right1.ultMultiplier : 1) + (battleMode === "2v2" ? right2.powerMW * s.r2.morale * s.r2.stam * (s.r2.ult > 0 ? right2.ultMultiplier : 1) : 0);
      const leftPct = Math.round((pL / Math.max(1, pL + pR)) * 100); const rightPct = 100 - leftPct;
      const lx = w * 0.16, rx = w * 0.84, cy = h * 0.54; const cx = lx + (rx - lx) * s.clashPos;
      const Btn = (props) => React.createElement("button", props);
      const Sel = (props) => React.createElement("select", props);
      const Opt = (props) => React.createElement("option", props);
      return (
        <div className="min-h-screen bg-slate-950 text-slate-100 flex flex-col items-center">
          <div className="w-full max-w-6xl p-3 flex flex-wrap items-center justify-between gap-2 bg-slate-900 border-b border-slate-800">
            <div className="flex items-center gap-2">
              <Btn onClick={() => setScreenMode("16:9")} className={"px-3 py-1.5 rounded text-xs font-semibold " + (screenMode === "16:9" ? "bg-amber-400 text-slate-950" : "bg-slate-800 text-slate-200")}>16:9 Geniş Ekran (Yatay)</Btn>
              <Btn onClick={() => setScreenMode("9:16")} className={"px-3 py-1.5 rounded text-xs font-semibold " + (screenMode === "9:16" ? "bg-amber-400 text-slate-950" : "bg-slate-800 text-slate-200")}>9:16 Telefon Ekranı (Dikey)</Btn>
            </div>
            <div className="flex items-center gap-2">
              <Btn onClick={() => setBattleMode(battleMode === "1v1" ? "2v2" : "1v1")} className="px-3 py-1.5 rounded bg-slate-800 text-xs font-semibold">{battleMode === "1v1" ? "Mod: 1v1" : "Mod: 2v2"}</Btn>
              <Btn onClick={() => setIsPlaying(!isPlaying)} className="px-3 py-1.5 rounded bg-slate-800 text-xs font-semibold">{isPlaying ? "Duraklat" : "Oynat"}</Btn>
              <Btn onClick={() => resetMatch()} className="px-3 py-1.5 rounded bg-emerald-500 text-slate-950 text-xs font-bold">Yeni Çarpışma</Btn>
            </div>
          </div>
          <div className="my-2 rounded-xl overflow-hidden border border-slate-800 shadow-2xl" style={{ width: w, height: h }}>
            <svg width={w} height={h} viewBox={"0 0 " + w + " " + h}>
              <defs><linearGradient id="sky" x1="0" y1="0" x2="0" y2="1"><stop offset="0%" stopColor={arena.skyTop} /><stop offset="100%" stopColor={arena.skyBottom} /></linearGradient></defs>
              <rect width={w} height={h} fill="url(#sky)" />
              <rect y={h * 0.77} width={w} height={h * 0.23} fill={arena.floorBottom} />
              <rect x={w * 0.12} y={14} width={w * 0.76} height={32} rx={10} fill="#020617" stroke="#334155" />
              <text x={w / 2} y={28} textAnchor="middle" fill="#F8FAFC" fontSize={11} fontWeight="bold">
                {s.outcome === "leftWin" ? left1.name.split(" (")[0] + " Kazandı! (" + s.elapsed.toFixed(1) + " sn)" : s.outcome === "rightWin" ? right1.name.split(" (")[0] + " Kazandı! (" + s.elapsed.toFixed(1) + " sn)" : left1.name.split(" (")[0] + " %" + leftPct + " vs %" + rightPct + " " + right1.name.split(" (")[0]}
              </text>
              <rect x={w * 0.16} y={34} width={w * 0.68} height={6} rx={3} fill={right1.primaryColor} />
              <rect x={w * 0.16} y={34} width={w * 0.68 * (leftPct / 100)} height={6} rx={3} fill={left1.primaryColor} />
              <circle cx={lx - 14} cy={cy} r={22} fill={left1.primaryColor} />
              <text x={lx - 14} y={cy - 30} textAnchor="middle" fill="#FFF" fontSize={10} fontWeight="bold">{left1.name.split(" (")[0]}</text>
              <circle cx={rx + 14} cy={cy} r={22} fill={right1.primaryColor} />
              <text x={rx + 14} y={cy - 30} textAnchor="middle" fill="#FFF" fontSize={10} fontWeight="bold">{right1.name.split(" (")[0]}</text>
              <line x1={lx} y1={cy} x2={cx} y2={cy} stroke={left1.primaryColor} strokeWidth={s.l1.ult > 0 ? 18 : 11} strokeLinecap="round" />
              <line x1={rx} y1={cy} x2={cx} y2={cy} stroke={right1.primaryColor} strokeWidth={s.r1.ult > 0 ? 18 : 11} strokeLinecap="round" />
              <circle cx={cx} cy={cy} r={22} fill="#FFFFFF" opacity={0.9} />
              {s.shoutText && <text x={w / 2} y={h - 32} textAnchor="middle" fill="#FDE047" fontSize={12} fontWeight="bold">{s.shoutText}</text>}
            </svg>
          </div>
          <div className="w-full max-w-6xl p-4 grid grid-cols-1 md:grid-cols-2 gap-3 bg-slate-900 border-t border-slate-800">
            <Sel value={left1Id} onChange={e => { setLeft1Id(e.target.value); resetMatch(e.target.value, left2Id, right1Id, right2Id); }} className="bg-slate-800 p-2 rounded text-sm">
              {ALL_CHARACTERS.map(c => <Opt key={c.id} value={c.id}>{c.universe} #{c.rank} · {c.name} ({c.powerMW} MW)</Opt>)}
            </Sel>
            <Sel value={right1Id} onChange={e => { setRight1Id(e.target.value); resetMatch(left1Id, left2Id, e.target.value, right2Id); }} className="bg-slate-800 p-2 rounded text-sm">
              {ALL_CHARACTERS.map(c => <Opt key={c.id} value={c.id}>{c.universe} #{c.rank} · {c.name} ({c.powerMW} MW)</Opt>)}
            </Sel>
            <Btn onClick={() => fireUlt("l1")} className="p-2 rounded bg-amber-500 text-slate-950 font-bold text-xs">⚡ {left1.ultName} ({s.l1.cd.toFixed(1)} sn)</Btn>
            <Btn onClick={() => fireUlt("r1")} className="p-2 rounded bg-sky-400 text-slate-950 font-bold text-xs">⚡ {right1.ultName} ({s.r1.cd.toFixed(1)} sn)</Btn>
          </div>
        </div>
      );
    }
    ReactDOM.createRoot(document.getElementById("root")).render(<StandaloneApp />);
  </script>
</body>
</html>