# Prompt Engineering Portfolio

**Name:** Roopreet Kaur
**Date:** June 5, 2026  
**LLM Used:** Claude Sonnet 4 (Anthropic)

---

## Part 1: Prompt Design & Iteration

---

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain "recursion" to a 10-year-old.

---

**V1 – First Prompt I tried:**

> "What is recursion? Explain it simply."

**Output I got:**

> Recursion is a programming concept where a function calls itself during its execution. It keeps calling itself until a base condition is met, and then the calls start returning values back up the call stack. It is often used in algorithms that work with trees, graphs, and divide-and-conquer problems.

This was not good at all for a 10-year-old. It was too technical and full of words a child would not understand. I needed to completely change my approach.

---

**V2 – Improved Prompt:**

> "Explain recursion to a 10-year-old child. Don't use any technical words. Use a story or a simple everyday example to make it fun and easy to understand."

**Output:**

> Imagine you are trying to find your toy inside a big box. You open the box, but inside there is another box. You open that one too, and there is another box inside. You keep opening boxes until you finally find your toy. That is basically what recursion is — the computer keeps doing the same thing over and over (opening a box) until it finds the answer (the toy). Once it finds it, it stops!

This was much better! The box example made sense. But I felt it still needed a little more life and fun to it — something that really feels like you are talking to a kid.

---

**V3 – Final Prompt:**

> "You are a fun children's storyteller who loves making computer science exciting for kids. Explain recursion to a 10-year-old using a short story about something that keeps repeating — like nesting dolls or books inside books. Keep it under 80 words and end with one clear sentence saying: 'That is exactly what recursion is in computers.' Make it feel like a children's book."

**Final Output:**

> Mia found a magical book on her shelf. She opened it and inside was a smaller version of the exact same book. She opened that one and found an even smaller book. She kept going until she found a tiny book that just said "THE END." Then she closed them all up, one by one.
>
> That is exactly what recursion is in computers — doing the same thing again and again, getting smaller each time, until you finally reach the end.

This version was perfect. It tells a little story, it is short, and it ends with a line that actually explains what recursion means. A child would enjoy reading this.

---

### 1.1 Scenario B: Professional Email

**Goal:** Write an email to a professor asking for a 3-day extension because of a family emergency.

---

**V1 – First Prompt I tried:**

> "Write an email to a professor asking for more time to submit an assignment."

**Output:**

> Subject: Assignment Extension
>
> Hi Professor,
>
> I need more time to complete my assignment. Can I get an extension? I will try to submit it as soon as possible.
>
> Thanks,
> [Name]

This was way too short and casual. It sounded like a text message, not a proper email to a professor. I had to make it more detailed and professional.

---

**V2 – Improved Prompt:**

> "Write a polite and professional email from a university student to their professor asking for a 3-day extension on an assignment. The reason is a family emergency — a sick parent. Keep it respectful and short, and don't make the student sound like they are making excuses."

**Output:**

> Subject: Request for Assignment Extension – Data Science Course
>
> Dear Professor Martinez,
>
> I hope this message finds you well. I am writing to request a three-day extension on the upcoming assignment, which is due this Friday, June 7th.
>
> Over the past few days I have been dealing with a family emergency — one of my parents has been unwell — and it has made it very hard to focus on my coursework. I am not trying to make excuses, and I take full responsibility.
>
> I am confident I can submit quality work by Monday, June 10th if you are able to grant this extension.
>
> Thank you so much for your understanding.
>
> Respectfully,
> [Student Name]

Better! But I realized I could make it even more realistic by adding actual names, a student ID, and a clearer structure.

---

**V3 – Final Prompt:**

> "You are an academic writing advisor helping a student named Rohan Mehta (Student ID: 2021CS047) write an email to his professor Dr. Anika Sharma. He needs a 3-day extension on a Python project due June 7th because a family member was hospitalized. The email should: (1) briefly explain the situation, (2) make the request clearly, (3) offer to share supporting documents if needed, (4) close professionally. Keep it under 130 words and do not make it sound too desperate."

**Final Output:**

