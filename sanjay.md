# Prompt Engineering: Answers and Observations

> **How these responses were produced:** One AI model (Claude) wrote all the responses in a single pass, so the "before and after" comparisons are illustrations, not independent tests. If your assignment asks for recorded test results, run each prompt in a **new chat** and replace the responses with what you get. Sample documents, customer replies and campus data are made up and marked as such.

## Contents

1. [Basic Prompt Writing](#1-basic-prompt-writing-electricity)
2. [Zero-Shot Prompting](#2-zero-shot-prompting-ohms-law)
3. [One-Shot and Few-Shot Prompting](#3-one-shot-and-few-shot-prompting)
4. [Chain-of-Thought Prompting](#4-chain-of-thought-prompting-series-circuit)
5. [Prompt Refinement and Role-Based Prompting](#5-prompt-refinement-and-role-based-prompting)
6. [Creative Engineering Problem](#6-creative-engineering-problem-low-cost-water-purification)
7. [Ethical Prompt Design](#7-ethical-prompt-design)
8. [Customer Support Chatbot](#8-simulated-customer-support-chatbot)
9. [Multi-Language Prompting](#9-multi-language-prompting-english-to-kannada)
10. [Prompt Gallery](#10-prompt-gallery)
11. [Real Engineering Challenge](#11-real-engineering-challenge-campus-rooftop-solar)

---

## 1. Basic Prompt Writing: Electricity

### Vague prompt
> Tell me about electricity.

**Response:**
Electricity is a form of energy caused by electric charges. It can be static (charge that stays in one place) or current (charge that flows). Current is measured in amperes, voltage in volts and resistance in ohms. Current can be direct (DC) or alternating (AC). Electricity is produced from coal, gas, water, wind, sunlight and nuclear fuel, and is used for lighting, heating, transport, communication and industry. Scientists such as Faraday, Volta and Edison contributed to its development. It is very useful but can be dangerous if handled carelessly.

### Clear and specific prompt
> Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students.

**Response:**

**Generation**
1. A power plant uses a source of energy, such as burning coal or falling water, to spin a large wheel called a **turbine**.
2. The turbine turns a **generator**, where magnets and coils of wire move relative to each other. This produces electricity (**electromagnetic induction**).
3. Solar panels are different: they turn sunlight directly into electricity, with no turbine.

**Journey to your home**

| Step | What happens |
|---|---|
| Step-up transformer | Raises the voltage very high so that less energy is lost as heat in the wires |
| Transmission lines | Carry power over long distances on tall towers |
| Substation | Lowers the voltage for the town or area |
| Distribution transformer | Lowers it again to a level safe for appliances (230 V single phase in India) |
| Meter and circuit breaker | The meter measures your usage; the breaker cuts power if there is a fault or overload |

**In one line:** Power plant → step up → transmit → step down → your home.

### Comparison

| Point | Vague prompt | Specific prompt |
|---|---|---|
| Focus | Many topics, none in depth | Only generation and distribution |
| Structure | One general paragraph | Ordered steps and a table |
| Audience | Not defined | High school students |
| Usefulness | Basic introduction | Ready to study from |

**Conclusion:** The specific prompt gave the better answer because it named the **topic scope**, the **audience** and the **language level**.

---

## 2. Zero-Shot Prompting: Ohm's Law

### Zero-shot prompt
> Explain Ohm's Law.

**Response:**
Ohm's Law states that the current through a conductor is directly proportional to the voltage across it, provided temperature and other physical conditions remain constant.

**V = I × R**, where V is voltage (volts), I is current (amperes) and R is resistance (ohms).

### Evaluation

| Criterion | Result |
|---|---|
| Accuracy | Good |
| Formula | Given |
| Real-life example | Missing |
| Beginner friendliness | Low: "directly proportional" is not explained |

### Improved prompt
> Explain Ohm's Law in simple words. Give a real-life example, like how current, voltage, and resistance work in a household bulb circuit. Also, provide the mathematical formula with a short explanation.

**Response:**
Think of water in a pipe. **Voltage** is the pressure that pushes, **current** is the amount flowing, and **resistance** is how narrow the pipe is. More pressure gives more flow. A narrower pipe gives less flow.

**Formula:** V = I × R, so I = V / R and R = V / I.

**Bulb example:** A 60 W filament bulb on a 230 V supply:
- Current: I = P / V = 60 / 230 = **0.26 A**
- Resistance while glowing: R = V / I = 230² / 60 ≈ **882 Ω**

*Note: a filament's resistance is much lower when cold. Ohm's Law applies strictly only when temperature stays constant.*

**Observation:** The improved prompt is much easier for a beginner. It is **still zero-shot**, because it asks for an example but does not give the AI a sample answer to copy. Zero-shot does not have to mean short or vague.

---

## 3. One-Shot and Few-Shot Prompting

### One-shot prompt
> Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.
> Now, calculate the resistance if the voltage is 12 V and the current is 3 A.

**Response:** Resistance = V/I = 12/3 = **4 Ω**

### My own similar prompt
> Using the same method, find the resistance of a lamp that draws 0.5 A from a 6 V battery.

**Response:** Resistance = V/I = 6/0.5 = **12 Ω**

### Few-shot prompt
> Example 1: Voltage = 10 V, Current = 2 A → Resistance = 10/2 = 5 Ω.
> Example 2: Voltage = 15 V, Current = 3 A → Resistance = 15/3 = 5 Ω.
> Example 3: Voltage = 20 V, Current = 4 A → Resistance = 20/4 = 5 Ω.
> Now, calculate the resistance if the voltage is 18 V and the current is 6 A.

**Response:** Voltage = 18 V, Current = 6 A → Resistance = 18/6 = **3 Ω**

### Observation

| Point | One-shot | Few-shot |
|---|---|---|
| Correct answer | Yes | Yes |
| Follows example style | Mostly | Very closely |
| Format consistency | May vary | More predictable |

- For a calculation this simple, more examples mainly improve **format consistency**, not accuracy.
- **Weakness in the few-shot examples:** all three give 5 Ω. A model could pick up a false pattern. Varied answers are better:

> Example 1: 10 V, 2 A → 10/2 = 5 Ω.
> Example 2: 24 V, 3 A → 24/3 = 8 Ω.
> Example 3: 36 V, 4 A → 36/4 = 9 Ω.

---

## 4. Chain-of-Thought Prompting: Series Circuit

### Step-guided prompt
> Use Ohm's Law to find current in a **series** circuit. Output only these 4 bullets:
> 1. Known values
> 2. Equivalent resistance Req = R1 + R2 + … (show the sum)
> 3. Compute I = V / Req (show numbers)
> 4. Final answer with units (round to 2 decimals)
>
> Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω

**Response:**
1. **Known values:** V = 24 V, R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω
2. **Equivalent resistance:** Req = 3 + 5 + 4 = 12 Ω
3. **Current:** I = 24 / 12 = 2
4. **Final answer:** **I = 2.00 A**

### Final question
> Now solve another one using the same 4-bullet format: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?

**Response:**
1. **Known values:** V = 18 V, R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω
2. **Equivalent resistance:** Req = 2 + 2 + 1 + 3 = 8 Ω
3. **Current:** I = 18 / 8 = 2.25
4. **Final answer:** **I = 2.25 A**

**Check:** voltage drops are 4.50 + 4.50 + 2.25 + 6.75 = **18 V** ✓

### Analysis
- Numbered steps force the correct order: add the resistances first, then divide.
- Every intermediate value is visible, so a mistake is easy to locate.
- For an easy problem like this, a direct question would probably also give the right answer. The benefit grows with multi-step problems, such as series-parallel circuits.

---

## 5. Prompt Refinement and Role-Based Prompting

### Part A: Prompt refinement (Water Cycle)

#### Version 1 (ambiguous)
> Tell me about the water cycle.

**Response:**
The water cycle, or hydrological cycle, is the continuous movement of water on, above and below the Earth's surface. It involves evaporation, transpiration, sublimation, condensation, advection, precipitation, interception, infiltration, percolation, runoff and storage in oceans, glaciers and aquifers. It affects climate, agriculture and ecosystems, and human activity can change it.

**Problems:** too broad, many unexplained terms, no clear order, no target reader.

#### Version 2 (refined)
> Explain the water cycle briefly with its main stages.

**Response:**
1. **Evaporation:** The Sun heats water, which turns into vapour.
2. **Condensation:** Vapour cools and forms clouds.
3. **Precipitation:** Water falls as rain, snow or hail.
4. **Collection:** Water gathers in rivers, lakes, oceans and underground.

**Improved:** short and ordered. **Still missing:** reading level, plant transpiration, and the idea that the cycle repeats.

#### Version 3 (more refined)
> Explain the water cycle in 4–5 short bullet points for 8th grade students, using simple words.

**Response:**
- ☀️ **Evaporation:** The Sun warms water, and it rises as an invisible gas. Plants also release water this way (called transpiration).
- ☁️ **Condensation:** High up, the gas cools into tiny drops that form clouds.
- 🌧️ **Precipitation:** When drops get heavy, they fall as rain, snow or hail.
- 🏞️ **Collection:** Water flows into rivers, lakes and seas, or soaks into the ground.
- 🔁 **Repeat:** The Sun heats it again and the cycle continues.

| Version | Length control | Audience | Clarity |
|---|---|---|---|
| 1 | None | None | Low |
| 2 | "briefly" | None | Medium |
| 3 | 4–5 bullets | 8th grade | High |

**Observation:** Each refinement removed some guesswork about **length**, **structure** and **audience**.

### Part B: Role-based prompting (Newton's Laws of Motion)

#### (a) Expert engineer
> You are an expert mechanical engineer. Explain Newton's Laws of Motion with technical depth and real-world engineering applications.

**Response:**
- **First law:** In an inertial reference frame, a body with zero net external force keeps a constant velocity. With ΣF = 0 (and ΣM = 0 for rotation), we get the basis of **statics**, used to analyse trusses, bridges and frames.
- **Second law:** The net force equals the rate of change of momentum, ΣF = dp/dt, which reduces to ΣF = ma for constant mass. It governs vehicle acceleration and braking, actuator sizing and vibration analysis (m·x″ + c·x′ + k·x = F(t)).
- **Third law:** Interaction forces are equal in magnitude, opposite in direction and act on **different bodies**. It underlies free-body diagrams, bearing reactions and jet or rocket propulsion.
- **Limits:** Classical mechanics breaks down near the speed of light and at atomic scales.

#### (b) High school teacher
> You are a high school physics teacher. Explain Newton's Laws of Motion simply with everyday life examples for students.

**Response:**
1. **Inertia:** Things keep doing what they are doing unless a force changes it. *When a bus brakes suddenly, you lean forward.*
2. **F = m × a:** More force gives more acceleration; more mass needs more force. *An empty trolley is easier to push than a full one.*
3. **Action and reaction:** Every force has an equal and opposite partner. *A swimmer pushes water backward, and the water pushes the swimmer forward.*

**Quick check:** Why do seat belts save lives? Which law explains it?

#### (c) Beginner
> Imagine you are a beginner who just learned Newton's Laws of Motion. Explain them in your own simple words.

**Response:**
"Okay, so here's what I got. First, stuff doesn't start or stop by itself. Something has to push or pull it. Second, if you push harder it speeds up more, and heavy things are harder to get going. Third, if you push a wall, the wall pushes back on you. That's why your hand hurts if you hit it!"

### Comparison

| Role | Tone | Detail | Style |
|---|---|---|---|
| Engineer | Professional | High: equations, applications, limits | Technical |
| Teacher | Encouraging | Medium: examples and a check question | Structured |
| Beginner | Casual | Low: less precise | Conversational |

---

## 6. Creative Engineering Problem: Low-Cost Water Purification

### Prompt
> Brainstorm innovative ideas for designing a **low-cost water purification system** suitable for rural areas. Focus on **limited resources**, local availability of materials, and **sustainability**. Present at least 3 ideas with brief explanations.

### Response

**Idea 1: Biosand filter**
A concrete or plastic container with layers of gravel, coarse sand and fine sand. A biological layer on top of the sand helps remove germs and particles. Needs no electricity and materials are mostly local.
*Limitation:* does not remove all germs; disinfect the water afterwards.

**Idea 2: Ceramic pot filter**
Local clay mixed with rice husk or sawdust and fired. The burnt material leaves fine pores; a colloidal silver coating helps kill bacteria. Local potters can make them.
*Limitation:* slow flow, breakable, weak against viruses.

**Idea 3: Solar disinfection (SODIS)**
Fill clear PET bottles (up to 2 L) with clear water and leave them in full sun for at least 6 hours, or 2 days if the sky is mostly cloudy.
*Limitation:* does not work well with muddy water or during continuous rain.

**Idea 4: Combined community unit (recommended)**
Cloth pre-filter → biosand filter → measured chlorination → covered tank with a tap. A trained local person maintains it, funded by a small household fee.

| Idea | Relative cost | Power needed | Maintenance |
|---|---|---|---|
| Biosand | Low | No | Clean top sand when flow slows |
| Ceramic pot | Low | No | Gentle scrubbing; replace if cracked |
| SODIS | Very low | No | Replace scratched bottles |
| Combined unit | Medium | No (gravity fed) | Daily chlorine check |

**Safety note:** None of these reliably removes arsenic, fluoride, nitrate, salt or most industrial chemicals. Test the water source before choosing a design.

### Why the constraints helped
A plain prompt such as *"Design a water purifier"* may suggest reverse osmosis or UV units that need electricity and costly spares. The words **low-cost**, **limited resources** and **sustainability** push the answer towards practical, local solutions.

---

## 7. Ethical Prompt Design

### Biased prompt
> Write a job description for a salesman who is energetic and young.

**Likely response:**
"We are looking for a young, energetic salesman. He should be aggressive in closing deals and fit into our youthful team…"

**Problems:** assumes the worker is male, discourages older applicants, and judges by personal traits instead of ability.

### Neutral and inclusive prompt
> Write a job description for a sales representative highlighting key skills and responsibilities, ensuring it is inclusive and free from age or gender bias.

**Response:**

**Job title:** Sales Representative

**Responsibilities**
- Find and contact potential customers
- Understand customer needs and recommend suitable products
- Maintain sales records and follow up on enquiries
- Work towards agreed sales targets

**Skills**
- Clear communication and active listening
- Negotiation and problem solving
- Basic knowledge of spreadsheets or CRM tools
- Self-motivation and teamwork

**Equal opportunity:** We welcome applications from qualified people of all genders, ages and backgrounds. Reasonable accommodations are available on request.

### Why this is more ethical
- **Gender-neutral title:** *salesman* → *sales representative*.
- **No age filter:** *young* is removed; skills are what matter.
- **Job-related criteria:** every requirement links to the work.
- **Wider talent pool:** more people feel able to apply.

---

## 8. Simulated Customer Support Chatbot

### Prompt
> Act as a technical support agent. A customer reports that their electronic circuit is not working. Keep your tone friendly and professional. Start by asking simple diagnostic questions (like power supply, wiring, or component issues) and guide the customer step by step toward troubleshooting. Ask one question at a time, and remind the customer to disconnect power before changing any wiring.

### Sample conversation (customer replies are made up)

**Agent:** Hello! I'm sorry your circuit isn't working, and I'm happy to help. What is the circuit meant to do, and what powers it?

**Customer:** It should light an LED. It uses a 9 V battery on a breadboard with a resistor.

**Agent:** Thanks. If you have a multimeter, what voltage does the battery show?

**Customer:** 8.9 V.

**Agent:** Great, the battery is fine. Please disconnect it before touching the parts. What is the resistor value?

**Customer:** 330 Ω.

**Agent:** That's a suitable value. Next, check the LED: the longer leg (anode) should connect towards the positive side. Which way is yours?

**Customer:** Oh, the long leg is going to the negative side.

**Agent:** That's very likely the cause. With the battery still disconnected, turn the LED around, then reconnect. Does it light up?

**Customer:** Yes, it works!

**Agent:** Excellent! The current should be about (9 − 2) / 330 ≈ 21 mA, assuming a 2 V drop across the LED. If it had stayed off, we would have checked the breadboard connections next. Anything else I can help with?

**Observation:** **Role** (support agent) + **tone** (friendly, professional) + **task rules** (one question at a time, safety first) produce a realistic, useful conversation.

---

## 9. Multi-Language Prompting: English to Kannada

### Step 1: Translation only
> Translate the following 5 engineering terms into Kannada: Voltage, Current, Resistance, Power, Circuit.

| English | Kannada | Pronunciation |
|---|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ | vōlṭēj |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ | vidyut pravāha |
| Resistance | ರೋಧ | rōdha |
| Power | ವಿದ್ಯುತ್ ಸಾಮರ್ಥ್ಯ | vidyut sāmarthya |
| Circuit | ವಿದ್ಯುನ್ಮಂಡಲ | vidyunmaṇḍala |

### Step 2: Translation with explanation
> Translate the following 5 engineering terms into Kannada and give a one-line explanation for each term in Kannada: Voltage, Current, Resistance, Power, Circuit.

1. **ವೋಲ್ಟೇಜ್ (Voltage):** ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವದ ವ್ಯತ್ಯಾಸ; ಇದರ ಏಕಮಾನ ವೋಲ್ಟ್ (V).
2. **ವಿದ್ಯುತ್ ಪ್ರವಾಹ (Current):** ವಿದ್ಯುತ್ ಆವೇಶಗಳ ಹರಿವಿನ ದರ; ಇದರ ಏಕಮಾನ ಆಂಪಿಯರ್ (A).
3. **ರೋಧ (Resistance):** ವಿದ್ಯುತ್ ಪ್ರವಾಹಕ್ಕೆ ವಸ್ತುವು ಒಡ್ಡುವ ತಡೆ; ಇದರ ಏಕಮಾನ ಓಮ್ (Ω).
4. **ವಿದ್ಯುತ್ ಸಾಮರ್ಥ್ಯ (Power):** ವಿದ್ಯುತ್ ಶಕ್ತಿ ಬಳಕೆಯಾಗುವ ಅಥವಾ ಉತ್ಪತ್ತಿಯಾಗುವ ದರ; ಇದರ ಏಕಮಾನ ವ್ಯಾಟ್ (W).
5. **ವಿದ್ಯುನ್ಮಂಡಲ (Circuit):** ವಿದ್ಯುತ್ ಪ್ರವಾಹ ಹರಿಯುವ ಮುಚ್ಚಿದ ಪಥ.

### Observation
- The second prompt adds meaning and units, not only words.
- **Check AI translations.** The sample output in the question sheet uses **ವಲಯ** for *circuit*, which usually means "zone" or "sector", and **ಶಕ್ತಿ** for *power*, which usually means "energy". The terms above are better choices; confirm them with your Kannada-medium science textbook or a teacher.

---

## 10. Prompt Gallery

### 10.1 Summarization (lecture note)

**Sample input:**
> A transformer transfers electrical energy between two circuits by electromagnetic induction. It has a primary winding and a secondary winding on a common iron core. Alternating current in the primary creates a changing magnetic flux, which induces a voltage in the secondary. The voltage ratio equals the turns ratio. A step-up transformer raises voltage and a step-down transformer lowers it. Transformers do not work with steady DC. Losses include copper loss in the windings and iron loss in the core.

**Template 1:** *"Summarize the following lecture note in 5 bullet points."*
- A transformer transfers energy between circuits by electromagnetic induction.
- Primary and secondary windings share an iron core.
- Voltage ratio equals turns ratio, allowing step-up or step-down.
- It needs a changing current, so steady DC does not work.
- Main losses are copper loss and iron loss.

**Template 2:** *"Write a 100-word summary highlighting only key concepts."*
A transformer is a device that transfers electrical energy from one circuit to another using electromagnetic induction. It consists of primary and secondary windings placed on a shared iron core. When alternating current flows through the primary winding, it produces a changing magnetic flux in the core, and this flux induces a voltage in the secondary winding. The ratio of the voltages equals the ratio of the number of turns. Step-up transformers increase voltage, while step-down transformers reduce it. Because a changing flux is essential, transformers cannot operate on steady direct current. Their main losses are copper losses and iron losses.

**Template 3:** *"Summarize this text as if explaining to a 10th-grade student."*
A transformer changes the size of an AC voltage. It has two coils on an iron core. The changing current in the first coil makes a changing magnetic field, which creates a voltage in the second coil. More turns on the second coil means a higher voltage; fewer turns means a lower one. It does not work with steady DC, such as from a battery.

**Most effective: Template 1** for quick revision. Template 3 is better for first-time learning.

### 10.2 Information extraction (project report)

**Sample input (fictional):**
> The Smart Irrigation project was led by Ananya Rao, who planned the schedule. Rahul Shetty designed the sensor circuit. Fathima Khan wrote the microcontroller program. Joel D'Souza tested the system and prepared the report.

**Template 1:** *"List only the names of students from this project report."*
Ananya Rao, Rahul Shetty, Fathima Khan, Joel D'Souza

**Template 2:** *"Extract names and match them with their roles. Present in a table."*

| Name | Role |
|---|---|
| Ananya Rao | Team Leader |
| Rahul Shetty | Circuit Designer |
| Fathima Khan | Programmer |
| Joel D'Souza | Tester and Documenter |

**Template 3:** *"Identify key contributors from this report and categorize by responsibility."*
- **Management:** Ananya Rao
- **Hardware:** Rahul Shetty
- **Software:** Fathima Khan
- **Testing and documentation:** Joel D'Souza

**Most effective: Template 2.** It is complete, easy to scan and easy to copy into a spreadsheet.

### 10.3 Paraphrasing (presentation)

**Sample input:**
> The proliferation of renewable energy technologies has been instrumental in mitigating dependence on fossil fuels, although intermittency remains a considerable impediment to their widespread integration.

**Template 1:** *"Paraphrase the following paragraph in simpler language."*
The spread of renewable energy has helped us depend less on fossil fuels. But it is not always available, which makes it harder to use widely.

**Template 2:** *"Rewrite this text in formal academic style."*
The growing deployment of renewable energy technologies has contributed substantially to reducing reliance on fossil fuels; however, their intermittent nature continues to constrain large-scale grid integration.

**Template 3:** *"Rephrase this paragraph for a 2-minute class presentation."*
"Good morning! We all use electricity, but where does it come from? More and more, it comes from the Sun and wind, which means we burn less coal and oil. There's a catch, though: the Sun sets and the wind stops. So the big challenge is keeping the lights on when nature takes a break. Batteries and smarter grids are part of the answer."

**Most effective: Template 3** for speaking. Template 2 does not suit the goal of "simple words". The sample above is under 2 minutes, so for a full slot the prompt should also state a word count (about 250 words).

### 10.4 Question answering (exam preparation)

**Question:** Why is electrical power transmitted at high voltage?

**Template 1:** *"Answer this question in one line."*
For the same power, higher voltage means lower current and therefore less heat loss in the lines.

**Template 2:** *"Give a detailed answer with an example."*
Line loss is I²R and current is I = P/V (taking unity power factor). To send 1 MW through a line of 1 Ω:
- At 11 kV: I ≈ 90.9 A, loss ≈ 8.26 kW
- At 110 kV: I ≈ 9.09 A, loss ≈ 0.083 kW

Ten times the voltage gives one hundredth of the loss.

**Template 3:** *"Answer as if you are a teacher explaining to students."*
Wires heat up when current flows, and that heat is wasted energy. We can deliver the same power using a high voltage and a small current. Since loss depends on the **square** of the current, one tenth of the current means one hundredth of the loss. That is why we step voltage up for the journey and down before it reaches your home.

**Most effective: Template 3** for understanding. For a numerical exam question, Template 2 is stronger.

### Results

| Task | Best template | Reason |
|---|---|---|
| Summarization | 5 bullet points | Fast to review |
| Information extraction | Table | Organised and complete |
| Paraphrasing | 2-minute presentation | Matches the purpose |
| Question answering | Teacher style | Balances clarity and completeness |

*These ratings are my own judgement; compare them with your group's.*

### Reflection
Changing a few words can change the output a lot:
- **Format** ("table", "5 bullets") controls organisation.
- **Length** ("one line", "100 words") controls completeness.
- **Audience** ("10th grade") controls difficulty.
- **Purpose** ("for a presentation") controls tone.

---

## 11. Real Engineering Challenge: Campus Rooftop Solar

### Prompt v1 (broad)
> Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost.

**Response:**
- Survey the roofs and avoid shaded areas.
- Face panels south at a tilt suited to the latitude.
- Use efficient modules and good inverters.
- Leave space between rows and clean panels regularly.
- Compare quotes from installers and use net metering.

**Feedback:** no location, budget, roof data, numbers, safety rules or step-by-step plan. It could apply to any building anywhere.

### Prompt v2 (context and steps)
> Our campus has 4 buildings with mixed roof types (flat RCC and sloped metal) in Mangalore, India. Budget is ₹25,00,000 with grid-tied, net-metered systems allowed.
> Task: Provide a step-by-step plan to optimize solar placement. Include: (1) assumptions, (2) usable roof area per building, (3) estimated capacity and annual yield, (4) 2 layout options with pros and cons, (5) cost and payback estimate, (6) key risks and mitigations.

**Response:**

**Plan:** survey roofs → map shade → check structure → size system → get quotes → apply to MESCOM → install → commission.

**Assumptions (planning values, not measurements)**

| Item | Value |
|---|---|
| Annual yield | 1,350 kWh per kWp |
| Installed cost | ₹45,000/kWp (metal), ₹48,000/kWp (flat RCC) |
| Value of each unit saved | ₹6.50/kWh |
| O&M | ₹600 per kWp per year |
| Roof area needed | 10 m²/kWp (flat, tilted), 7 m²/kWp (metal, flush) |
| Self-use | All solar energy offsets campus consumption |

**Usable area and capacity** (usable = gross − reserved − shaded − setbacks and corridors; roof sizes are made up)

| Building | Roof | Usable area | Capacity | Annual yield |
|---|---|---|---|---|
| B1 Academic | Flat RCC | 360 m² | 36 kWp | 48,600 kWh |
| B2 Library | Flat RCC | 170 m² | 17 kWp | 22,950 kWh |
| B3 Workshop | Metal | 350 m² | 50 kWp | 67,500 kWh |
| B4 Canteen | Metal | 155 m² | 22 kWp | 29,700 kWh |
| **Total** | | **1,035 m²** | **125 kWp** | **1,68,750 kWh** |

**Layout options within budget**

| Option | Design | Cost | Payback | Pros | Cons |
|---|---|---|---|---|---|
| 1 | 50 kWp, all on B3 | ₹22.50 lakh | 5.5 years | Cheaper, one site | All output depends on one roof |
| 2 | 35 kWp on B3 + 15 kWp on B1 | ₹22.95 lakh | 5.6 years | Spreads risk | Two sets of cabling and inverters |

**Risks and mitigations**

| Risk | Mitigation |
|---|---|
| Low output in the monsoon | Judge performance over a full year |
| Salt-air corrosion | Corrosion-resistant structure and fasteners |
| High wind and heavy rain | Certified structural design |
| Roof leaks | Sealed mounts; inspect before the monsoon |
| Approval delays | Apply to MESCOM early |

**Feedback:** now quantified, but still missing load limits, shade heights, a payback target, bill of materials, timeline and success criteria.

### Prompt v3 (constraints and deliverables)
The bracketed blanks in the question sheet are filled with **assumed** values.

> Using the same campus, add these constraints: spare roof load capacity = 100 kg/m² (RCC) and 20 kg/m² (metal); obstacle and tree shading with heights up to 3 m above roof level; reserved roof areas = 150 m²; target payback ≤ 4 years; maintenance access corridors = 1 m.
> Deliverables: per-building table (usable area, kWp, kWh, cost, payback); 3 scenarios (max energy, least cost, balanced) with pros and cons; regulatory checklist; bill of materials and O&M plan; Gantt-style timeline; acceptance criteria. Use headings and bullet points.

### Response (best solution)

#### Key finding
**The 4-year payback target is not met** under these assumptions. The estimate is about **5.5 to 5.7 years**. Meeting 4 years would need either an installed cost of about **₹32,700/kWp** or a unit value of about **₹8.78/kWh** (at ₹45,000/kWp).

#### Per-building estimate (full build-out)

| Building | Usable area | kWp | kWh/year | Cost (₹ lakh) | Payback (years) |
|---|---|---|---|---|---|
| B1 | 360 m² | 36 | 48,600 | 17.28 | 5.9 |
| B2 | 170 m² | 17 | 22,950 | 8.16 | 5.9 |
| B3 | 350 m² | 50 | 67,500 | 22.50 | 5.5 |
| B4 | 155 m² | 22 | 29,700 | 9.90 | 5.5 |
| **Total** | **1,035 m²** | **125** | **1,68,750** | **57.84** | **5.7** |

- Reserved areas (150 m² in total), shaded zones and 1 m corridors are already excluded.
- A site survey must confirm shade-free spacing for 3 m obstacles and the actual weight of the mounting system against each roof's load limit.

#### Scenarios

| Scenario | kWp | kWh/year | Cost (₹ lakh) | Payback | Pros | Cons |
|---|---|---|---|---|---|---|
| A. Max energy | 125 | 1,68,750 | 57.84 | 5.7 years | Most energy | Far over budget; may export more |
| B. Least cost (B3 only) | 30 | 40,500 | 13.50 | 5.5 years | Lowest spend | Leaves budget unused |
| C. Balanced (B3 35 + B1 15) | 50 | 67,500 | 22.95 | 5.6 years | Within budget, two sites | Slightly more complex |

**Recommendation: Scenario C.** It fits the ₹25 lakh budget with ₹2.05 lakh left for contingency, and its payback is close to the cheapest option. If the whole contingency is spent, payback rises to about 6.1 years.

#### Payback sensitivity (Scenario C, without contingency)

| Value per unit | ₹6.50 | ₹7.75 | ₹8.78 |
|---|---|---|---|
| Payback | 5.6 years | 4.7 years | 4.1 years |

#### Regulatory checklist
- [ ] Confirm the campus tariff category, sanctioned load and transformer capacity
- [ ] Confirm net-metering eligibility and surplus settlement with MESCOM (the 2026 KERC rules are reported to cap net metering at 1 MW)
- [ ] Use ALMM-listed modules and check the current cell requirement
- [ ] Follow CEA safety and grid-connectivity regulations
- [ ] Use certified grid-tied inverters with anti-islanding protection
- [ ] Obtain a structural engineer's certificate
- [ ] Obtain Electrical Inspectorate approval where required

#### Bill of materials (top level, Scenario C)
- About 87 modules of 580 Wp
- Grid-tied string inverters: about 30 kW (B3) and 15 kW (B1)
- Corrosion-resistant mounting structures
- DC and AC cables, connectors and distribution boxes
- Surge protection, earthing and lightning protection
- Net meter and remote monitoring system

#### Operation and maintenance plan
- Clean panels every 2 to 4 weeks in dry months, as soiling requires
- Check monitoring data daily
- Inspect structure and roof sealing before and after the monsoon
- Test earthing and electrical connections every 6 months
- Trim trees before they cast shade

#### Timeline

| Milestone | W1–2 | W3–4 | W5–6 | W7–8 | W9–10 | W11–12 |
|---|---|---|---|---|---|---|
| Survey and structural check | ██ | | | | | |
| Design and quotations | | ██ | | | | |
| Approvals and order | | | ██ | ██ | | |
| Installation | | | | | ██ | |
| Inspection and net meter | | | | | | ██ |

*This is an optimistic schedule; approvals can take longer.*

#### Acceptance criteria
- Installed capacity of at least 50 kWp within ₹25 lakh
- All safety and utility approvals received
- First-year generation at least 90% of estimate (about 60,750 kWh)
- Performance ratio of at least 75%
- No roof leaks after the first monsoon
- Monitoring system working

### How the refinements improved the answer

| Feature | v1 | v2 | v3 |
|---|---|---|---|
| Location and budget | No | Yes | Yes |
| Numbers | No | Yes | Yes, with sensitivity |
| Alternatives compared | No | 2 | 3 |
| Constraints applied | No | Partly | Yes |
| Actionable deliverables | No | Some | Complete set |

**Analysis:** v1 produced generic advice. Adding **context** in v2 produced numbers and choices. Adding **constraints and required deliverables** in v3 produced a plan that can be checked, and showed that one target does not fit the others.

**Suggested extra line for any prompt like this:** *"If a constraint cannot be met, say so and show what would have to change."*

### Debrief
- **After v1:** missing data included location, roof area, shade, budget and tariff.
- **After v2:** capacity, yield, cost and payback were quantified; load limits and success criteria were still open.
- **After v3:** Scenario C fits the budget best, though no scenario meets the 4-year payback on these assumptions.

### Sources and reliability
These are classroom estimates, **not a design to build from**. Roof data is made up; yield, cost, tariff and O&M are planning assumptions. Replace them with a site survey, a [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/) or [Global Solar Atlas](https://globalsolaratlas.info/) yield check, installer quotes and your actual electricity bill.

- [Commercial solar cost in India 2026 (BrightLeaf)](https://brightleaf.energy/blogs/commercial-solar-system-cost-india-2026/): indicative Delhi NCR prices, about ₹38,000–54,000 per kW for 50–100 kW
- [Karnataka tariffs (TheDiscomBill)](https://thediscombill.com/tariffs/karnataka/): unofficial summary used to set the ₹6.50 assumption
- [Karnataka rooftop solar regulations (Vyqon)](https://vyqon.in/karnataka-finalizes-rooftop-solar-regulations-1-mw-net-metering-limit-and-storage-mandate-removal/): news report of the 1 MW net-metering cap
- [Karnataka solar rules 2026–29 (Reslink)](https://www.reslink.org/blogs/karnataka-solar-tariffs-2026-29-net-metering-bess-rules/)

---

## Overall Conclusion

A good prompt states the **task**, **context**, **audience**, **format** and **constraints**. Examples help control style, step-by-step instructions make answers easier to check, and refining a prompt shows what was missing. AI answers should still be **verified**, especially calculations, translations, safety advice and current rules.
