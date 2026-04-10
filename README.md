# fitbot-preview
Fitness app
import { useMemo, useRef, useState, useEffect } from "react";

function calcBMR({ weight, height, age, sex }) {
  const w = parseFloat(weight), h = parseFloat(height), a = parseFloat(age);
  if (sex === "male") return 10 * w + 6.25 * h - 5 * a + 5;
  return 10 * w + 6.25 * h - 5 * a - 161;
}

const activityMultipliers = {
  sedentary: 1.2,
  light: 1.375,
  moderate: 1.55,
  active: 1.725,
  veryActive: 1.9,
};

function calcTDEE(p) {
  return Math.round(calcBMR(p) * (activityMultipliers[p.activity] || 1.375));
}

function calcGoalCalories(p) {
  const t = calcTDEE(p);
  return p.goal === "lose" ? t - 500 : p.goal === "gain" ? t + 300 : t;
}

function calcMacros(cal, goal) {
  if (goal === "lose") return { protein: Math.round((cal * 0.35) / 4), carbs: Math.round((cal * 0.35) / 4), fat: Math.round((cal * 0.3) / 9) };
  if (goal === "gain") return { protein: Math.round((cal * 0.3) / 4), carbs: Math.round((cal * 0.45) / 4), fat: Math.round((cal * 0.25) / 9) };
  return { protein: Math.round((cal * 0.3) / 4), carbs: Math.round((cal * 0.4) / 4), fat: Math.round((cal * 0.3) / 9) };
}

function calcWaterGoal(weight) {
  return Math.round(parseFloat(weight) * 1.1025);
}

function bmiVal(weight, height) {
  const h = parseFloat(height) / 100;
  return (parseFloat(weight) / (h * h)).toFixed(1);
}

function bmiLabel(b) {
  return b < 18.5 ? "Underweight" : b < 25 ? "Healthy" : b < 30 ? "Overweight" : "Obese";
}

const FOOD_DB = [
  { keys: ["egg", "eggs"], unit: "item", calories: 78, protein: 6, carbs: 0.6, fat: 5 },
  { keys: ["banana"], unit: "item", calories: 105, protein: 1.3, carbs: 27, fat: 0.4 },
  { keys: ["apple"], unit: "item", calories: 95, protein: 0.5, carbs: 25, fat: 0.3 },
  { keys: ["chicken breast", "chicken"], unit: "100g", calories: 165, protein: 31, carbs: 0, fat: 3.6 },
  { keys: ["rice"], unit: "cup", calories: 205, protein: 4.3, carbs: 45, fat: 0.4 },
  { keys: ["oatmeal", "oats"], unit: "cup", calories: 154, protein: 6, carbs: 27, fat: 3 },
  { keys: ["bread"], unit: "slice", calories: 80, protein: 3, carbs: 15, fat: 1 },
  { keys: ["peanut butter"], unit: "tbsp", calories: 95, protein: 4, carbs: 3, fat: 8 },
  { keys: ["greek yogurt", "yogurt"], unit: "cup", calories: 130, protein: 23, carbs: 9, fat: 0 },
  { keys: ["protein shake", "protein powder"], unit: "serving", calories: 120, protein: 24, carbs: 3, fat: 1.5 },
  { keys: ["ground beef", "beef"], unit: "100g", calories: 250, protein: 26, carbs: 0, fat: 15 },
  { keys: ["salmon"], unit: "100g", calories: 208, protein: 20, carbs: 0, fat: 13 },
  { keys: ["potato"], unit: "item", calories: 161, protein: 4.3, carbs: 37, fat: 0.2 },
  { keys: ["broccoli"], unit: "cup", calories: 55, protein: 3.7, carbs: 11, fat: 0.6 },
  { keys: ["cheese"], unit: "slice", calories: 113, protein: 7, carbs: 1, fat: 9 },
  { keys: ["tortilla"], unit: "item", calories: 140, protein: 4, carbs: 24, fat: 4 },
  { keys: ["avocado"], unit: "half", calories: 120, protein: 1.5, carbs: 6, fat: 11 },
  { keys: ["chipotle bowl", "burrito bowl"], unit: "item", calories: 700, protein: 40, carbs: 65, fat: 28 },
  { keys: ["pizza"], unit: "slice", calories: 285, protein: 12, carbs: 36, fat: 10 },
  { keys: ["burger", "hamburger"], unit: "item", calories: 500, protein: 25, carbs: 40, fat: 28 },
  { keys: ["fries"], unit: "medium", calories: 365, protein: 4, carbs: 48, fat: 17 },
];

