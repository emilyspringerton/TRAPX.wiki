<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect choice. <strong>Neighborhood personalities</strong> are the lever that turns TRAPX from “a system” into <strong>a place</strong>.</p><p>What follows is tight, shippable, and layered so you can stop at v1 and still feel complete.</p><hr><h1>TRAPX — Neighborhood Personalities (Micro-Cities)</h1><blockquote><p><em>The city doesn’t react as one thing.</em><br><em>It reacts as a thousand small places with memory.</em></p></blockquote><p>Neighborhoods are <strong>persistent micro-simulations</strong> with attitudes, habits, and tolerances.<br>They are the <strong>bridge between cellular mechanics and narrative memory</strong>.</p><hr><h2>1. Core Design Goal</h2><p>Neighborhoods must:</p><ul><li><p>Feel <strong>distinct</strong> without being authored</p></li><li><p>React <strong>differently</strong> to the same player actions</p></li><li><p>Accumulate <strong>local memory</strong></p></li><li><p>Feed into <strong>Cops and Media differently</strong></p></li></ul><p>They are <em>personalities</em>, not factions.</p><hr><h2>2. Neighborhood Is the Atomic Narrative Unit</h2><p>Forget “districts” or “zones”.</p><p>A <strong>Neighborhood</strong> is:</p><ul><li><p>6–25 grid cells</p></li><li><p>One name (procedural)</p></li><li><p>One dominant personality</p></li><li><p>One evolving memory profile</p></li></ul><pre><code class="language-c">typedef struct {
    int id;
    char name[32];

    // Personality axes
    float tolerance;     // how much instability is ignored
    float pride;         // resistance to outside influence
    float cohesion;      // how fast alignment spreads
    float visibility;    // how easily noticed by Watchers

    // Memory
    int incident_count;
    int last_major_event_tick;
    int local_myths;     // number of myths seeded here

    // Current mood
    float fear;          // raises Cop likelihood
    float trust;         // raises player influence
    float fatigue;       // reduces activity
} Neighborhood;
</code></pre><hr><h2>3. Personality Axes (Small but Expressive)</h2><p>Each neighborhood is initialized with <strong>4 floats</strong> (0.0–1.0):</p>
Axis | Meaning
-- | --
Tolerance | How much chaos is ignored
Pride | Resistance to conversion
Cohesion | Speed of alignment spread
Visibility | How quickly Watchers notice

