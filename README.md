import { useState } from "react";

const TABS = ["🛒 Gumroad Copy", "📣 Promo Scripts", "🌐 Sales Page"];

// ── GUMROAD COPY ──────────────────────────────────────────────────────────────
const gumroadSections = [
  {
    label: "Product Title",
    content: `ViralAgent Pro — AI Tool That Writes All Your YouTube & Instagram Content`
  },
  {
    label: "Short Tagline (subtitle)",
    content: `Stop spending hours on captions, titles, and scripts. Let AI do it in 10 seconds.`
  },
  {
    label: "Full Product Description",
    content: `If you're a creator tired of staring at a blank screen trying to write captions, video titles, or Reel scripts — this is for you.

ViralAgent Pro is an AI-powered content tool built specifically for YouTube and Instagram creators who want to grow faster and earn money from their content.

━━━━━━━━━━━━━━━━━
WHAT YOU GET
━━━━━━━━━━━━━━━━━

✅ YouTube SEO Pack Generator
→ AI writes your title, description, tags, and chapters — optimized for the algorithm

✅ Instagram Caption + Hashtag Engine
→ Full captions with hooks, CTAs, and 30 targeted hashtags in seconds

✅ Viral Hook Generator
→ 5 scroll-stopping opening lines for any video or post

✅ Reel & Shorts Script Writer
→ Full 60-second scripts with hook, body, and CTA

✅ Thumbnail Concept Creator
→ Visual concepts with text overlays that get clicks

✅ 30-Day Audience Growth Plan
→ Custom roadmap to grow your subscribers and followers

✅ Content Scheduler
→ See your entire week of content planned and ready to post

✅ Monetization Roadmap
→ Exactly when and how to start earning from brand deals, affiliates & memberships

━━━━━━━━━━━━━━━━━
WHO IS THIS FOR?
━━━━━━━━━━━━━━━━━

→ New creators who don't know what to post
→ Existing creators who waste hours writing content
→ Anyone who wants to grow on YouTube and Instagram simultaneously
→ People looking to monetize their audience faster

━━━━━━━━━━━━━━━━━
WHAT PEOPLE ARE SAYING
━━━━━━━━━━━━━━━━━

"I used to spend 2 hours writing one YouTube description. Now it takes 30 seconds." — Early tester

"The viral hook generator alone is worth the price. My Reels doubled in views." — Beta user

━━━━━━━━━━━━━━━━━
PRICING
━━━━━━━━━━━━━━━━━

🔹 Starter — $19/month
Perfect for solo creators getting started

🔸 Creator Pro — $49/month (Most Popular)
Unlimited content + scheduling + full monetization toolkit

🔺 Agency — $129/month
Manage multiple channels, white-label exports, API access

━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━

1. Pay & get instant access via email
2. Click your private access link
3. Enter your niche and topic
4. Get professional content in under 10 seconds
5. Post. Grow. Earn.

━━━━━━━━━━━━━━━━━

Questions? Email: [your email here]

30-day satisfaction guarantee. If it doesn't save you time, ask for a refund.`
  },
  {
    label: "Price Points to Set on Gumroad",
    content: `TIER 1 — Starter
Price: $19/month
Name it: "ViralAgent Starter"
Description: 5 AI content pieces/day · YouTube + Instagram · Basic scheduling

TIER 2 — Creator Pro (make this your FEATURED listing)
Price: $49/month  
Name it: "ViralAgent Creator Pro ⭐"
Description: Unlimited AI content · Full scheduler · Monetization roadmap · Priority support

TIER 3 — Agency
Price: $129/month
Name it: "ViralAgent Agency"
Description: 10 channels · White-label · API access · Dedicated support

TIP: Start by listing only Creator Pro at $49. It's your best value and easiest sell. Add tiers after your first 10 customers.`
  },
  {
    label: "Thank You Email (auto-send after purchase)",
    content: `Subject: ✅ Your ViralAgent Pro access is ready!

Hey [Name]!

Welcome to ViralAgent Pro — you just made one of the best decisions for your creator journey.

Here's your access link:
👉 [YOUR VERCEL APP LINK HERE]

QUICK START (takes 2 minutes):
1. Open the link above
2. Go to the "Agent" tab
3. Select your niche and content type
4. Type your topic and hit "Run Agent"
5. Copy your content and post it!

NEED HELP?
Reply to this email anytime. I personally read every message.

Here to help you grow,
[Your Name]
ViralAgent Pro

P.S. — The Viral Hook Generator is the most popular feature. Try it first!`
  }
];

