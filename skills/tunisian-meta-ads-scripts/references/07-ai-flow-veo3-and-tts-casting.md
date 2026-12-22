# 07 — Google Flow / Veo 3 Cinematography & Gemini 3.8 Flash TTS Casting

When producing ads with AI characters (`ai_character` mode) or AI voiceovers, lock character consistency, packaging geometry, silent acting, and Tunisian voice casting using these exact formulas.

---

## 1. 16:9 5-Panel Character Reference Sheet Formula

Generate ONE clean studio production reference sheet per character BEFORE generating video shots (attach as Ingredient in Google Flow / Veo 3):

```text
A clean 16:9 widescreen studio model production reference sheet matching a 5-panel horizontal layout on a warm off-white cream studio background (#F7F3EC). Top header bar centered in clean crisp black sans-serif typography reading "PRODUCTION REFERENCE SHEET — MODEL {NUM}: {NAME_UPPER}" and subtitle "AGE: {AGE} • TUNISIAN • {ROLE_UPPER} REFERENCE". Below the header, 5 equal vertical portrait panels side-by-side separated by thin crisp neutral dividers, with small centered uppercase labels at the bottom of each panel: "FRONT VIEW", "SIDE PROFILE", "THREE-QUARTER", "NATURAL SMILE", "RADIANT EXPRESSION". Consistent subject across all 5 panels: {FULL_VERBATIM_IDENTITY_DESCRIPTION_WITH_NATURAL_SKIN_PORES_NO_AIRBRUSHING}, wearing {WARDROBE}. Soft even studio beauty lighting.
```

**Strict Sheet Rules:**
- Always specify **realistic natural skin texture and pores (no airbrushed plastic skin)**.
- For special personas (e.g., 7-month pregnant belly bump, senior silhouette, lab coat), specify **waist-up framing** so key traits appear in all 5 panels.
- **Never hallucinate packaging text:** attach the real product photo as a Product Ingredient and quote its exact physical geometry & label typography verbatim in every shot featuring the product.

---

## 2. Per-Sequence 9:16 Video Prompt Anatomy (Silent-Acting Mode)

Every shot prompt has **5 locked parts**:
1. **Shot Framing & Lens:** Use the `R1–R14` shot codes below (never repeat the same framing twice in a row!).
2. **Verbatim Character Identity Lock:** Paste the character's exact physical description string word-for-word in every shot they appear in (zero drift).
3. **Verbatim Product Identity Lock:** Paste exact ml/size, vessel material, cap/dropper, label color & visible typography whenever the product appears.
4. **Silent Observable Action & Lighting:** Describe concrete observable actions (eyes, hands, light movement — no vague mood adjectives) with **mouth closed, no speaking** (since VO is recorded or generated separately!).
5. **Style Tail + Strict Negative Constraints:**
   - **UGC Documentary (35mm):** `9:16 vertical cinematic UGC documentary style, 35mm shallow depth of field, natural skin texture, silent acting, mouth closed, no speaking, no dialogue, ambient natural sound only, no on-screen text, no subtitles, no watermarks, no extra logos.`
   - **ARRI 4-Act Cinematic:** `Vertical 9:16, photorealistic cinematic commercial, shot on ARRI Alexa with prime lenses, shallow depth of field, natural skin texture with pores, subtle film grain, soft vignette. No on-screen text, no subtitles, no logos, no music, no dialogue, ambient sound only.`
   - **Clean Bright Lab Editorial (50mm):** `9:16 vertical clean minimalist cosmetic laboratory editorial style, 50mm crisp lens, soft even daylight, clean marble and sterile glass reflections, natural skin texture, silent acting, mouth closed, no speaking, no dialogue, ambient natural sound only, no on-screen text, no subtitles, no watermarks, no extra logos.`
   - **Sensory ASMR Extreme Macro (100mm):** `9:16 vertical ultra-sharp macro beauty ASMR style, 100mm macro lens, ultra-shallow depth of field, glistening water and serum micro-details, natural skin pores, silent acting, mouth closed, no speaking, no dialogue, crisp foley ambient sound only, no on-screen text, no subtitles, no watermarks, no extra logos.`

