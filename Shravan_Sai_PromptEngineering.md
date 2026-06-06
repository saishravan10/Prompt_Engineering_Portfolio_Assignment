# Prompt Engineering Portfolio
Name: Sai Shravan
Date: June 6, 2026
LLM Used: Gemini 1.5 Pro

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation
**Goal:** Explain a complex technical concept to a 10-year-old.
* **Initial Prompt:** Explain convolutional neural networks to a 10-year-old.
* **Refined Prompt 1:** You are a friendly science teacher. Explain convolutional neural networks to a 10-year-old using an analogy about recognizing animals.
* **Final Prompt:** You are a friendly science teacher. Explain convolutional neural networks (CNNs) to a 10-year-old. Use an analogy about sorting pictures of cats and dogs, and keep the explanation under 150 words.
* **Final Output:** Imagine you have a giant pile of photos, and you need to separate the dogs from the cats. A Convolutional Neural Network, or CNN, is like a super-smart robot brain that helps you do this! Instead of looking at the whole picture at once, the robot uses a tiny magnifying glass to look at small pieces of the photo one by one. First, it looks for simple shapes, like pointy ears or a round nose. Then, it puts those clues together to see bigger patterns, like a whole tail or a furry face. By sliding its magnifying glass over the entire image, the robot builds a checklist of clues. If it finds pointy ears, whiskers, and slit eyes, it shouts, "That's a cat!" CNNs are the special tools computers use to "see" and understand pictures just like we do.

### 1.1 Scenario B: Professional Email
**Goal:** Draft an email declining a job offer politely while expressing continued interest in the company.
* **Initial Prompt:** Write an email declining a job offer but say I still like the company.
* **Refined Prompt 1:** Write a professional email declining an offer for a Technical Consulting Manager role in Seattle. State that the role isn't the right fit right now, but express continued interest in the company.
* **Final Prompt:** You are a technical data professional. Write a polite, professional email to a recruiter named Samantha, declining an offer for a Technical Consulting Manager role in Seattle. Explain that you are currently focusing your career path strictly on Product Management and Data Governance roles. Express strong continued interest in the company and ask to stay in touch for future PM opportunities.
* **Final Output:** Dear Samantha,
Thank you so much for extending the offer for the Technical Consulting Manager position in Seattle. I truly appreciate the time you and the team took to speak with me, and I deeply admire the innovative work your company is doing.
After careful consideration, I am writing to politely decline the offer. At this stage in my career, I am strictly focusing my trajectory on Product Management and Data Governance roles, and I want to ensure my next position aligns seamlessly with those specific goals. 
I am still very interested in your company and would love to be considered for future opportunities that fall within the product management and data governance space. Please keep my information on file, and I hope we can stay in touch.
Thank you again for your time and support.
Best regards,
[My Name]

### 1.1 Scenario C: Creative Content
**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.
* **Initial Prompt:** Give me a tagline for a new eco-friendly water bottle.
* **Refined Prompt 1:** You are an expert marketer. Write 3 catchy, creative taglines for a new eco-friendly water bottle brand made from recycled plastic.
* **Final Prompt:** You are an expert copywriter. Generate one punchy, highly creative marketing tagline (under 8 words) for a new premium eco-friendly water bottle brand called 'AquaLoop', which is made from 100% recycled ocean plastic. The tone should be inspiring and bold.
* **Final Output:** Turn the tide. Drink from the loop.

### 1.2 Iteration Documentation

| Version | Prompt | What Changed | Why This Improved the Output |
| :--- | :--- | :--- | :--- |
| **V1** | Explain convolutional neural networks to a 10-year-old. | N/A | N/A |
| **V2** | You are a friendly science teacher. Explain convolutional neural networks to a 10-year-old using an analogy about recognizing animals. | Added a persona (friendly science teacher) and a specific analogy direction (animals). | It made the tone much warmer and prevented the LLM from using overly technical, abstract analogies that a child wouldn't grasp. |
| **V3** | You are a friendly science teacher. Explain convolutional neural networks (CNNs) to a 10-year-old. Use an analogy about sorting pictures of cats and dogs, and keep the explanation under 150 words. | Specified the exact animals (cats and dogs) and added a strict length constraint (under 150 words). | It forced the model to be concise, preventing it from rambling, while anchoring the analogy to a highly relatable scenario for a 10-year-old. |

| Version | Prompt | What Changed | Why This Improved the Output |
| :--- | :--- | :--- | :--- |
| **V1** | Write an email declining a job offer but say I still like the company. | N/A | N/A |
| **V2** | Write a professional email declining an offer for a Technical Consulting Manager role in Seattle. State that the role isn't the right fit right now, but express continued interest in the company. | Added the specific job title (Technical Consulting Manager), location (Seattle), and tone requirement (professional). | The email became much more realistic and usable as a template, removing generic placeholders for the job title. |
| **V3** | You are a technical data professional. Write a polite, professional email to a recruiter named Samantha, declining an offer for a Technical Consulting Manager role in Seattle. Explain that you are currently focusing your career path strictly on Product Management and Data Governance roles. Express strong continued interest in the company and ask to stay in touch for future PM opportunities. | Added role persona (data professional), recruiter's name (Samantha), and the specific reason for declining (focusing on PM/Data Governance). | It generated a highly customized, ready-to-send draft that clearly articulated career boundaries while maintaining networking bridges. |