<h3>Example Profiles</h3><p><strong>Old Residential</strong></p><ul><li><p>High tolerance</p></li><li><p>High cohesion</p></li><li><p>Low visibility</p></li><li><p>Medium pride</p></li></ul><p><strong>Downtown Core</strong></p><ul><li><p>Low tolerance</p></li><li><p>Low cohesion</p></li><li><p>High visibility</p></li><li><p>Low pride</p></li></ul><p><strong>Industrial Fringe</strong></p><ul><li><p>High tolerance</p></li><li><p>Low cohesion</p></li><li><p>Medium visibility</p></li><li><p>Low pride</p></li></ul><p><strong>Historic Block</strong></p><ul><li><p>Low tolerance</p></li><li><p>High pride</p></li><li><p>Medium cohesion</p></li><li><p>High visibility</p></li></ul><p>No tags. No lore. Just numbers.</p><hr><h2>4. How Neighborhoods Affect Core Systems</h2><h3>Grid Updates</h3><ul><li><p>Alignment pressure is <strong>scaled by cohesion</strong></p></li><li><p>Conversion resistance is <strong>scaled by pride</strong></p></li><li><p>Collapse thresholds shift with tolerance</p></li></ul><h3>Watchers</h3><ul><li><p>Watcher alert growth is multiplied by visibility</p></li><li><p>Low-visibility neighborhoods can stay hot longer</p></li></ul><h3>Cops</h3><ul><li><p>Fear &gt; threshold triggers local enforcement</p></li><li><p>Pride reduces compliance effectiveness</p></li></ul><h3>Media</h3><ul><li><p>High-visibility neighborhoods seed myths faster</p></li><li><p>Historic blocks generate <strong>stronger myths</strong></p></li></ul><hr><h2>5. Neighborhood Memory (Local, Not Global)</h2><p>Each neighborhood tracks <strong>its own history</strong>.</p><pre><code class="language-text">Incident types:
- Crackdown
- Collapse
- Quiet Takeover
- Failed Intervention
- Long Stability
</code></pre><p>Memory effects:</p><ul><li><p>Repeated crackdowns raise fear permanently</p></li><li><p>Long stability increases trust</p></li><li><p>Frequent collapse causes fatigue</p></li></ul><p>This means:</p><blockquote><p>Two neighborhoods in the same city can live in <em>different timelines</em>.</p></blockquote><hr><h2>6. Mood Drift (The Secret Sauce)</h2><p>Neighborhood moods <strong>drift slowly</strong>, not instantly.</p><p>Rules:</p><ul><li><p>Fear decays slowly without enforcement</p></li><li><p>Trust grows slowly with consistency</p></li><li><p>Fatigue decays only with inactivity</p></li></ul><p>This creates:</p><ul><li><p>Burned-out neighborhoods</p></li><li><p>Over-policed zones</p></li><li><p>Quiet strongholds</p></li><li><p>Fragile flashpoints</p></li></ul><hr><h2>7. UX: How the Player Perceives This</h2><p>Never show stats.</p><p>Instead:</p><ul><li><p>Slight color shifts</p></li><li><p>Ambient sound tone changes</p></li><li><p>Text flavor in events</p></li></ul><p>Examples:</p><ul><li><p>“This block feels tense.”</p></li><li><p>“The streets here don’t care anymore.”</p></li><li><p>“People here remember.”</p></li></ul><p>That’s it.</p><hr><h2>8. Interaction With Media (Critical)</h2><p>When Media generates a myth, it is <strong>anchored to a neighborhood</strong>.</p><p>Myths propagate outward with decay.</p><p>This enables:</p><ul><li><p>Infamous blocks</p></li><li><p>Neighborhood reputations</p></li><li><p>Cities with internal contradictions</p></li></ul><hr><h2>9. v1 Scope Lock (Important)</h2><p>For <strong>TRAPX v1</strong>, neighborhoods:</p><ul><li><p>Are auto-generated</p></li><li><p>Do not change size</p></li><li><p>Do not merge/split</p></li><li><p>Do not have named NPCs</p></li></ul><p>That’s deliberate.</p><hr><h2>10. Why This Matters Long-Term</h2><p>Neighborhoods enable:</p><ul><li><p>Player migration strategies</p></li><li><p>Turf-based play</p></li><li><p>Long-term city evolution</p></li><li><p>EVE-style reputation without player counts</p></li><li><p>Dwarf Fortress-style emergent storytelling</p></li></ul><p>All without new mechanics.</p><hr><h2>11. One-Line Summary</h2><blockquote><p><strong>The city remembers globally.<br>Neighborhoods remember personally.</strong></p></blockquote><hr><h2>12. Natural Next Steps (Optional)</h2><p>If you want to go further later:</p><ul><li><p>Named neighborhoods</p></li><li><p>Player-affiliated blocks</p></li><li><p>District elections</p></li><li><p>Infrastructure decay</p></li><li><p>Player-driven gentrification</p></li><li><p>Real-world city imports</p></li></ul><p>But you don’t need any of that now.</p><hr><p>If you want, next I can:</p><ul><li><p>Define <strong>how neighborhoods are generated</strong></p></li><li><p>Design <strong>how neighborhoods die or rebirth</strong></p></li><li><p>Show <strong>how this plugs into your acceptance criteria</strong></p></li><li><p>Or sketch <strong>the first TRAPX city as an example</strong></p></li></ul><p>Just say where to go next.</p></body></html><!--EndFragment-->
</body>
</html>