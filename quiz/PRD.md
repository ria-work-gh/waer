# Quiz Prototype PRD (Concise)

## Objective
Test if intelligent, adaptive quiz logic converts users toward purchasing a 2-3 scent wardrobe by leveraging their inputs to show pattern recognition and complementary recommendations.

## Core Flow (4 Screens + Results)

### Screen 1: Multi-Fragrance Input
**Question:** "What fragrances do you love?"

- Text input with autocomplete (26k database)
- Encourage 2-4 entries minimum
- Show pattern recognition AS they add:
  - After 2nd entry: "We're seeing a pattern—you lean toward [Ambery Florals]"
  - After 3rd: "You balance [warm spice] with [fresh citrus]"
- This teaches them about wardrobe variety while gathering data
- Extract: Full profiles for each (notes, families, concepts, intensity)

### Screen 2: Wardrobe Intent
**Question:** "How do you want to wear fragrance?"

Radio options:
- "One signature, all occasions"
- "Different scents for different moods" ← guide toward this
- "Layering—I like mixing scents"

**Logic:**
- If "one signature" → recommend 2 similar scents (backups/refills mindset)
- If "different moods" → recommend complementary opposites (day/night, subtle/bold)
- If "layering" → recommend base + accent combinations

### Screen 3: Gap Analysis
Dynamic question based on their inputs

**If their fragrances are all similar:**
"Your collection is beautifully [woody and warm]. Want to add contrast or go deeper?"
- "Give me something different" (recommend opposite profile)
- "More of what I love" (recommend adjacent scents)

**If their fragrances are diverse:**
"You already have range. What's missing?"
- Show what they DON'T have: "You're light on [fresh/aquatic] and [gourmand]. Want to fill the gap?"
- Multi-select note families they're missing

**Intelligence layer:** Use their existing fragrances to show what would create a "complete wardrobe"

### Screen 4: Context Filters
**Question:** "When do you reach for fragrance?"

- Multi-select occasions: Work, Evening, Casual, Special Events, Travel
- Intensity preference: Slider (Whisper → Statement)

**Logic:** Maps occasions to recommended scents (scent 1 for work, scent 2 for evening, scent 3 for special)

### Email Capture (Optional)
Standard email gate before results, skip option available.

## Results Screen: "Your Scent Wardrobe"

### Intelligence Display
Show you understood them:
> "Based on your love for [Gypsy Water, Santal 33, Black Opium], you're drawn to rich, woody bases with contrasting top notes—sometimes fresh (bergamot), sometimes spicy (pepper). You like fragrances that evolve."

### Wardrobe Recommendation (3 scents)
Present as a SET, not individual products:

**"Your Complete Wardrobe"**

**Scent 1: [Name]** - 94% match
- Your daily signature (work, casual)
- Like [their input] but with [unique twist]
- Notes: X, Y, Z

**Scent 2: [Name]** - 89% match
- Your evening mood (special, bold)
- Complements Scent 1—shares [base note] but adds [intensity]
- Notes: A, B, C

**Scent 3: [Name]** - 87% match
- Your fresh alternative (travel, refresh)
- Fills the gap in your collection—you don't have much [fresh/aquatic]
- Notes: D, E, F

**Wardrobe harmony:** "These three share [amber base] but express it differently—giving you versatility without clash."

### CTA
**"Build This Wardrobe"** (pre-selects all 3)
- Option to remove 1 scent (drops to duo)
- No option to buy singles—wardrobe framing only

## Sophisticated Logic Features to Prototype

### Pattern Recognition (Show Your Work)
After each fragrance input, display insights:
- "Both are [family name]—you have a strong signature preference"
- "Interesting mix: [woody] meets [floral]—you like contrast"

### Gap Identification
- "You don't have any fresh scents—want balance?"
- "All your favorites are evening-weight—add daytime?"

### Complementary Pairing
- "Scent 1 + 2 share [vanilla base] but work for different moods"
- "Scent 3 provides contrast—wear when 1 + 2 feel too heavy"

### Smart Defaults
- If all inputs are similar → recommend 1 core + 2 variations
- If inputs are diverse → recommend bridging scents
- If inputs show day/night split → recommend completion of both categories

## Testing Objectives

### Validate:
- Does showing pattern recognition build trust?
- Do users understand "wardrobe" framing vs. single purchase?
- Does gap analysis feel helpful or pushy?
- Is 3-scent default accepted or does it feel like upselling?
- Does complementary pairing logic make sense?

### Measure:
- Comprehension of wardrobe concept (>80%)
- Acceptance of 3-scent recommendation (>70%)
- Perceived personalization (>85%)
- Purchase intent for full wardrobe vs. single (preference ratio)

## Mock Data Requirements

Prepare 5 user scenarios with different input patterns:

**Scenario A:** User loves all woody ambers (Santal 33, Gypsy Water, Tam Dao)
- Show: "You have a signature—let's add range"
- Recommend: 2 woody variations + 1 fresh contrast

**Scenario B:** User loves opposites (Black Opium + Light Blue + Jo Malone Lime)
- Show: "You already have range—let's complete it"
- Recommend: Bridge scents that connect their extremes

**Scenario C:** User loves all evening/bold (Baccarat, Black Opium, Flowerbomb)
- Show: "Your collection is powerful—add versatility"
- Recommend: 1 bold variation + 2 lighter day options

**Scenario D:** User loves all fresh/aquatic (Light Blue, CK One, Acqua di Gio)
- Show: "You love freshness—let's add depth"
- Recommend: 2 fresh variations + 1 warm grounding scent

**Scenario E:** User inputs only 1 fragrance
- Show: "Tell us more to build your wardrobe" (require 2 minimum)

## Out of Scope
- Actual database integration (hard-code 30 searchable fragrances)
- Backend algorithm (manually map scenarios)
- Full kit builder (show entry point only)
- Mobile design (desktop prototype only)

## Deliverables
- Figma interactive prototype (6 screens)
- 5 pre-defined user flows with different answer patterns
- Testing script with 8 key questions
- Recommendations document post-testing

## Timeline
- Week 1: Design + build prototype
- Week 2: Test with 6-8 users + iterate

## Key Design Principles
1. **Show intelligence, don't hide it** - Make the algorithm visible and impressive
2. **Frame as wardrobe, not cart** - Language matters ("complete your collection" vs. "add to cart")
3. **Complement, don't duplicate** - Recommendations should feel like a curated set
4. **Educate while selling** - Teach them about fragrance families/notes through the process
5. **Make removal okay** - Default to 3, but allow reducing to 2 without guilt