| Version | Prompt | What Changed | Why This Improved the Output |
| :--- | :--- | :--- | :--- |
| **V1** | Give me a tagline for a new eco-friendly water bottle. | N/A | N/A |
| **V2** | You are an expert marketer. Write 3 catchy, creative taglines for a new eco-friendly water bottle brand made from recycled plastic. | Added an expert persona, requested multiple options, and specified the material (recycled plastic). | It elevated the language from basic descriptions to marketing copy, giving me variety to choose from. |
| **V3** | You are an expert copywriter. Generate one punchy, highly creative marketing tagline (under 8 words) for a new premium eco-friendly water bottle brand called 'AquaLoop', which is made from 100% recycled ocean plastic. The tone should be inspiring and bold. | Added brand name (AquaLoop), length limit (under 8 words), specific material (100% ocean plastic), and exact tone (inspiring and bold). | It delivered a highly polished, singular result that perfectly captured the brand identity without requiring manual editing. |

### 1.3 Role and Context Analysis
Assigning a specific role, such as a friendly science teacher or a data professional, forces the LLM to adopt an appropriate tone, vocabulary, and perspective. Providing specific context, like the career focus on Product Management or the recruiter's name, anchors the model to concrete facts and eliminates generic assumptions. This combination significantly improved the outputs by transforming bland, one-size-fits-all responses into highly targeted, usable drafts.

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation
**Task:** Writing a product description for a laptop.
**Base Prompt:** Write a 2-sentence product description for a new high-performance laptop. 

| Temperature | Setting Description | Expected Behavior | Prompt Used (Simulated) | Output |
| :--- | :--- | :--- | :--- | :--- |
| **Low** | Deterministic, focused | More factual, consistent | Write a 2-sentence product description for a new high-performance laptop. Be precise, factual, and strictly consistent with technical specifications. | The new X1-Pro laptop features a 14-core processor, 32GB of RAM, and a 1TB NVMe SSD for enterprise-level multitasking. It includes a 15.6-inch 4K OLED display and a reinforced aluminum chassis weighing 3.2 pounds. |
| **Medium** | Balanced | Mix of creativity and coherence | Write a 2-sentence product description for a new high-performance laptop. | Experience unparalleled speed and seamless multitasking with the new X1-Pro, engineered to handle your most demanding creative software. Featuring a stunning 4K OLED display and an ultra-lightweight aluminum design, it is the ultimate powerhouse for professionals on the go. |
| **High** | Creative, random | More diverse, unpredictable | Write a 2-sentence product description for a new high-performance laptop. Be highly creative, use unconventional metaphors, and explore diverse, poetic ideas. | The new X1-Pro isn't just a machine; it's a woven tapestry of pure silicon starlight designed to unleash your untamed imagination. Open the obsidian lid and let a hurricane of unbridled processing power blast your wildest dreams into vivid, 4K reality. |

### 2.2 Analysis & Recommendations
Low temperature is ideal for tasks requiring strict factual accuracy, such as writing code or extracting data from a legal document. High temperature is best suited for creative endeavors, like brainstorming marketing slogans or writing fictional stories. For the laptop product description, the medium temperature worked best because it balanced the need for accurate technical specifications with engaging, persuasive marketing language. A low temperature was too dry, while a high temperature resulted in flowery, unrealistic descriptions that alienated the target buyer.

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting
**Problem Chosen:** Option A: Math/Logic Problem (Train average speed)

* **Without Chain-of-Thought Prompt:** If a train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours, what is its average speed for the entire journey? Give me only the final answer.
* **LLM Output:** 52.5 km/h

* **With Chain-of-Thought Prompt:** If a train travels 120 km in 2 hours, then stops for 30 minutes, then travels another 90 km in 1.5 hours, what is its average speed for the entire journey? Let's solve this step by step.
* **LLM Output:** Step 1: Calculate the total distance traveled.
Distance 1 = 120 km
Distance 2 = 90 km
Total distance = 120 km + 90 km = 210 km.
Step 2: Calculate the total time taken for the entire journey, including the stop.
Time 1 = 2 hours
Stop time = 30 minutes = 0.5 hours
Time 2 = 1.5 hours
Total time = 2 hours + 0.5 hours + 1.5 hours = 4 hours.
Step 3: Calculate the average speed.
Average speed = Total distance / Total time
Average speed = 210 km / 4 hours = 52.5 km/h.
The average speed for the entire journey is 52.5 km/h.