function parseQuantity(desc, item) {
  const s = desc.toLowerCase();
  const num = (s.match(/(\d+(\.\d+)?)/) || [])[1];
  const n = num ? parseFloat(num) : 1;
  if (["item", "slice", "tbsp", "cup", "serving", "medium"].includes(item.unit)) return n;
  if (item.unit === "half") return s.includes("whole") ? 2 : n;
  if (item.unit === "100g") {
    const g = (s.match(/(\d+(\.\d+)?)\s*g/) || [])[1];
    return g ? parseFloat(g) / 100 : 1;
  }
  return n;
}

function estimateFood(desc) {
  const s = desc.trim().toLowerCase();
  const hit = FOOD_DB.find((item) => item.keys.some((k) => s.includes(k)));
  if (!hit) {
    return { name: desc, calories: 250, protein: 12, carbs: 25, fat: 10 };
  }
  const qty = parseQuantity(s, hit);
  const r = (v) => Math.round(v * qty * 10) / 10;
  return { name: desc, calories: r(hit.calories), protein: r(hit.protein), carbs: r(hit.carbs), fat: r(hit.fat) };
}

function coachReply(input, profile, stats, macros, goalCalories, waterGoal, wlog) {
  const text = input.toLowerCase();
  const currentWeight = wlog.length ? wlog[0].val : parseFloat(profile.weight);
  const bmi = bmiVal(currentWeight, profile.height);

  if (text.includes("macro")) {
    const proteinMsg = stats.protein < macros.protein * 0.8 ? "Protein is low." : stats.protein > macros.protein * 1.1 ? "Protein is high." : "Protein is on track.";
    const carbMsg = stats.carbs < macros.carbs * 0.8 ? "Carbs are low." : stats.carbs > macros.carbs * 1.1 ? "Carbs are high." : "Carbs look good.";
    const fatMsg = stats.fat < macros.fat * 0.8 ? "Fat is low." : stats.fat > macros.fat * 1.1 ? "Fat is high." : "Fat looks balanced.";
    return `${proteinMsg} ${carbMsg} ${fatMsg} You're at ${stats.protein}/${macros.protein}g protein, ${stats.carbs}/${macros.carbs}g carbs, and ${stats.fat}/${macros.fat}g fat.`;
  }

  if (text.includes("eat next") || text.includes("what should i eat")) {
    if (stats.protein < macros.protein - 25) return "Go with a high-protein meal next: chicken and rice, Greek yogurt with fruit, or eggs and toast would all fit well.";
    if (profile.goal === "lose") return "Keep the next meal filling and simple: lean protein, potatoes or rice, and veggies is your best move.";
    if (profile.goal === "gain") return "You can push carbs a bit more here. A burrito bowl, chicken and rice, or oats with protein would be solid.";
    return "A balanced next meal would be protein first, moderate carbs, and something with volume like fruit or vegetables.";
  }

  if (text.includes("workout")) {
    if (profile.goal === "lose") return "Try 25–35 minutes of cardio plus 3 rounds of squats, rows, push-ups, and RDLs for 8–12 reps. Keep the pace steady and focus on consistency.";
    if (profile.goal === "gain") return "Run a simple upper/lower split: presses, rows, shoulders, arms on one day, then squats, hinges, lunges, calves, and core on the next. Aim to add reps or weight over time.";
    return "A great general workout is a full-body day with squats, rows, presses, hinges, and core for 3 sets each, plus a short warm-up and cooldown.";
  }

  if (text.includes("weight") || text.includes("progress")) {
    if (wlog.length < 2) return "Log at least two weigh-ins for a real progress check. Morning weigh-ins under similar conditions work best.";
    const delta = wlog[0].val - wlog[wlog.length - 1].val;
    const direction = delta < 0 ? "down" : delta > 0 ? "up" : "flat";
    return `Your weight trend is ${direction} by ${Math.abs(delta).toFixed(1)} kg across your logged entries. Your current BMI is ${bmi}, so keep focusing on the weekly trend more than daily fluctuations.`;
  }

  return `Right now you're at ${stats.calories}/${goalCalories} kcal, ${stats.protein}/${macros.protein}g protein, and ${stats.water * 8}/${waterGoal} oz water. Based on your ${profile.goal} goal, your next best step is ${stats.protein < macros.protein ? "another protein-heavy meal" : "finishing the day balanced and consistent"}.`;
}