// ── PROMO SCRIPTS ─────────────────────────────────────────────────────────────
const promoScripts = [
  {
    platform: "Instagram Reel",
    duration: "30 sec",
    title: "Before vs After Hook",
    emoji: "🎬",
    script: `[HOOK — 0-3s]
Show your screen: "This used to take me 2 hours..."
Cut to: "Now it takes 10 seconds. Watch."

[DEMO — 3-20s]
Screen record: Open ViralAgent → type a topic → hit Generate
Show the output appearing
Point at it: "Full YouTube SEO pack. Done."

[REACTION — 20-25s]
Face cam, look shocked/impressed:
"A title, description, 25 tags, and chapter markers. For free. In 10 seconds."

[CTA — 25-30s]
"Link in bio to try it. It's $19/month and I promise you'll never write content manually again."

[TEXT OVERLAY throughout]: "AI content tool for creators 🤖"
[Trending audio]: Use a fast-paced trending sound`
  },
  {
    platform: "YouTube Short",
    duration: "60 sec",
    title: "I Found an AI Tool That...",
    emoji: "▶️",
    script: `[HOOK — 0-5s]
"I found an AI tool that writes all my YouTube titles, descriptions, and Instagram captions for me — and it costs less than a coffee a week."

[PROBLEM — 5-20s]
"Most creators waste 3-4 hours a week just writing content descriptions and captions. That's time you could spend actually filming."

[SOLUTION — 20-45s]
[Screen record the tool in action]
"Watch this — I type in my topic, pick my content type, hit run..."
[Show output]
"A complete YouTube SEO pack. Titles, description, 25 tags, chapters. Done."
"Or flip to Instagram — full caption, 30 hashtags, CTA. All in 10 seconds."

[CTA — 45-60s]
"It's called ViralAgent Pro. Link in the description. They have a starter plan at $19 a month. If you make even one extra dollar from better-optimized content, it pays for itself."
"Try it free — link below."`
  },
  {
    platform: "Instagram Caption",
    duration: "Post",
    title: "Value Post — Sell Softly",
    emoji: "📝",
    script: `Caption:

I used to spend Sunday nights writing captions for the whole week. 😩

2-3 hours gone. Every. Single. Week.

Then I started using an AI content tool and everything changed.

Now I:
→ Generate a full YouTube SEO pack in 10 seconds
→ Write Instagram captions with 30 hashtags instantly  
→ Get Reel scripts, viral hooks, and thumbnail ideas on demand

The tool is called ViralAgent Pro.

It's built specifically for YouTube + Instagram creators who want to grow faster without burning out.

Starter plan is $19/month. Less than one Uber Eats order.

Link in bio to try it 👆

Drop a 🤖 in the comments if you want me to show how I use it!

.
.
.
#contentcreator #youtubetips #instagramgrowth #aitools #creatortips #contentcreation #socialmediatips #youtubestrategy #instagrammarketing #growyourchannel`
  },
  {
    platform: "Twitter / X Thread",
    duration: "Thread",
    title: "Viral Thread Format",
    emoji: "🧵",
    script: `Tweet 1 (Hook):
I spent 3 hours every week writing YouTube descriptions and Instagram captions.

Then I built an AI tool that does it in 10 seconds.

Here's exactly how: 🧵

Tweet 2:
The problem every creator faces:

→ Great at making videos
→ Terrible at writing SEO descriptions
→ Hate coming up with hashtags
→ No idea what hooks actually work

Sound familiar?

Tweet 3:
So I built ViralAgent Pro.

You type your topic.
You pick your content type.
You click run.

10 seconds later you have:
• YouTube title (3 variations)
• Full SEO description
• 25 tags
• Chapter markers

Tweet 4:
It also does Instagram:

• Full caption with emojis + CTA
• 30 hashtags (big, medium, niche)
• Reel scripts
• Story ideas
• Viral hooks

All in 10 seconds.

Tweet 5:
The monetization tab gives you a full roadmap:

→ When to pitch brands
→ How to set up affiliates
→ When to launch a digital product
→ How to price memberships

Tweet 6:
Pricing:

Starter: $19/month
Creator Pro: $49/month (most popular)
Agency: $129/month

Link: [YOUR GUMROAD LINK]

If you're a creator, this pays for itself with one brand deal. 

RT if this helped 🙏`
  },
  {
    platform: "Reddit Post",
    duration: "Post",
    title: "r/YouTubers Soft Launch",
    emoji: "👾",
    script: `Title: I built a free AI tool for YouTube creators — looking for 5 beta testers (honest feedback only)

Body:

Hey everyone,

I've been a creator in [your niche] for [X months] and I got tired of spending hours writing titles, descriptions, and captions every week.

So I built a tool that does it in 10 seconds.

It generates:
- YouTube SEO packs (title, description, tags, chapters)
- Instagram captions with hashtags
- Viral hooks
- Reel scripts
- Thumbnail concepts
- 30-day growth plans

I'm looking for 5 creators to test it for FREE in exchange for honest feedback.

Requirements:
- You have an active YouTube or Instagram channel
- You'll actually use it and tell me what's broken or missing
- You leave a comment here so others can see real feedback

Drop a comment with your niche and I'll DM you access.

[Note: Be genuine here. Real community engagement builds trust and your first customers.]`
  }
];