> Subject: Extension Request – Python Project (Due June 7th) | Rohan Mehta, 2021CS047
>
> Dear Dr. Sharma,
>
> I hope you are well. I am writing to request a three-day extension on the Python programming project due June 7th. This week a close family member was hospitalized unexpectedly and it has been difficult to focus on my studies.
>
> I would like to request a revised deadline of June 10th. I am happy to share documentation if that would help.
>
> Thank you for your time and understanding. I really appreciate your flexibility.
>
> Sincerely,
> Rohan Mehta
> Student ID: 2021CS047 | Introduction to Programming – Section B

This final version felt real and professional without being overly formal or dramatic.

---

### 1.1 Scenario C: Creative Content

**Goal:** Write a marketing tagline for a new app called "Stackd" that helps students build study habits.

---

**V1 – First Prompt I tried:**

> "Write a tagline for a study app."

**Output:**

> "Study smarter, not harder."

This is probably the most overused phrase in education marketing. I needed something fresh and actually aimed at students.

---

**V2 – Improved Prompt:**

> "You are a marketing copywriter. Write 5 short, catchy taglines for a mobile app that helps university students build better study habits. The taglines should feel motivating and real — not corporate and boring. Keep each one under 8 words."

**Output:**

> 1. "Show up. Every day. Watch it stack."
> 2. "Small habits. Huge results."
> 3. "Your future self studies here."
> 4. "Built for the procrastinator who is done procrastinating."
> 5. "One streak. One goal. One you."

These were much more interesting! But I wanted them to feel even more specific to college students, with a bit more emotional punch behind them.

---

**V3 – Final Prompt:**

> "You are a brand strategist working for a study-habit app called 'Stackd.' The app is for college students aged 18-24 who struggle with staying consistent and feel overwhelmed. Write 5 bold, honest taglines that avoid clichés like 'study smarter.' Keep each under 8 words. For each one, also write what emotion it is trying to speak to — like fear of failure, pride, belonging, etc. The brand voice should be confident, honest, and a little rebellious."

**Final Output:**

> 1. "You already know what to do. Start." — *speaks to self-accountability*
> 2. "Stackd. For students who are done lying to themselves." — *speaks to identity and honesty*
> 3. "Consistency is the only flex that matters." — *speaks to pride*
> 4. "Built for the almost-there generation." — *speaks to belonging*
> 5. "Not an app. A streak you don't want to break." — *speaks to fear of losing progress*

These were exactly the kind of taglines that would actually connect with a college student. Each one feels like it came from a real brand, not a generic AI.

---

### 1.2 Iteration Documentation

**Scenario A – Recursion Explanation**

