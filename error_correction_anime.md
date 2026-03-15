---
marp: true
theme: default
paginate: true
transition: fade
headingDivider: 2
style: |
  /* High-Performance Background Animation */
  section {
    background: #02060c;
    background-image: 
      radial-gradient(circle at 20% 30%, rgba(0, 255, 255, 0.08) 0%, transparent 40%),
      radial-gradient(circle at 80% 70%, rgba(0, 100, 255, 0.08) 0%, transparent 40%);
    overflow: hidden;
    position: relative;
    --bespoke-marp-transition-duration: 1.5s;
  }
  
  section::before {
    content: "";
    position: absolute;
    top: -50%; left: -50%; width: 200%; height: 200%;
    background: repeating-linear-gradient(rgba(0, 255, 255, 0.01) 0px, transparent 1px, transparent 40px);
    transform: rotate(45deg);
    animation: gridMove 20s linear infinite;
    z-index: 0;
  }

  @keyframes gridMove {
    from { transform: rotate(45deg) translateY(0); }
    to { transform: rotate(45deg) translateY(40px); }
  }

  /* Slide Content Animation */
  section {
    font-family: 'Inter', 'Segoe UI', sans-serif;
    color: #e0faff;
    font-size: 28px;
    padding: 60px;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  h1 { 
    font-size: 75px; 
    background: linear-gradient(135deg, #fff 30%, #00ffff 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    filter: drop-shadow(0 0 15px rgba(0, 255, 255, 0.4));
    margin-bottom: 0.2em;
    z-index: 1;
  }
  
  h2 { 
    color: #00ffff;
    letter-spacing: 3px;
    text-transform: uppercase;
    border-left: 5px solid #00ffff;
    padding-left: 20px;
    margin-bottom: 40px;
    z-index: 1;
  }

  /* Per-line click animation (Fragment effect) */
  li, p, div.example-box {
    z-index: 1;
  }

  /* UI Accents */
  .example-box { 
    background: rgba(255, 255, 255, 0.03); 
    border: 1px solid rgba(0, 255, 255, 0.2);
    backdrop-filter: blur(20px);
    border-radius: 15px; 
    padding: 30px;
    box-shadow: 0 20px 50px rgba(0,0,0,0.5), inset 0 0 20px rgba(0,255,255,0.05);
  }

  footer { color: rgba(0, 255, 255, 0.3); font-size: 15px; }

---

<!-- _class: lead -->
# English seminar
### Error Correction: Precision in Communication

![bg left:40% opacity:0.9 brightness:0.7 contrast:1.1](https://images.unsplash.com/photo-1455390582262-044cdead277a?auto=format&fit=crop&q=80&w=1000)

<div style="margin-top: 40px; font-size: 1.1em; line-height: 1.6;">

**Presented By**  
**AROCK JEBERSON J**  
**DEPT OF AI & DS**

</div>

---

<!-- transition: cube -->

## 1. The Art of Accuracy
*   **Precision**: How one word changes the narrative.
*   **Credibility**: Error-free writing is your professional fingerprint.
*   **Common Obstacles**:
    *   **Syntax**: Structural logic of sentences.
    *   **Context**: Choosing the right word for the right moment.

![bg right:35% opacity:0.8 saturate:1.2](https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=1000)

---

<!-- transition: flip -->

## 2. Subject-Verb Harmony
<div class="example-box">

*   **The Golden Rule**: Singular subjects demand singular verbs; plural follows plural.

</div>

*   **The Error**: "The collection of books **are** vast."
*   **The Fix**: "The collection of books **is** vast."
*   **Insight**: Focus on the *head* of the phrase, not the closest noun.

![bg left:30% blur:2px opacity:0.5](https://images.unsplash.com/photo-1481627834876-b7833e8f5570?auto=format&fit=crop&q=80&w=1000)

---

<!-- transition: swap -->

## 3. Tense Consistency
*   Maintain a stable temporal anchor in your narrative.
*   **The Pitfall**: "She **enters** the room and **shouted**."
*   **The Masterclass**: "He **walked** into the room and **sat** down."
*   Use the **literary present** for discussing facts or art.

![bg right:30% contrast:110%](https://images.unsplash.com/photo-1506784983877-45594efa4cbe?auto=format&fit=crop&q=80&w=1000)

---

<!-- transition: concave -->

## 4. Articles & Prepositions
*   **Articles**: "An" before vowel sounds (An hour, A house).
*   **Prepositions**: Precision in spatial relations.
*   **Example**: 
    *   *Incorrect:* "Complied **to** the rules."
    *   *Correct:* "Complied **with** the rules."

![bg left:35% saturate:150%](https://images.unsplash.com/photo-1521737604893-d14cc237f11d?auto=format&fit=crop&q=80&w=1000)

---

<!-- transition: cover -->

## 5. Identifying the Flaws
1.  **Auditory Check**: Read it aloud; find the rhythm.
2.  **Structural Scan**: Verify the core (Subject + Verb).
3.  **Contextual Match**: Does the word fit the intent?

<div class="example-box">

*   *Practice:* "None of the information **were** useful."
*   *Correction:* "None of the information **was** useful."

</div>

---

<!-- transition: zoom -->

## 6. Closing Recommendations
*   **Proofreading Tools**: Use them as guides, not crutches.
*   **Second Eyes**: Peer review is the ultimate filter.
*   **Continuous Learning**: Read professional literature to absorb correct syntax.

![bg right:40% opacity:0.9](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&q=80&w=1000)

---

<!-- transition: cover -->

## 7. Interactive Practice: Challenge Yourself
*   **Exercise 1**: "If he **will call** me, I will tell him the truth."
*   *Correction*: "If he **calls** me, I will tell him the truth."
*   **Exercise 2**: "The news **are** spreading very fast across the city."
*   *Correction*: "The news **is** spreading very fast..." (News is singular).
*   **Exercise 3**: "I prefer coffee **than** tea."
*   *Correction*: "I prefer coffee **to** tea."
*   **Pro Tip**: Use the Lab's grammar checkers to flag "passive overuse."

---

<!-- _class: lead -->
<!-- transition: fade -->
# Thank You
### For Your Kind Attention

*   **Presented By**  
*   **AROCK JEBERSON J**  
*   **DEPT OF AI & DS**

[Back to Start](#1)

