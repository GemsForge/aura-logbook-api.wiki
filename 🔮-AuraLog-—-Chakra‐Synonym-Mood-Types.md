<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔮 AuraLog — Chakra-Synonym Mood Types</h1>
<p>This wiki page documents the chakra-inspired mood types now used across the AuraLogbook frontend and backend. By replacing generic emotion names with chakra-synonym labels, each mood becomes more intuitive—hinting at energetic imbalances and guiding reflection.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#new-moodtype-definitions">New MoodType Definitions</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#aura--chakra-overview">Aura &amp; Chakra Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#why-chakra-synonym-labels">Why Chakra-Synonym Labels?</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#integration-notes">Integration Notes</a></p>
</li>
</ul>
<hr>
<h2>New MoodType Definitions</h2>

Label | Original | Chakra | Aura Meaning
-- | -- | -- | --
Empowered | Joyful | Solar Plexus | Personal power, confidence, creativity
Centered | Content | Heart | Inner balance, compassion, emotional harmony
Harmonious | Peaceful | Throat | Clear expression, calm communication
Flowing | Motivated | Sacral | Creative flow, inspiration, adaptability
Weary | Tired | Root | Low energy, need for rest, grounding recharge
Tense | Stressed | Root | Survival tension, fight-or-flight activation
Blocked | Frustrated | Solar Plexus | Stuck energy, obstacles to personal power
Restless | Anxious | Third Eye | Overactive mind, scattered focus, intuition test
Disconnected | Lonely | Heart | Closed-off emotions, need for self-love
Heavy | Sad | Heart/Throat | Emotional weight, need for release
Charged | Angry | Solar Plexus | Assertive drive, heated energy
Scattered | Overwhelmed | Root | Fractured grounding, too many demands
Abundant | Grateful | Solar Plexus | Appreciation, flow of generosity
Visionary | Hopeful | Crown | Big-picture optimism, spiritual insight
Neutral | Meh | All-Chakras | Energy reset, neutrality before next cycle


<hr>
<h2>Aura &amp; Chakra Overview</h2>
<ul>
<li>
<p><strong>Root (Muladhara):</strong> Stability, grounding, basic needs.</p>
</li>
<li>
<p><strong>Sacral (Svadhisthana):</strong> Creativity, pleasure, emotional flow.</p>
</li>
<li>
<p><strong>Solar Plexus (Manipura):</strong> Personal power, confidence, will.</p>
</li>
<li>
<p><strong>Heart (Anahata):</strong> Love, compassion, emotional balance.</p>
</li>
<li>
<p><strong>Throat (Vishuddha):</strong> Communication, self-expression, clarity.</p>
</li>
<li>
<p><strong>Third Eye (Ajna):</strong> Intuition, insight, mental focus.</p>
</li>
<li>
<p><strong>Crown (Sahasrara):</strong> Vision, higher purpose, spiritual connection.</p>
</li>
</ul>
<p>By aligning each mood to its primary chakra, each label hints at the underlying energy center and suggests reflection or rebalancing practices.</p>
<hr>
<h2>Why Chakra-Synonym Labels?</h2>
<ol>
<li>
<p><strong>Intuitive &amp; Descriptive</strong><br>
Using everyday English synonyms (e.g., “Weary” instead of “Tired”) conveys energetic qualities clearly.</p>
</li>
<li>
<p><strong>Reflection Prompts</strong><br>
Each label maps to a journaling question, for example:</p>
<ul>
<li>
<p><em>Blocked</em>: “What’s creating resistance in my personal power today?”</p>
</li>
<li>
<p><em>Flowing</em>: “Where did creativity ignite in my day?”</p>
</li>
</ul>
</li>
<li>
<p><strong>Balance of Spiritual &amp; Scientific</strong><br>
Labels remain clear for all users yet gently reference chakra concepts—bridging self-awareness with usability.</p>
</li>
</ol>
<hr>
<h2>Integration Notes</h2>
<h3>TypeScript &amp; API</h3>
<p>Update the <code inline="">MoodType</code> union in <code inline="">schema/MoodType.ts</code> and any related API contracts to use the new labels.</p>
<h3>UI &amp; Icons</h3>
<p>Ensure <code inline="">MoodIcons</code> mapping, tooltips, and any visual accents reflect the new chakra-synonym names.</p>
<h3>Documentation</h3>
<p>Revise README, developer guides, and comments to link back to this wiki for full context.</p>
<pre><code class="language-ts">// Example: MoodType union
type MoodType =
  | "Empowered"
  | "Centered"
  | "Harmonious"
  | "Flowing"
  | "Weary"
  | "Tense"
  | "Blocked"
  | "Restless"
  | "Disconnected"
  | "Heavy"
  | "Charged"
  | "Scattered"
  | "Abundant"
  | "Visionary"
  | "Neutral";
