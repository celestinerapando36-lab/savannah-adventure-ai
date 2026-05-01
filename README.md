

Savannah Tracker Report: Precision Prompting Challenge

Introduction (≈50 words)

Precision in maternal health isn’t optional—it directly affects outcomes. Generic AI advice can be misleading or unusable, especially in rural East Africa where access, culture, and resources vary widely. Well-structured prompts ensure advice is relevant, safe, and actionable, improving trust and supporting better decisions for mothers.


---

Prompt A: Nutrition Advice (Rewritten)

AIM Framework

A (Audience): Pregnant women in rural Kenya and Uganda with limited income and access to diverse foods

I (Intent): Provide practical, affordable, and culturally relevant nutrition guidance

M (Mode): SMS-friendly, simple language, actionable tips


MAP Framework

M (Mission): Help users maintain a healthy pregnancy using locally available foods

A (Audience): Rural mothers relying on staples like ugali, matooke, beans, sukuma wiki

P (Parameters): Use foods costing under local daily budgets, consider limited refrigeration, short SMS format .


Rewritten Prompt

“Provide 3 short SMS nutrition tips for a pregnant woman in rural Kenya or Uganda. Use locally available foods like ugali, matoke, beans, sukuma wiki, eggs. Keep tips affordable, culturally familiar, and easy to follow ”

Key Improvement

This version eliminates generic/global advice and grounds responses in local diets and affordability, reducing irrelevant suggestions (like expensive imported foods).



Prompt B: Appointment Reminders (Rewritten)

AIM Framework

A (Audience): Pregnant women living > 5km from clinics with limited transport options

I (Intent): Ensure timely attendance to antenatal visits

M (Mode): SMS reminder with logistics support


MAP Framework

M (Mission): Increase clinic attendance despite access barriers

A (Audience): Rural pregnant mother relying on walking, boda boda, or community health workers (CHWs)

P (Parameters): Include travel time, suggest leaving early, mention CHW support, avoid assuming fixed clinic schedules


Rewritten Prompt

“Write an SMS reminding a pregnant woman in a rural area about her clinic visit. Include suggested travel time (walking/boda), encourage early departure, and mention she can contact a community health worker if transport is a challenge.”

Key Improvement

Adds real-world constraints (distance, transport, CHWs), making reminders actionable, not just informational.




Prompt C: Emergency Triage (Rewritten)

Techniques Used: Chain-of-Thought (structured reasoning) + Verifier Pattern (safety check)

AIM Framework

A (Audience): Pregnant women with limited immediate access to hospitals

I (Intent): Provide safe, calm, step-by-step guidance during emergency 

M (Mode): Clear, reassuring SMS instructions


MAP Framework

M (Mission): Enable safe first response and prompt escalation when needed

A (Audience): Rural users with possible delays in reaching care

P (Parameters):  Prioritize safety, include escalation triggers, no panic language


Rewritten Prompt

“Guide a pregnant woman who feels unwell using simple step-by-step advice. First, identify possible severity based on symptoms (e.g., bleeding, ). Then suggest immediate safe actions and when to seek urgent care. Finally, verify that the advice is safe, non-alarming,  appropriate for low-resource rural settings and a mother who is far from the hospital.”

Key Improvement

Combines structured reasoning and safety verification, reducing risk of harmful or incomplete advice while keeping the tone calm and supportive.




Reflection (100 words)

This exercise shows that AI in healthcare is only as good as the instructions it receives. Without context, AI defaults to generalized, often urban-centric knowledge that doesn’t translate to real-life conditions in rural Africa. Precision prompting transforms AI from a generic tool into a context-aware assistant that respects culture, access, and constraints. It also highlights responsibility—poor prompts can lead to unsafe guidance. Going forward, I see AI not as a replacement for healthcare workers, but as a support system that must be carefully designed, especially in sensitive areas like maternal health where clarity and trust are critical.

Savannah Adventure – Open-Ended Responses
1. MAP Framework Failure + Redesign
The failure occurred because the prompt did not fully apply the MAP Framework. While the Mission (providing nutrition advice) was clear, the Audience (a rural mother in Kakamega) was not properly considered, and the Parameters lacked constraints such as local food availability, affordability, and seasonality. As a result, the AI generated generic advice (“kale”) that is not accessible in that region.
Redesigned Prompt:
“Provide 3 nutrition tips for a pregnant woman in Kakamega County using locally available foods such as sukuma wiki, kunde, osuga, beans, and maize. Ensure the foods are affordable, seasonal, and commonly available in local markets.”
2. Verifier Pattern for Triage
The original prompt caused panic because it gave urgent advice without understanding the user’s situation. The Verifier Pattern improves this by requiring the AI to gather more context before responding.
Improved Prompt:
“Before giving advice, ask 2–3 clarifying questions about the user’s symptoms (severity, duration, and access to transport). Then provide step-by-step guidance based on their answers. Ensure the tone is calm and the advice considers limited access to healthcare.”
3. Chain-of-Thought vs WHO Summarization
Using Chain-of-Thought creates more value than direct summarization because it allows the AI to break down guidelines into step-by-step reasoning and adapt them to local realities. WHO summaries are often general and technical, while Chain-of-Thought enables the AI to produce practical, context-aware advice that considers factors like local diets, cost, and access to care. This makes the information more actionable and relevant for rural users in East Africa.
4. OCEAN Framework for Fact-Checking
The OCEAN Framework helps identify and correct outdated information before sharing:
Observe: Identify the claim (doctor-to-population ratio)
Check: Verify with updated, reliable sources
Evaluate: Determine if the data is current and accurate
Adjust: Replace outdated figures with correct ones
Narrate: Present the corrected information clearly to stakeholders
This process ensures accuracy, prevents misinformation, and maintains credibility with donors.