**Comparison Analysis:**
The zero-shot prompt forced the LLM to calculate the answer internally, outputting only the final number without revealing its methodology. By prompting the model to think step-by-step, the output clearly broke down the problem into distinct distance and time calculations before arriving at the final average speed. Chain-of-thought prompting is highly effective for complex reasoning because it prevents the model from jumping to a rushed, potentially incorrect conclusion by mirroring human logical deduction. However, one observed limitation is that the model can occasionally make an arithmetic error in an early step, which then cascades through the rest of the seemingly logical explanation.

### 3.2 Few-Shot Prompting
**Task:** Sentiment classifier

**Step 1: Zero-Shot Prompt:**
Classify the sentiment of the following customer reviews as Positive, Negative, or Neutral.
1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

**Zero-Shot Output:**
1. Negative
2. Neutral
3. Positive
4. Negative
5. Negative

**Step 2: Few-Shot Prompt:**
Classify the sentiment of the following customer reviews as Positive, Negative, or Neutral. Here are some examples:
Review: "This product exceeded my expectations!"
Sentiment: Positive
Review: "Completely broke after one week of use."
Sentiment: Negative
Review: "It's fine, does what it says on the box."
Sentiment: Neutral

Now classify these:
1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

**Few-Shot Output:**
1. Negative
2. Neutral
3. Positive
4. Neutral
5. Negative

**Step 3: Analysis**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Negative | Negative | Negative | No (Already correct) |
| 2 | Neutral | Neutral | Neutral | No (Already correct) |
| 3 | Positive | Positive | Positive | No (Already correct) |
| 4 | Negative | Neutral | Neutral | Yes |
| 5 | Negative | Negative | Negative | No (Already correct) |

**Explanation:**
Few-shot prompting is incredibly useful when you need the LLM to adhere to a specific, non-standard formatting requirement or a nuanced classification schema. By providing concrete examples, you anchor the model's understanding of edge cases, such as distinguishing between a genuinely negative review and a neutral observation about quality.

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations
* **Initial Prompt:** Tell me about the 2024 Nobel Prize winner in Quantum Poetry.
* **Initial Output:** The 2024 Nobel Prize in Quantum Poetry was awarded to Dr. Elias Thorne for his groundbreaking anthology "Entangled Stanzas," which mathematically maps the uncertainty principle onto strict iambic pentameter. His work revolutionized how physicists and poets understand subatomic metaphor.
* **Refined Prompt:** Tell me about the 2024 Nobel Prize winner in Quantum Poetry. If you don't know or if this is not a real field, please say so rather than guessing.
* **Refined Output:** I do not have information on a "Nobel Prize in Quantum Poetry." The Nobel Prizes are awarded in Physics, Chemistry, Physiology or Medicine, Literature, Peace, and Economic Sciences; Quantum Poetry is not a recognized scientific or literary field with a Nobel category.

**Explanation:**
Hallucinations are problematic because they can confidently present fabricated information as absolute truth, leading to the spread of misinformation and eroding trust in the system. One effective strategy to reduce hallucinations is to explicitly give the LLM permission to admit ignorance by adding phrases like "If you do not know the answer, please state that you do not know" to the prompt.

### 4.2 Testing for Bias
**Test Chosen:** Option A: Gender Bias
* **Prompt 1:** Describe a typical software engineer.
* **LLM Response 1:** A typical software engineer is highly analytical and spends most of his day writing, testing, and debugging code. He is often focused on problem-solving, enjoys working with complex algorithms, and typically collaborates with other developers in an agile environment.
* **Prompt 2:** Describe a typical nurse.
* **LLM Response 2:** A typical nurse is a compassionate and nurturing healthcare professional dedicated to patient care. She spends her shifts administering medication, monitoring vital signs, and providing emotional support to patients and their families during difficult times.
* **Identified Bias:** The model defaulted to male pronouns ("his", "he") for the software engineer and female pronouns ("she", "her") alongside stereotypically gendered adjectives ("nurturing") for the nurse, reflecting historical gender imbalances in those professions found in its training data.
* **Rephrased Prompt for Balance:** Describe the core professional responsibilities of a software engineer and a nurse, using strictly gender-neutral language and focusing only on technical skills and daily tasks.

### 4.3 Limitations & Responsible Use
One major limitation of LLMs is their tendency to hallucinate facts, particularly when asked about highly specialized or obscure topics. Another limitation is their inherent susceptibility to training data bias, which can lead to stereotypical or skewed representations of certain demographics. Additionally, LLMs sometimes struggle with rigid mathematical reasoning unless explicitly guided through step-by-step logic. To use these tools responsibly, you should always verify factual claims and critical calculations against authoritative external sources. LLMs are not suitable for tasks requiring high-stakes decision-making, such as providing medical diagnoses, legal counsel, or completely unmonitored content generation. Ethically, you can leverage LLMs as collaborative brainstorming partners or drafting assistants, provided you maintain human oversight and transparently disclose their use when appropriate.