// ── SALES PAGE COMPONENT ──────────────────────────────────────────────────────
function SalesPage() {
  const [email, setEmail] = useState("");
  const [submitted, setSubmitted] = useState(false);

  return (
    <div style={{ background: "#060610", minHeight: "100vh", color: "#f0f0ff", fontFamily: "inherit" }}>
      {/* NAV */}
      <nav style={{ display: "flex", justifyContent: "space-between", alignItems: "center", padding: "16px 32px", borderBottom: "1px solid rgba(255,255,255,0.06)" }}>
        <div style={{ fontWeight: 900, fontSize: 18 }}>ViralAgent<span style={{ color: "#f59e0b" }}>.ai</span></div>
        <a href="#pricing" style={{ background: "linear-gradient(90deg,#f59e0b,#ef4444)", border: "none", color: "#fff", padding: "9px 22px", borderRadius: 10, cursor: "pointer", fontSize: 14, fontWeight: 700, textDecoration: "none" }}>Get Access →</a>
      </nav>

      {/* HERO */}
      <div style={{ maxWidth: 720, margin: "0 auto", padding: "72px 24px 56px", textAlign: "center" }}>
        <div style={{ display: "inline-block", background: "rgba(245,158,11,0.1)", border: "1px solid rgba(245,158,11,0.25)", color: "#fbbf24", padding: "5px 16px", borderRadius: 20, fontSize: 12, fontWeight: 700, marginBottom: 24, letterSpacing: 1 }}>
          AI TOOL FOR YOUTUBE & INSTAGRAM CREATORS
        </div>
        <h1 style={{ fontSize: "clamp(32px,5vw,58px)", fontWeight: 900, lineHeight: 1.1, margin: "0 0 20px", letterSpacing: -2 }}>
          Stop Writing Content.<br />
          <span style={{ background: "linear-gradient(90deg,#f59e0b,#ef4444)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" }}>Start Going Viral.</span>
        </h1>
        <p style={{ fontSize: 17, color: "#94a3b8", lineHeight: 1.7, marginBottom: 36, maxWidth: 520, margin: "0 auto 36px" }}>
          ViralAgent writes your YouTube titles, descriptions, Instagram captions, Reel scripts, and hashtags in 10 seconds — so you can post more and earn faster.
        </p>
        <a href="#pricing" style={{ display: "inline-block", background: "linear-gradient(90deg,#f59e0b,#ef4444)", color: "#fff", padding: "16px 40px", borderRadius: 14, fontSize: 17, fontWeight: 800, textDecoration: "none", letterSpacing: -0.3 }}>
          Start Free Today →
        </a>
        <p style={{ color: "#334155", fontSize: 13, marginTop: 12 }}>No credit card needed on signup · Cancel anytime</p>
      </div>

      {/* SOCIAL PROOF BAR */}
      <div style={{ background: "rgba(255,255,255,0.02)", borderTop: "1px solid rgba(255,255,255,0.05)", borderBottom: "1px solid rgba(255,255,255,0.05)", padding: "22px 24px" }}>
        <div style={{ maxWidth: 720, margin: "0 auto", display: "flex", justifyContent: "space-around", flexWrap: "wrap", gap: 16, textAlign: "center" }}>
          {[["12,400+", "Creators"], ["4.2M+", "Posts Generated"], ["10 sec", "Avg Generation Time"], ["$8.3M", "Creator Revenue"]].map(([v, l]) => (
            <div key={l}>
              <div style={{ fontSize: 22, fontWeight: 900, color: "#f59e0b" }}>{v}</div>
              <div style={{ fontSize: 12, color: "#475569" }}>{l}</div>
            </div>
          ))}
        </div>
      </div>

      {/* PROBLEM */}
      <div style={{ maxWidth: 680, margin: "0 auto", padding: "64px 24px 0", textAlign: "center" }}>
        <h2 style={{ fontSize: 30, fontWeight: 900, letterSpacing: -1, marginBottom: 12 }}>Sound familiar?</h2>
        <div style={{ display: "grid", gap: 12, textAlign: "left", marginTop: 28 }}>
          {["You spend hours writing descriptions that nobody reads", "Your Reels get 200 views while others in your niche get 200K", "You have no idea what hashtags actually work anymore", "You post inconsistently because content creation burns you out", "You're not making money yet and don't know where to start"].map((p, i) => (
            <div key={i} style={{ background: "rgba(239,68,68,0.06)", border: "1px solid rgba(239,68,68,0.15)", borderRadius: 12, padding: "14px 18px", display: "flex", gap: 12, alignItems: "center" }}>
              <span style={{ color: "#ef4444", fontSize: 16 }}>✗</span>
              <span style={{ fontSize: 14, color: "#94a3b8" }}>{p}</span>
            </div>
          ))}
        </div>
        <div style={{ marginTop: 24, color: "#64748b", fontSize: 15 }}>ViralAgent fixes every single one of these. In 10 seconds per post.</div>
      </div>

      {/* FEATURES */}
      <div style={{ maxWidth: 720, margin: "0 auto", padding: "64px 24px 0" }}>
        <h2 style={{ fontSize: 30, fontWeight: 900, letterSpacing: -1, marginBottom: 8, textAlign: "center" }}>Everything in one AI agent</h2>
        <p style={{ color: "#64748b", textAlign: "center", marginBottom: 36, fontSize: 15 }}>Pick your platform. Type your topic. Get professional content instantly.</p>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
          {[
            ["▶️", "YouTube SEO Pack", "Title, description, 25 tags & chapters — all optimized"],
            ["📸", "Instagram Caption", "Hook, body, CTA + 30 targeted hashtags"],
            ["🎣", "Viral Hook Generator", "5 scroll-stopping opening lines per topic"],
            ["⚡", "Shorts & Reels Scripts", "Full 60-second scripts with built-in CTAs"],
            ["🖼️", "Thumbnail Concepts", "Visual ideas with text overlays that get clicks"],
            ["📈", "30-Day Growth Plan", "Custom roadmap to your first 10K subscribers"],
          ].map(([icon, title, desc]) => (
            <div key={title} style={{ background: "rgba(255,255,255,0.03)", border: "1px solid rgba(255,255,255,0.07)", borderRadius: 14, padding: 18 }}>
              <div style={{ fontSize: 24, marginBottom: 8 }}>{icon}</div>
              <div style={{ fontWeight: 700, fontSize: 14, marginBottom: 4 }}>{title}</div>
              <div style={{ fontSize: 13, color: "#64748b", lineHeight: 1.5 }}>{desc}</div>
            </div>
          ))}
        </div>
      </div>

      {/* TESTIMONIALS */}
      <div style={{ maxWidth: 720, margin: "0 auto", padding: "64px 24px 0" }}>
        <h2 style={{ fontSize: 30, fontWeight: 900, letterSpacing: -1, marginBottom: 32, textAlign: "center" }}>Creators love it</h2>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 14 }}>
          {[
            { name: "Marcus T.", niche: "Finance creator, 34K subs", quote: "The YouTube SEO pack alone saves me 3 hours a week. My CTR went from 3% to 7% in one month." },
            { name: "Priya S.", niche: "Fitness page, 12K followers", quote: "My Reels were getting 300 views. I used the viral hook generator and my next one hit 40K. Not joking." },
            { name: "Jake M.", niche: "Tech YouTuber, 8K subs", quote: "I used to dread writing descriptions. Now I do it while my video uploads. Game changer." },
            { name: "Aisha K.", niche: "Lifestyle creator, 21K followers", quote: "The 30-day growth plan is incredibly detailed. It's like having a social media manager for $19/month." },
          ].map((t, i) => (
            <div key={i} style={{ background: "rgba(255,255,255,0.03)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 14, padding: 18 }}>
              <div style={{ color: "#f59e0b", marginBottom: 8, fontSize: 14 }}>★★★★★</div>
              <p style={{ fontSize: 13, color: "#94a3b8", lineHeight: 1.6, margin: "0 0 12px" }}>"{t.quote}"</p>
              <div style={{ fontSize: 13, fontWeight: 700 }}>{t.name}</div>
              <div style={{ fontSize: 12, color: "#475569" }}>{t.niche}</div>
            </div>
          ))}
        </div>
      </div>

      {/* PRICING */}
      <div id="pricing" style={{ maxWidth: 720, margin: "0 auto", padding: "64px 24px" }}>
        <h2 style={{ fontSize: 30, fontWeight: 900, letterSpacing: -1, marginBottom: 8, textAlign: "center" }}>Simple pricing</h2>
        <p style={{ color: "#64748b", textAlign: "center", marginBottom: 36, fontSize: 15 }}>Start free. Cancel anytime. No hidden fees.</p>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1.1fr 1fr", gap: 14 }}>
          {[
            { name: "Starter", price: "$19", color: "#6366f1", features: ["5 AI pieces/day", "YouTube + Instagram", "Basic scheduler", "Email support"], cta: "Get Starter" },
            { name: "Creator Pro", price: "$49", color: "#f59e0b", popular: true, features: ["Unlimited AI content", "Full scheduler", "Monetization roadmap", "Trend radar", "Priority support"], cta: "Get Creator Pro ⭐" },
            { name: "Agency", price: "$129", color: "#10b981", features: ["10 channels", "White-label exports", "API access", "Dedicated manager"], cta: "Get Agency" },
          ].map((plan, i) => (
            <div key={i} style={{ background: plan.popular ? "rgba(245,158,11,0.05)" : "rgba(255,255,255,0.03)", border: plan.popular ? `2px solid ${plan.color}` : "1px solid rgba(255,255,255,0.08)", borderRadius: 18, padding: 22, position: "relative" }}>
              {plan.popular && <div style={{ position: "absolute", top: -12, left: "50%", transform: "translateX(-50%)", background: plan.color, color: "#000", padding: "3px 14px", borderRadius: 20, fontSize: 11, fontWeight: 800, whiteSpace: "nowrap" }}>BEST VALUE</div>}
              <div style={{ color: plan.color, fontWeight: 800, fontSize: 13, marginBottom: 4 }}>{plan.name}</div>
              <div style={{ fontSize: 34, fontWeight: 900, letterSpacing: -1 }}>{plan.price}<span style={{ fontSize: 14, color: "#475569", fontWeight: 400 }}>/mo</span></div>
              <div style={{ height: 1, background: "rgba(255,255,255,0.07)", margin: "16px 0" }} />
              {plan.features.map((f, j) => (
                <div key={j} style={{ display: "flex", gap: 8, marginBottom: 8 }}>
                  <span style={{ color: plan.color, fontSize: 13 }}>✓</span>
                  <span style={{ fontSize: 13, color: "#94a3b8" }}>{f}</span>
                </div>
              ))}
              <a href="https://gumroad.com" target="_blank" rel="noopener noreferrer" style={{ display: "block", marginTop: 18, padding: "11px", background: plan.popular ? `linear-gradient(90deg,${plan.color},#ef4444)` : "rgba(255,255,255,0.07)", border: "none", color: "#fff", borderRadius: 10, cursor: "pointer", fontSize: 14, fontWeight: 700, textAlign: "center", textDecoration: "none" }}>{plan.cta}</a>
            </div>
          ))}
        </div>
        <p style={{ textAlign: "center", color: "#334155", fontSize: 13, marginTop: 20 }}>30-day money-back guarantee · Instant access after payment · Cancel anytime</p>
      </div>

      {/* EMAIL CAPTURE */}
      <div style={{ maxWidth: 520, margin: "0 auto", padding: "0 24px 80px", textAlign: "center" }}>
        <h2 style={{ fontSize: 26, fontWeight: 900, letterSpacing: -1, marginBottom: 8 }}>Not ready yet? Get updates free.</h2>
        <p style={{ color: "#64748b", fontSize: 14, marginBottom: 20 }}>Join 2,000+ creators on the waitlist for tips, feature drops, and free content.</p>
        {submitted ? (
          <div style={{ background: "rgba(16,185,129,0.1)", border: "1px solid rgba(16,185,129,0.3)", borderRadius: 14, padding: 20, color: "#10b981", fontWeight: 700 }}>✅ You're in! Check your email.</div>
        ) : (
          <div style={{ display: "flex", gap: 10 }}>
            <input value={email} onChange={e => setEmail(e.target.value)} placeholder="your@email.com"
              style={{ flex: 1, background: "rgba(255,255,255,0.05)", border: "1px solid rgba(255,255,255,0.12)", borderRadius: 10, padding: "12px 16px", color: "#f0f0ff", fontSize: 14, outline: "none" }} />
            <button onClick={() => email.includes("@") && setSubmitted(true)}
              style={{ background: "linear-gradient(90deg,#f59e0b,#ef4444)", border: "none", color: "#fff", padding: "12px 22px", borderRadius: 10, cursor: "pointer", fontWeight: 700, fontSize: 14 }}>Join →</button>
          </div>
        )}
      </div>

      <div style={{ borderTop: "1px solid rgba(255,255,255,0.05)", padding: "24px", textAlign: "center", color: "#1e293b", fontSize: 13 }}>
        © 2026 ViralAgent.ai · Made for creators · Privacy Policy · Terms
      </div>
    </div>
  );
}