function StatCard({ label, value, sub }) {
  return (
    <div className="rounded-2xl border border-white/10 bg-white/5 p-4 shadow-sm">
      <div className="text-[10px] uppercase tracking-[0.18em] text-white/50">{label}</div>
      <div className="mt-1 text-2xl font-bold tracking-tight text-white">{value}</div>
      <div className="mt-1 text-xs text-white/50">{sub}</div>
    </div>
  );
}

function Progress({ label, value, target }) {
  const pct = Math.min(value / target, 1) * 100;
  return (
    <div className="space-y-2">
      <div className="flex items-center justify-between text-sm">
        <span className="text-white/80">{label}</span>
        <span className="text-white/50">{value} / {target}</span>
      </div>
      <div className="h-2 overflow-hidden rounded-full bg-white/10">
        <div className="h-full rounded-full bg-emerald-400" style={{ width: `${pct}%` }} />
      </div>
    </div>
  );
}

export default function FitBotFreePreview() {
  const [profile, setProfile] = useState({
    name: "Josh",
    age: 30,
    sex: "male",
    weight: 82,
    height: 178,
    activity: "moderate",
    goal: "lose",
  });
  const [tab, setTab] = useState("dashboard");
  const [foodInput, setFoodInput] = useState("");
  const [foods, setFoods] = useState([]);
  const [water, setWater] = useState(4);
  const [weightInput, setWeightInput] = useState("");
  const [weightLog, setWeightLog] = useState([]);
  const [chatInput, setChatInput] = useState("");
  const [messages, setMessages] = useState([
    { role: "assistant", content: "Hey! I’m your free FitBot preview. Ask about macros, meals, workouts, or weight progress." },
  ]);
  const bottomRef = useRef(null);

  const goalCalories = useMemo(() => calcGoalCalories(profile), [profile]);
  const macros = useMemo(() => calcMacros(goalCalories, profile.goal), [goalCalories, profile.goal]);
  const waterGoal = useMemo(() => calcWaterGoal(profile.weight), [profile.weight]);

  const stats = useMemo(() => {
    const totals = foods.reduce(
      (acc, f) => ({
        calories: acc.calories + (f.calories || 0),
        protein: acc.protein + (f.protein || 0),
        carbs: acc.carbs + (f.carbs || 0),
        fat: acc.fat + (f.fat || 0),
      }),
      { calories: 0, protein: 0, carbs: 0, fat: 0 }
    );
    return { ...totals, water };
  }, [foods, water]);

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  const addFood = () => {
    const t = foodInput.trim();
    if (!t) return;
    const estimated = estimateFood(t);
    setFoods((prev) => [{ ...estimated, id: Date.now() }, ...prev]);
    setFoodInput("");
  };

  const addWeight = () => {
    const val = parseFloat(weightInput);
    if (!val || Number.isNaN(val)) return;
    setWeightLog((prev) => [{ val, ts: Date.now() }, ...prev]);
    setWeightInput("");
  };

  const sendChat = () => {
    const t = chatInput.trim();
    if (!t) return;
    const userMsg = { role: "user", content: t };
    const reply = coachReply(t, profile, stats, macros, goalCalories, waterGoal, weightLog);
    setMessages((prev) => [...prev, userMsg, { role: "assistant", content: reply }]);
    setChatInput("");
  };

  const currentWeight = weightLog.length ? weightLog[0].val : profile.weight;

  return (
    <div className="min-h-screen bg-slate-950 text-white">
      <div className="mx-auto max-w-6xl p-4 md:p-6">
        <div className="mb-6 flex flex-col gap-4 rounded-3xl border border-white/10 bg-gradient-to-br from-emerald-500/10 via-cyan-500/10 to-slate-900 p-5 shadow-2xl shadow-cyan-950/20 md:flex-row md:items-center md:justify-between">
          <div>
            <div className="text-3xl font-bold tracking-tight">FitBot Free Preview</div>
            <div className="mt-1 text-sm text-white/60">Single-file JSX, no API key, no backend, runs directly in ChatGPT preview.</div>
          </div>
          <div className="flex gap-2">
            {[
              ["dashboard", "Dashboard"],
              ["food", "Food"],
              ["coach", "Coach"],
            ].map(([key, label]) => (
              <button
                key={key}
                onClick={() => setTab(key)}
                className={`rounded-2xl px-4 py-2 text-sm font-medium transition ${tab === key ? "bg-emerald-400 text-slate-950" : "bg-white/5 text-white/70 hover:bg-white/10"}`}
              >
                {label}
              </button>
            ))}
          </div>
        </div>

        {tab === "dashboard" && (
          <div className="grid gap-4 md:grid-cols-2 xl:grid-cols-4">
            <StatCard label="Calorie Target" value={`${goalCalories} kcal`} sub={profile.goal === "lose" ? "fat-loss target" : profile.goal === "gain" ? "muscle-gain target" : "maintenance target"} />
            <StatCard label="Current BMI" value={bmiVal(currentWeight, profile.height)} sub={bmiLabel(parseFloat(bmiVal(currentWeight, profile.height)))} />
            <StatCard label="TDEE" value={`${calcTDEE(profile)} kcal`} sub="daily energy expenditure" />
            <StatCard label="Water Goal" value={`${waterGoal} oz`} sub="daily hydration target" />

            <div className="rounded-3xl border border-white/10 bg-white/5 p-5 md:col-span-2 xl:col-span-2">
              <div className="mb-4 text-xs uppercase tracking-[0.18em] text-white/50">Macro Progress</div>
              <div className="space-y-4">
                <Progress label="Protein" value={stats.protein} target={macros.protein} />
                <Progress label="Carbs" value={stats.carbs} target={macros.carbs} />
                <Progress label="Fat" value={stats.fat} target={macros.fat} />
              </div>
            </div>

            <div className="rounded-3xl border border-white/10 bg-white/5 p-5 md:col-span-2 xl:col-span-2">
              <div className="mb-4 text-xs uppercase tracking-[0.18em] text-white/50">Hydration + Weight</div>
              <div className="mb-4 grid gap-4 md:grid-cols-2">
                <div>
                  <div className="text-3xl font-bold">{stats.water * 8} oz</div>
                  <div className="text-sm text-white/50">of {waterGoal} oz target</div>
                  <div className="mt-3 flex gap-2">
                    <button onClick={() => setWater((w) => Math.max(0, w - 1))} className="rounded-xl bg-white/10 px-3 py-2 text-sm hover:bg-white/15">-8 oz</button>
                    <button onClick={() => setWater((w) => w + 1)} className="rounded-xl bg-emerald-400 px-3 py-2 text-sm font-medium text-slate-950">+8 oz</button>
                  </div>
                </div>
                <div>
                  <div className="text-3xl font-bold">{currentWeight} kg</div>
                  <div className="text-sm text-white/50">current logged weight</div>
                  <div className="mt-3 flex gap-2">
                    <input
                      value={weightInput}
                      onChange={(e) => setWeightInput(e.target.value)}
                      placeholder="Log weight"
                      className="w-full rounded-xl border border-white/10 bg-slate-900 px-3 py-2 text-sm outline-none ring-0 placeholder:text-white/30"
                    />
                    <button onClick={addWeight} className="rounded-xl bg-cyan-400 px-3 py-2 text-sm font-medium text-slate-950">Add</button>
                  </div>
                </div>
              </div>
              {weightLog.length > 0 && (
                <div className="space-y-2">
                  {weightLog.slice(0, 5).map((entry) => (
                    <div key={entry.ts} className="flex items-center justify-between rounded-2xl bg-slate-900/70 px-3 py-2 text-sm">
                      <span>{entry.val} kg</span>
                      <span className="text-white/40">{new Date(entry.ts).toLocaleDateString()}</span>
                    </div>
                  ))}
                </div>
              )}
            </div>
          </div>
        )}

        {tab === "food" && (
          <div className="grid gap-4 xl:grid-cols-[1.2fr_0.8fr]">
            <div className="rounded-3xl border border-white/10 bg-white/5 p-5">
              <div className="mb-4 text-xs uppercase tracking-[0.18em] text-white/50">Food Logger</div>
              <div className="mb-4 flex gap-2">
                <input
                  value={foodInput}
                  onChange={(e) => setFoodInput(e.target.value)}
                  onKeyDown={(e) => e.key === "Enter" && addFood()}
                  placeholder='Try "2 eggs", "banana", or "150g chicken breast"'
                  className="w-full rounded-2xl border border-white/10 bg-slate-900 px-4 py-3 text-sm outline-none placeholder:text-white/30"
                />
                <button onClick={addFood} className="rounded-2xl bg-emerald-400 px-4 py-3 text-sm font-semibold text-slate-950">Add</button>
              </div>
              <div className="space-y-2">
                {foods.length === 0 ? (
                  <div className="rounded-2xl bg-slate-900/70 p-4 text-sm text-white/50">No food logged yet.</div>
                ) : (
                  foods.map((f) => (
                    <div key={f.id} className="flex items-center justify-between rounded-2xl bg-slate-900/70 p-4">
                      <div>
                        <div className="font-medium">{f.name}</div>
                        <div className="text-xs text-white/50">P {f.protein}g · C {f.carbs}g · F {f.fat}g</div>
                      </div>
                      <div className="text-sm font-semibold text-emerald-300">{f.calories} kcal</div>
                    </div>
                  ))
                )}
              </div>
            </div>

            <div className="rounded-3xl border border-white/10 bg-white/5 p-5">
              <div className="mb-4 text-xs uppercase tracking-[0.18em] text-white/50">Daily Totals</div>
              <div className="space-y-4">
                <StatCard label="Calories" value={`${stats.calories}`} sub={`of ${goalCalories} target`} />
                <StatCard label="Protein" value={`${stats.protein}g`} sub={`of ${macros.protein}g target`} />
                <StatCard label="Carbs" value={`${stats.carbs}g`} sub={`of ${macros.carbs}g target`} />
                <StatCard label="Fat" value={`${stats.fat}g`} sub={`of ${macros.fat}g target`} />
              </div>
            </div>
          </div>
        )}

        {tab === "coach" && (
          <div className="rounded-3xl border border-white/10 bg-white/5 p-5">
            <div className="mb-4 text-xs uppercase tracking-[0.18em] text-white/50">Free Coach</div>
            <div className="mb-4 flex flex-wrap gap-2">
              {[
                "Am I hitting my macros?",
                "What should I eat next?",
                "Give me a workout plan",
                "Review my weight progress",
              ].map((q) => (
                <button key={q} onClick={() => setChatInput(q)} className="rounded-full bg-white/8 px-3 py-2 text-xs text-white/70 hover:bg-white/12">
                  {q}
                </button>
              ))}
            </div>
            <div className="mb-4 max-h-[420px] space-y-3 overflow-auto rounded-3xl bg-slate-900/60 p-4">
              {messages.map((m, i) => (
                <div key={i} className={`max-w-[85%] rounded-2xl px-4 py-3 text-sm leading-6 ${m.role === "assistant" ? "bg-white/8 text-white" : "ml-auto bg-emerald-400 text-slate-950"}`}>
                  {m.content}
                </div>
              ))}
              <div ref={bottomRef} />
            </div>
            <div className="flex gap-2">
              <textarea
                value={chatInput}
                onChange={(e) => setChatInput(e.target.value)}
                onKeyDown={(e) => {
                  if (e.key === "Enter" && !e.shiftKey) {
                    e.preventDefault();
                    sendChat();
                  }
                }}
                rows={2}
                placeholder="Ask about meals, macros, workouts, or progress"
                className="w-full rounded-2xl border border-white/10 bg-slate-900 px-4 py-3 text-sm outline-none placeholder:text-white/30"
              />
              <button onClick={sendChat} className="rounded-2xl bg-cyan-400 px-4 py-3 text-sm font-semibold text-slate-950">Send</button>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
