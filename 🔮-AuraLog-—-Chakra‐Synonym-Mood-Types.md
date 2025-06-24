<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mood Types and Chakra-Synonym Labels</h1>
<blockquote>
<p>This page outlines the chakra-inspired mood types now used across the Aura Logbook frontend and backend. By replacing generic emotion names with chakra-synonym labels, each mood becomes more intuitive—hinting at energetic imbalances and guiding reflection.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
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
</ol>
<hr>

Label | Original | Chakra | Aura Meaning
-- | -- | -- | --
Empowered | Joyful | Solar Plexus | Personal power, confidence, creativity
Centered | Content | Heart | Inner balance, compassion, emotional harmony
Harmonious | Peaceful | Throat | Clear expression, calm communication
Flowing | Motivated | Sacral | Creative flow, inspiration, adaptability
Weary | Tired | Root | Low energy, need for rest, grounding recharge
Tense | Stressed | Root | Survival tension, fight‑or‑flight activation
Blocked | Frustrated | Solar Plexus | Stuck energy, obstacles to personal power
Restless | Anxious | Third Eye | Overactive mind, scattered focus, intuition test
Disconnected | Lonely | Heart | Closed‑off emotions, need for self‑love
Heavy | Sad | Heart/Throat | Emotional weight, need for release
Charged | Angry | Solar Plexus | Assertive drive, heated energy
Scattered | Overwhelmed | Root | Fractured grounding, too many demands
Abundant | Grateful | Solar Plexus | Appreciation, flow of generosity
Visionary | Hopeful | Crown | Big‑picture optimism, spiritual insight
Neutral | Meh | All‑Chakras | Energy reset, neutrality before next cycle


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
<p><strong>Throat (Vishuddha):</strong> Communication, self‑expression, clarity.</p>
</li>
<li>
<p><strong>Third Eye (Ajna):</strong> Intuition, insight, mental focus.</p>
</li>
<li>
<p><strong>Crown (Sahasrara):</strong> Vision, higher purpose, spiritual connection.</p>
</li>
</ul>
<p>By aligning each mood to its primary chakra, the label hints at the underlying energy center and suggests reflection or rebalancing practices.</p>
<ol>
<li>
<p><strong>Intuitive &amp; Descriptive</strong><br>
Using everyday English synonyms (e.g., “Weary” instead of “Tired”) conveys energetic quality at a glance.</p>
</li>
<li>
<p><strong>Reflection Prompts</strong><br>
Each label maps to a journaling question, for example:</p>
<ul>
<li>
<p><em>“Blocked”: What’s creating resistance in my personal power today?</em></p>
</li>
<li>
<p><em>“Flowing”: Where did creativity ignite in my day?</em></p>
</li>
</ul>
</li>
<li>
<p><strong>Balance of Spiritual &amp; Scientific</strong><br>
Labels remain clear for all users yet gently reference chakra concepts—bridging self‑awareness with usability.</p>
</li>
</ol>
<ul>
<li>
<p><strong>TypeScript &amp; API</strong><br>
Update the <code inline="">MoodType</code> union in <code inline="">schema/MoodType.ts</code> and any related API contracts to use the new labels.</p>
</li>
<li>
<p><strong>UI &amp; Icons</strong><br>
Ensure <code inline="">MoodIcons</code> mapping, tooltips, and any visual accents reflect these chakra-synonym names.</p>
</li>
<li>
<p><strong>Documentation</strong><br>
Revise README, developer guides, and any comments linking back to this wiki for full context.</p>
</li>
</ul>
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
</html># Mood Types and Chakra-Synonym Labels

> This page outlines the chakra-inspired mood types now used across the Aura Logbook frontend and backend. By replacing generic emotion names with chakra-synonym labels, each mood becomes more intuitive—hinting at energetic imbalances and guiding reflection.

---

## Table of Contents