</code></pre>
<hr>
<p><em>Last updated: June 23, 2025</em></p></body></html><!--EndFragment-->
</body>
</html># 🔮 AuraLog — Chakra-Synonym Mood Types

This wiki page documents the chakra-inspired mood types now used across the AuraLogbook frontend and backend. By replacing generic emotion names with chakra-synonym labels, each mood becomes more intuitive—hinting at energetic imbalances and guiding reflection.

---

## Table of Contents

* [[New MoodType Definitions](https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#new-moodtype-definitions)](#new-moodtype-definitions)
* [[Aura & Chakra Overview](https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#aura--chakra-overview)](#aura--chakra-overview)
* [[Why Chakra-Synonym Labels?](https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#why-chakra-synonym-labels)](#why-chakra-synonym-labels)
* [[Integration Notes](https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#integration-notes)](#integration-notes)

---

## New MoodType Definitions

| Label        | Original    | Chakra       | Aura Meaning                                     |
| ------------ | ----------- | ------------ | ------------------------------------------------ |
| Empowered    | Joyful      | Solar Plexus | Personal power, confidence, creativity           |
| Centered     | Content     | Heart        | Inner balance, compassion, emotional harmony     |
| Harmonious   | Peaceful    | Throat       | Clear expression, calm communication             |
| Flowing      | Motivated   | Sacral       | Creative flow, inspiration, adaptability         |
| Weary        | Tired       | Root         | Low energy, need for rest, grounding recharge    |
| Tense        | Stressed    | Root         | Survival tension, fight-or-flight activation     |
| Blocked      | Frustrated  | Solar Plexus | Stuck energy, obstacles to personal power        |
| Restless     | Anxious     | Third Eye    | Overactive mind, scattered focus, intuition test |
| Disconnected | Lonely      | Heart        | Closed-off emotions, need for self-love          |
| Heavy        | Sad         | Heart/Throat | Emotional weight, need for release               |
| Charged      | Angry       | Solar Plexus | Assertive drive, heated energy                   |
| Scattered    | Overwhelmed | Root         | Fractured grounding, too many demands            |
| Abundant     | Grateful    | Solar Plexus | Appreciation, flow of generosity                 |
| Visionary    | Hopeful     | Crown        | Big-picture optimism, spiritual insight          |
| Neutral      | Meh         | All-Chakras  | Energy reset, neutrality before next cycle       |

---

## Aura & Chakra Overview

* **Root (Muladhara):** Stability, grounding, basic needs.
* **Sacral (Svadhisthana):** Creativity, pleasure, emotional flow.
* **Solar Plexus (Manipura):** Personal power, confidence, will.
* **Heart (Anahata):** Love, compassion, emotional balance.
* **Throat (Vishuddha):** Communication, self-expression, clarity.
* **Third Eye (Ajna):** Intuition, insight, mental focus.
* **Crown (Sahasrara):** Vision, higher purpose, spiritual connection.

By aligning each mood to its primary chakra, each label hints at the underlying energy center and suggests reflection or rebalancing practices.

---

## Why Chakra-Synonym Labels?

1. **Intuitive & Descriptive**
   Using everyday English synonyms (e.g., “Weary” instead of “Tired”) conveys energetic qualities clearly.

2. **Reflection Prompts**
   Each label maps to a journaling question, for example:

   * *Blocked*: “What’s creating resistance in my personal power today?”
   * *Flowing*: “Where did creativity ignite in my day?”

3. **Balance of Spiritual & Scientific**
   Labels remain clear for all users yet gently reference chakra concepts—bridging self-awareness with usability.

---

## Integration Notes

### TypeScript & API

Update the `MoodType` union in `schema/MoodType.ts` and any related API contracts to use the new labels.

### UI & Icons

Ensure `MoodIcons` mapping, tooltips, and any visual accents reflect the new chakra-synonym names.

### Documentation

Revise README, developer guides, and comments to link back to this wiki for full context.

```ts
// Example: MoodType union
type MoodType =
  | "Empowered"
  | "Centered"
  | "Harmonious"
  | "Flowing"
  | "Weary"
  | "Tense"
  | "Blocked"
  | "Restless"
  | "Disconnected"
  | "Heavy"
  | "Charged"
  | "Scattered"
  | "Abundant"
  | "Visionary"
  | "Neutral";
```

---

*Last updated: June 23, 2025*