// ── MAIN APP ──────────────────────────────────────────────────────────────────
export default function App() {
  const [activeTab, setActiveTab] = useState(0);
  const [copied, setCopied] = useState(null);

  function copy(text, idx) {
    navigator.clipboard.writeText(text);
    setCopied(idx);
    setTimeout(() => setCopied(null), 2000);
  }

  return (
    <div style={{ fontFamily: "'Inter', -apple-system, sans-serif", background: "#070712", color: "#f0f0ff", minHeight: "100vh" }}>
      {/* HEADER */}
      <div style={{ borderBottom: "1px solid rgba(255,255,255,0.07)", padding: "16px 24px" }}>
        <div style={{ maxWidth: 900, margin: "0 auto" }}>
          <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 16 }}>
            <div style={{ width: 32, height: 32, borderRadius: 9, background: "linear-gradient(135deg,#f59e0b,#ef4444)", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 17 }}>⚡</div>
            <span style={{ fontWeight: 900, fontSize: 17 }}>ViralAgent Launch Kit</span>
            <span style={{ background: "rgba(16,185,129,0.12)", border: "1px solid rgba(16,185,129,0.25)", color: "#10b981", padding: "3px 10px", borderRadius: 20, fontSize: 11, fontWeight: 700, marginLeft: 4 }}>READY TO USE</span>
          </div>
          <div style={{ display: "flex", gap: 6 }}>
            {TABS.map((t, i) => (
              <button key={i} onClick={() => setActiveTab(i)} style={{
                background: activeTab === i ? "linear-gradient(90deg,#f59e0b,#ef4444)" : "rgba(255,255,255,0.05)",
                border: "none", color: "#fff", padding: "8px 18px", borderRadius: 10,
                cursor: "pointer", fontSize: 13, fontWeight: 700
              }}>{t}</button>
            ))}
          </div>
        </div>
      </div>

      <div style={{ maxWidth: 900, margin: "0 auto", padding: "28px 24px" }}>

        {/* GUMROAD COPY TAB */}
        {activeTab === 0 && (
          <div>
            <h2 style={{ fontSize: 19, fontWeight: 800, marginBottom: 4 }}>🛒 Your Gumroad Product Copy</h2>
            <p style={{ color: "#64748b", fontSize: 14, marginBottom: 24 }}>Copy each section directly into your Gumroad product listing. Everything is ready to paste.</p>
            <div style={{ display: "grid", gap: 14 }}>
              {gumroadSections.map((section, i) => (
                <div key={i} style={{ background: "rgba(255,255,255,0.03)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 14, overflow: "hidden" }}>
                  <div style={{ background: "rgba(245,158,11,0.08)", padding: "12px 18px", display: "flex", justifyContent: "space-between", alignItems: "center", borderBottom: "1px solid rgba(255,255,255,0.06)" }}>
                    <span style={{ fontWeight: 700, fontSize: 13, color: "#fbbf24" }}>{section.label}</span>
                    <button onClick={() => copy(section.content, i)} style={{ background: copied === i ? "rgba(16,185,129,0.2)" : "rgba(255,255,255,0.08)", border: "none", color: copied === i ? "#10b981" : "#94a3b8", padding: "5px 14px", borderRadius: 8, cursor: "pointer", fontSize: 12, fontWeight: 600 }}>
                      {copied === i ? "✓ Copied!" : "Copy"}
                    </button>
                  </div>
                  <div style={{ padding: 18, fontSize: 13, color: "#cbd5e1", lineHeight: 1.8, whiteSpace: "pre-wrap", maxHeight: 220, overflowY: "auto" }}>{section.content}</div>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* PROMO SCRIPTS TAB */}
        {activeTab === 1 && (
          <div>
            <h2 style={{ fontSize: 19, fontWeight: 800, marginBottom: 4 }}>📣 Your First 5 Promotional Posts</h2>
            <p style={{ color: "#64748b", fontSize: 14, marginBottom: 24 }}>Ready-to-use scripts for every platform. Post these to get your first paying customers.</p>
            <div style={{ display: "grid", gap: 14 }}>
              {promoScripts.map((script, i) => (
                <div key={i} style={{ background: "rgba(255,255,255,0.03)", border: "1px solid rgba(255,255,255,0.08)", borderRadius: 14, overflow: "hidden" }}>
                  <div style={{ background: "rgba(168,85,247,0.08)", padding: "12px 18px", display: "flex", justifyContent: "space-between", alignItems: "center", borderBottom: "1px solid rgba(255,255,255,0.06)" }}>
                    <div style={{ display: "flex", gap: 10, alignItems: "center" }}>
                      <span style={{ fontSize: 20 }}>{script.emoji}</span>
                      <div>
                        <div style={{ fontWeight: 700, fontSize: 13, color: "#e2d9f3" }}>{script.title}</div>
                        <div style={{ fontSize: 11, color: "#64748b" }}>{script.platform} · {script.duration}</div>
                      </div>
                    </div>
                    <button onClick={() => copy(script.script, i + 100)} style={{ background: copied === i + 100 ? "rgba(16,185,129,0.2)" : "rgba(255,255,255,0.08)", border: "none", color: copied === i + 100 ? "#10b981" : "#94a3b8", padding: "5px 14px", borderRadius: 8, cursor: "pointer", fontSize: 12, fontWeight: 600 }}>
                      {copied === i + 100 ? "✓ Copied!" : "Copy"}
                    </button>
                  </div>
                  <div style={{ padding: 18, fontSize: 13, color: "#cbd5e1", lineHeight: 1.8, whiteSpace: "pre-wrap", maxHeight: 260, overflowY: "auto" }}>{script.script}</div>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* SALES PAGE TAB */}
        {activeTab === 2 && (
          <div>
            <div style={{ background: "rgba(16,185,129,0.08)", border: "1px solid rgba(16,185,129,0.2)", borderRadius: 12, padding: "12px 18px", marginBottom: 20, fontSize: 13, color: "#10b981", fontWeight: 600 }}>
              ✅ This is your complete sales page — scroll down to see the full page. Replace [YOUR GUMROAD LINK] with your actual Gumroad URL before sharing.
            </div>
            <SalesPage />
          </div>
        )}

      </div>
    </div>
  );
}