---

## 3. The 14 Shot Codes (`R1–R14 + T1`)

Alternate **Wide → Close-Up → Insert** across beats:
- `R1` High-angle wide "God's-eye" (24–28mm, slow push-in)
- `R2` Object/device POV looking up at face (50mm, subtle float)
- `R3` Object → face boom-up reveal (35mm, pedestal up)
- `R4` Over-the-shoulder / hand action insert (35–50mm, handheld drift)
- `R5` Extreme macro texture/ingredient detail (100mm, lateral track)
- `R6` Emotional face close-up reaction (85mm, slow push toward eyes)
- `R7` Locked-off medium side/3/4 profile (35mm, calm action)
- `R8` 45° tabletop product/phone insert (50mm, slow push-in)
- `R9` Wide lifestyle frame with negative space for floating UI badges (35mm)
- `R10` Walk-through confidence shot (35mm, slight pan)
- `R11` Golden-hour radiant close-up with warm rim flare (85mm)
- `R12` Minimalist end card with clean negative space for price/CTA
- `R13` Back hero shot looking toward window/horizon (50mm)
- `R14` Two-shot warm human interaction (gift / courier handover)
- `T1` Warm golden light-leak flash transition marking Act shifts

---

## 4. Tunisian Cast Personas & Gemini 3.8 Flash TTS Voice Casting

| Persona | Age / Role | Best Archetypes | Gemini TTS Voice | Style Prompt Summary |
|---|---|---|---|---|
| **Yasmine** | 25yo Everyday UGC Woman | Mirror confession, ASMR, TEWL | `Aoede` | Warm friend-to-friend Tunisian Derja + crisp French beauty terms |
| **Amira** | 28yo Skintellectual Expert | INCI Lab breakdown, Price anchor, 3-Step | `Kore` | Poised, articulate Tunisian female expert with scientific clarity |
| **Nour** | 22yo University Student | Self-diagnosis, Dehydration lines, Acne | `Leda` | Lively, relatable voice-note Derja to best friend |
| **Salma** | 29yo Expectant Mother | Pregnancy-safe, Family trust | `Sulafat` | Gentle, nurturing, calm reassuring tone |
| **Am Hédi** | 63yo Traditional Father | Heritage, Wudu/Health, Senior care | `Algenib` | Warm, wise, dignified measured Tunisian father |
| **Khalti Saïda** | 54yo Tunisian Mother | Kitchen routine, Family heart | `Vindemiatrix` | Loving, soft, trustworthy mature Tunisian mother |
| **Karim** | 45yo Working Father | Driving safety, 4-Act Problem→Victory | `Achird` | Grounded, approachable everyday working man |
| **Mehdi** | 30yo Dynamic Creator | Comedy skit, Tech/Gadgets, Fast Reels | `Puck` | Snappy, modern, high-energy Reels hook cadence |
| **Dr. Sami** | 38yo Lab Pharmacist | Clinical lab documentary, Supplements | `Sadaltager` | Credible, calm pharmacist explaining mechanism clearly |
| **Macro Studio** | Faceless Narrator | ASMR macro / Fast-cut B-Roll | `Despina` / `Iapetus` | Smooth luxury ASMR (`Despina`) or crisp commercial narrator (`Iapetus`) |

**TTS Directive Template:**
> *"Voiceover persona: [Persona description]. Speak authentic natural Tunisian Arabic (Derja Tounsiya) with clear Tunis cadence, natural short pauses on ellipses and commas, and crisp fluent French pronunciation for any Latin/French terms. Engaging pacing: slightly punchier on the opening hook, empathetic during the problem, reassuring and warm on the reveal and CTA. Studio-clean close mic quality, zero robotic flatness."*