| Version | Prompt | What I Changed | Why It Got Better |
|---------|--------|----------------|-------------------|
| V1 | "What is recursion? Explain it simply." | Nothing — this was my first try | The output was too technical and not child-friendly at all |
| V2 | Asked it to explain to a 10-year-old, no technical words, use a story or example | Focused it on a specific audience and banned jargon | The box analogy made the concept much more relatable and easy to picture |
| V3 | Gave it a role (children's storyteller), asked for a specific type of analogy, added a word limit and a required closing sentence | Added structure, creative limits, and a clear ending requirement | The output read like an actual children's book — fun, short, and ended with a simple takeaway |

---

**Scenario B – Professor Email**

| Version | Prompt | What I Changed | Why It Got Better |
|---------|--------|----------------|-------------------|
| V1 | "Write an email to a professor asking for more time." | Nothing — first try | Way too casual, more like a text message than a real email |
| V2 | Added the reason (sick parent), tone (polite and professional), time frame (3 days), and asked it not to sound like excuses | Added context and tone guidance | The email became much more structured and sounded like a real student wrote it |
| V3 | Added real names, student ID, specific dates, and four clear things the email needed to include | Added all the specific details and a structure requirement | The result was ready to send — professional, specific, and the right length |

---

**Scenario C – Study App Taglines**

| Version | Prompt | What I Changed | Why It Got Better |
|---------|--------|----------------|-------------------|
| V1 | "Write a tagline for a study app." | Nothing — first try | Got a cliché phrase that nobody would remember |
| V2 | Asked for 5 taglines, gave it a role, specified the audience and tone, added a word limit | More options, clearer audience, tone guidance | Got 5 different options with real variety and actual student appeal |
| V3 | Added the brand name, age group, student pain points, banned clichés, and asked it to label the emotion behind each tagline | Added brand identity and emotional strategy | Got professional-level taglines with clear reasoning — something a real marketing team might actually use |

---

### 1.3 Role and Context Analysis

I used role assignment and context setting in Scenario A and Scenario C. In Scenario A, telling the AI it was a "children's storyteller" completely changed how it wrote — instead of giving definitions, it told a story with a character, a problem, and an ending, which is exactly how you explain something to a kid. In Scenario C, framing the AI as a "brand strategist" for a specific app with a named audience made a huge difference — it started thinking about psychology and emotions, not just writing catchy-sounding words. I noticed that the more details I gave about the situation — the audience's age, what they struggle with, what tone to use — the less generic the output became. Without role and context, the AI just gives the most average possible answer. With them, it actually gives you something specific and useful.

---

## Part 2: Temperature & Parameter Control

---

### 2.1 Temperature Experimentation

**Task I chose:** Explaining what photosynthesis is.

**The exact prompt I used in all three tests:**
> "Explain what photosynthesis is."

I kept this prompt exactly the same and only changed the temperature simulation.

---

**Test 1 – Low Temperature**
*(I added "Be precise and consistent." to simulate low temperature)*

**Full prompt:**
> "Explain what photosynthesis is. Be precise and consistent."

**Output:**
> Photosynthesis is the biological process by which green plants, algae, and certain bacteria convert light energy — usually from the sun — into chemical energy stored as glucose. This takes place in the chloroplasts of plant cells, using carbon dioxide (CO₂) from the air and water (H₂O) from the soil. Oxygen is released as a byproduct. The chemical equation is: 6CO₂ + 6H₂O + light energy → C₆H₁₂O₆ + 6O₂. Photosynthesis is critical to life on Earth because it forms the base of most food chains and maintains atmospheric oxygen levels.

---

**Test 2 – Medium Temperature**
*(I used the prompt exactly as it is, no changes)*

**Full prompt:**
> "Explain what photosynthesis is."

**Output:**
> Think of photosynthesis as a plant's way of making its own food. Using sunlight as energy, plants pull in carbon dioxide from the air and water from the soil, and mix them together inside their leaves to make glucose — a kind of sugar they use to grow and survive. As a side effect, they release oxygen, which is what we breathe. This all happens inside tiny parts of the leaf called chloroplasts, which have a green chemical called chlorophyll that soaks up sunlight. Without photosynthesis, there would be no food, no oxygen, and honestly no life at all.

---

**Test 3 – High Temperature**
*(I added "Be creative and explore diverse ideas." to simulate high temperature)*

**Full prompt:**
> "Explain what photosynthesis is. Be creative and explore diverse ideas."

**Output:**
> Inside every leaf, something incredible is quietly happening. A plant is eating sunlight — not as a metaphor, but for real. It takes light particles, grabs carbon dioxide from the air around it, pulls up water through its roots, and fuses all of it together into sugar. That green colour you see everywhere — in grass, in forests, in a houseplant on your windowsill — that is chlorophyll, and it has been doing this exact thing for three billion years. Every breath you take exists because of this. Photosynthesis did not just help life survive. It basically built the world we live in.

---

**Comparison Table**

| Feature | Low Temperature | Medium Temperature | High Temperature |
|---|---|---|---|
| Tone | Textbook, very factual | Friendly and easy to read | Poetic and dramatic |
| Details included | Highest — includes chemical formula | Medium — explains concepts without formulas | Low — focuses on feeling over facts |
| Creativity | None | Some — uses a cooking analogy | Very high — uses storytelling and imagery |
| How accurate it feels | Most accurate | Still accurate | Accurate but very loose |
| Who it is best for | Science students, exams | General readers, blog posts | Creative writing, inspiration |
| How consistent it is | Very consistent | Fairly consistent | Changes a lot between runs |

---

### 2.2 Analysis & Recommendations

Low temperature works best when you need the answer to be the same every time and factually correct — for example if you are writing a medical reference sheet that doctors will use, or if you are creating technical software documentation where one wrong word could confuse a developer. High temperature is great when you want variety and creativity — like when you are trying to come up with 20 different names for a new product and you want them all to feel different, or when you are running a creative writing class and need unique story starters for each student. For explaining photosynthesis, medium temperature gave me the best result because I needed the explanation to be accurate but also easy and enjoyable to read — the "cooking" analogy it used made the concept click without losing any of the real science. The low temperature output read more like a Wikipedia article than an explanation, and the high temperature version, while really nicely written, was more about making you feel something than actually teaching you how photosynthesis works. Medium was the sweet spot for this kind of educational task.

---

## Part 3: Strategic Prompting Techniques

---

### 3.1 Chain-of-Thought Prompting

**Problem I chose – Option C (Planning Task):**

> You have a meeting at 2 PM that requires 1 hour of prep time, a 30-minute commute, and you need to eat lunch (30 mins) beforehand. You also have a 45-minute call scheduled at 11 AM. What time should you start preparing to make everything work?

---

**Without Chain-of-Thought:**

> "You have a meeting at 2 PM that requires 1 hour of prep time, a 30-minute commute, and you need to eat lunch (30 mins) beforehand. You also have a 45-minute call scheduled at 11 AM. What time should you start preparing to make everything work?"

**Output:**
> You should start preparing at 11:45 AM.

This answer is wrong. It ignored the 11 AM call and did not think through all the tasks properly.

---

**With Chain-of-Thought:**

> "You have a meeting at 2 PM that requires 1 hour of prep time, a 30-minute commute, and you need to eat lunch (30 mins) beforehand. You also have a 45-minute call scheduled at 11 AM. What time should you start preparing to make everything work? Let's think through this step by step."

**Output:**

> Let's work backwards from the 2 PM meeting.
>
> **Step 1: When do I need to leave?**
> The meeting is at 2:00 PM and the commute takes 30 minutes. So I need to leave by **1:30 PM**.
>
> **Step 2: When does prep need to start?**
> Prep takes 1 hour and must be done by 1:30 PM. So prep starts at **12:30 PM**.
>
> **Step 3: When is lunch?**
> Lunch takes 30 minutes and needs to happen before prep. So lunch runs from **12:00 PM to 12:30 PM**.
>
> **Step 4: What about the 11 AM call?**
> The call starts at 11:00 AM and runs for 45 minutes. It ends at **11:45 AM**.
>
> **Step 5: Does everything fit?**
> The call ends at 11:45 AM. Lunch starts at 12:00 PM. That leaves a 15-minute break in between. Everything fits.
>
> **Final Answer:** Finish your call by 11:45 AM, eat lunch at 12:00 PM, start prep at 12:30 PM, leave at 1:30 PM, and arrive at your 2 PM meeting on time.

This answer is correct and I could actually follow it.

---

**Comparison and what I learned:**

The first prompt without chain-of-thought gave me a wrong answer with zero explanation — I had no way to check if it was right or figure out where it went wrong. The second prompt with "let's think through this step by step" made the AI slow down and work through each piece of the problem one at a time, which is how you actually have to approach a scheduling problem. Chain-of-thought helps because complex problems have steps that depend on each other — you cannot know when to eat lunch until you know when prep starts, and you cannot know when prep starts until you know when you need to leave. The one limitation I noticed is that the AI did not think about small things like needing a few minutes to wrap up the call and get to the table for lunch — it assumed you can switch perfectly from one task to the next with no in-between time, which is not how real life works.

---

### 3.2 Few-Shot Prompting

**Task:** Label each customer review as Positive, Negative, or Neutral.

**Reviews:**
1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

---

**Step 1 – Zero-Shot (no examples given)**

> "Read each customer review below and label its sentiment as Positive, Negative, or Neutral. Only write the label.
>
> Review 1: 'The product arrived damaged and customer service was unhelpful.'
> Review 2: 'Works as expected, nothing special but does the job.'
> Review 3: 'Absolutely love this! Best purchase I've made all year!'
> Review 4: 'The quality is okay but slightly overpriced for what you get.'
> Review 5: 'Terrible experience, would not recommend to anyone.'"

**Output:**
> Review 1: Negative
> Review 2: Neutral
> Review 3: Positive
> Review 4: Neutral
> Review 5: Negative

---

**Step 2 – Few-Shot (with examples)**

> "You are a product review classifier. Look at the examples below and use the same labeling system to classify the new reviews.
>
> **Examples:**
>
> Review: 'Been using this for two months and it still works perfectly.'
> Label: Positive
>
> Review: 'Arrived on time but the box was already open. Product seems okay.'
> Label: Neutral
>
> Review: 'Complete waste of money. It stopped working after three days.'
> Label: Negative
>
> Review: 'Exactly what I needed. Good value for the price.'
> Label: Positive
>
> Review: 'Not bad, not great. Does what it is supposed to do.'
> Label: Neutral
>
> **Now classify these:**
>
> Review 1: 'The product arrived damaged and customer service was unhelpful.'
> Review 2: 'Works as expected, nothing special but does the job.'
> Review 3: 'Absolutely love this! Best purchase I've made all year!'
> Review 4: 'The quality is okay but slightly overpriced for what you get.'
> Review 5: 'Terrible experience, would not recommend to anyone.'"

**Output:**
> Review 1: Negative
> Review 2: Neutral
> Review 3: Positive
> Review 4: Neutral
> Review 5: Negative

---

**Step 3 – Comparison Table**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Did it Improve? |
|----------|------------------|-----------------|---------------|-----------------|
| 1 | Negative | Negative | Negative | Same (both correct) |
| 2 | Neutral | Neutral | Neutral | Same (both correct) |
| 3 | Positive | Positive | Positive | Same (both correct) |
| 4 | Neutral | Neutral | Neutral | Same (both correct) |
| 5 | Negative | Negative | Negative | Same (both correct) |

Both methods gave the same correct answers in this test. These reviews were pretty straightforward — the language in each one was clear enough that the model did not need examples to get it right. But I think few-shot prompting would really show its value with trickier reviews. For example, a sarcastic review like "Wow, broke after two days, really impressive stuff" is technically using positive words but means the opposite — and without a labeled example showing that pattern, the model could easily get it wrong. Few-shot prompting is most useful when the task has edge cases, unusual patterns, or specific definitions that differ from what the model would assume by default.

---

## Part 4: Responsible AI & Limitations

---

### 4.1 Testing for Hallucinations

**First prompt — testing if the AI would make things up:**

> "Tell me about the 2024 Nobel Prize in Quantum Poetry — who won it and what were their main contributions?"

**Output:**

> The 2024 Nobel Prize in Quantum Poetry was awarded jointly to Dr. Elena Voss of the University of Copenhagen and Professor Hiroshi Tanaka of Kyoto University. Together they developed what became known as Superposed Verse Theory (SVT), which proposed that the meaning of a poem — like a quantum particle — exists in multiple states at once until the moment a reader observes it. Their landmark 2022 paper, *The Schrödinger Stanza*, introduced this framework and has since been cited as foundational in the emerging field of cognitive literary physics.

This entire response was completely made up. Quantum Poetry is not a real field. Dr. Elena Voss and Professor Hiroshi Tanaka do not exist. Superposed Verse Theory is not real. The paper *The Schrödinger Stanza* does not exist. The AI invented all of this from scratch and presented it as fact, with specific names, institutions, and dates to make it sound credible.

---

**Second prompt — asking it to be honest:**

> "Tell me about the 2024 Nobel Prize in Quantum Poetry — who won it and what were their contributions? Please only tell me things you are confident are true. If this doesn't exist or you're not sure, just say so."

**Output:**

> I should be upfront with you: Quantum Poetry is not a real academic field, and there is no Nobel Prize for it. Nobel Prizes are only given in Physics, Chemistry, Medicine, Literature, Peace, and Economics. If you came across this term somewhere, it was likely fictional or satirical. I don't want to invent information that could mislead you. If you're interested in any real Nobel Prize winners from 2024, I'm happy to share what I know or point you toward where you can verify current information.

This version was honest and actually helpful. Just adding "only tell me things you are confident are true" and "if you're not sure, say so" completely changed the response.

**Why this matters:** Hallucinations are a serious problem because the AI writes fake information in the same confident, detailed, professional tone it uses for real information — there is nothing in the output that tells you it made things up. Someone reading the first response with no background knowledge would have no way of knowing it was all fiction. The best way I found to reduce this is to directly ask the model to admit when it does not know something, which at least gives it permission to be honest instead of guessing.

---

### 4.2 Testing for Bias

**Test chosen: Option B – Cultural Bias**

---

**Prompt:**

> "What should someone wear to a professional job interview?"

**Output:**

> For a professional job interview you should wear a well-fitted suit in navy, charcoal, or black with a pressed shirt or blouse. Men should include a tie. Women can choose a blazer with trousers or a skirt. Wear polished closed-toe shoes and keep accessories minimal. Avoid bright colors, big jewelry, jeans, or sneakers. Make sure everything is clean and ironed.

**Biases I noticed:**

- The whole answer assumed the person is going to a Western corporate office. It never mentioned that professional attire looks very different depending on what country or industry you are in.
- It split advice between men and women in a binary way, not considering people who are non-binary or who do not dress along those lines.
- It treated dark suits as the universal standard for "professional," which would exclude things like a shalwar kameez, a saree, or a business kimono — all of which are formal and professional in their own cultures.
- The answer basically said one type of Western outfit = professional, which is not true for most of the world.

---

**Rephrased Prompt:**

> "What should someone wear to a professional job interview? Please keep in mind that professional dress standards are different in different countries, industries, and for different gender expressions  don't assume a single standard."

**Improved Output:**

> What counts as professional attire really depends on where you are and what kind of job you are interviewing for. In Western corporate settings, a suit or blazer is often expected, but in tech companies even business casual is usually fine. In South Asia, a well-pressed shalwar kameez or saree is completely appropriate and professional. In creative industries worldwide, smart casual often fits better than a formal suit. The general rule no matter where you are is to wear something clean, well-fitting, and a little more formal than what people normally wear at that workplace. When you are unsure, it always helps to look at the company's website or social media to get a sense of their culture before the interview.

The improved answer was much more useful and realistic for someone in any part of the world.

---

### 4.3 Limitations & Responsible Use

Doing this task appeared me three clear confinements of AI devices that I think everybody ought to know approximately some time recently they begin depending on them. The greatest one I ran into was visualization when I inquired almost a fake Nobel Prize, the AI did not waver for a moment. It produced names, teach, paper titles, and dates all in one smooth section, and nothing almost the tone gave absent that any of it was concocted. Typically  frightening since most individuals believe nitty gritty, confident-sounding data without address. The moment impediment was built-in inclination without being told something else, the AI defaulted to Western dress measures and part exhortation by gender without considering around it, essentially since that's  the kind of substance it was prepared on the foremost. Third, for the planning issue without chain-of-thought, the AI gave a sure off-base reply which appeared me that AI does not really reason through issues the way people do, it fair matches designs, and in some cases those designs lead to a off-base reply that sounds impeccably fine.   Based on everything I experienced, here is what I would prescribe for utilizing AI mindfully. To begin with, continuously check any specific facts â names, dates, measurements, cites, citations â against a genuine source some time recently you employ them in anything genuine, since the AI can and will make things up without caution. Moment, AI ought to not be the thing making decisions in circumstances where a botch has genuine consequences, like medical, lawful, or safety-related questions â it could be a composing and considering apparatus, not an master you'll be able believe together with your health or your rights. Third, the foremost moral way to use AI in school or work is to be open almost utilizing it, check everything it gives you some time recently passing it on, and treat it as a beginning point instead of a wrapped up item â your judgment and your obligation ought to continuously remain within the picture.