1. [[New MoodType Definitions](https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#new-moodtype-definitions)](#new-moodtype-definitions)
2. [[Aura & Chakra Overview](https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#aura--chakra-overview)](#aura--chakra-overview)
3. [[Why Chakra-Synonym Labels?](https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#why-chakra-synonym-labels)](#why-chakra-synonym-labels)
4. [[Integration Notes](https://chatgpt.com/g/g-p-685482217e6c81919edd1fabf4a22ae7-aura-logbook/c/6859f596-f154-800b-ae1f-4b78feeaf956#integration-notes)](#integration-notes)

---

<details>
<summary><strong>1. New MoodType Definitions</strong></summary>

| **Label**        | **Original** | **Chakra**   | **Aura Meaning**                                 |
| ---------------- | ------------ | ------------ | ------------------------------------------------ |
| **Empowered**    | Joyful       | Solar Plexus | Personal power, confidence, creativity           |
| **Centered**     | Content      | Heart        | Inner balance, compassion, emotional harmony     |
| **Harmonious**   | Peaceful     | Throat       | Clear expression, calm communication             |
| **Flowing**      | Motivated    | Sacral       | Creative flow, inspiration, adaptability         |
| **Weary**        | Tired        | Root         | Low energy, need for rest, grounding recharge    |
| **Tense**        | Stressed     | Root         | Survival tension, fight‑or‑flight activation     |
| **Blocked**      | Frustrated   | Solar Plexus | Stuck energy, obstacles to personal power        |
| **Restless**     | Anxious      | Third Eye    | Overactive mind, scattered focus, intuition test |
| **Disconnected** | Lonely       | Heart        | Closed‑off emotions, need for self‑love          |
| **Heavy**        | Sad          | Heart/Throat | Emotional weight, need for release               |
| **Charged**      | Angry        | Solar Plexus | Assertive drive, heated energy                   |
| **Scattered**    | Overwhelmed  | Root         | Fractured grounding, too many demands            |
| **Abundant**     | Grateful     | Solar Plexus | Appreciation, flow of generosity                 |
| **Visionary**    | Hopeful      | Crown        | Big‑picture optimism, spiritual insight          |
| **Neutral**      | Meh          | All‑Chakras  | Energy reset, neutrality before next cycle       |

</details>

<details>
<summary><strong>2. Aura & Chakra Overview</strong></summary>

* **Root (Muladhara):** Stability, grounding, basic needs.
* **Sacral (Svadhisthana):** Creativity, pleasure, emotional flow.
* **Solar Plexus (Manipura):** Personal power, confidence, will.
* **Heart (Anahata):** Love, compassion, emotional balance.
* **Throat (Vishuddha):** Communication, self‑expression, clarity.
* **Third Eye (Ajna):** Intuition, insight, mental focus.
* **Crown (Sahasrara):** Vision, higher purpose, spiritual connection.

By aligning each mood to its primary chakra, the label hints at the underlying energy center and suggests reflection or rebalancing practices.

</details>

<details>
<summary><strong>3. Why Chakra-Synonym Labels?</strong></summary>

1. **Intuitive & Descriptive**
   Using everyday English synonyms (e.g., “Weary” instead of “Tired”) conveys energetic quality at a glance.

2. **Reflection Prompts**
   Each label maps to a journaling question, for example:

   * *“Blocked”: What’s creating resistance in my personal power today?*
   * *“Flowing”: Where did creativity ignite in my day?*

3. **Balance of Spiritual & Scientific**
   Labels remain clear for all users yet gently reference chakra concepts—bridging self‑awareness with usability.

</details>

<details>
<summary><strong>4. Integration Notes</strong></summary>

* **TypeScript & API**
  Update the `MoodType` union in `schema/MoodType.ts` and any related API contracts to use the new labels.

* **UI & Icons**
  Ensure `MoodIcons` mapping, tooltips, and any visual accents reflect these chakra-synonym names.

* **Documentation**
  Revise README, developer guides, and any comments linking back to this wiki for full context.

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

</details>

---

*Last updated: June 23, 2025*