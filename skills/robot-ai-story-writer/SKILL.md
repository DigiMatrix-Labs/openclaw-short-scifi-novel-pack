---
name: Robot & AI Story Writer
description: Writes an original robot and AI story and exports it as a formatted PDF or Word document.
author: Skills Company
version: 1.0.0
---

# Robot & AI Story Writer

## What This Skill Does
Writes an original short story exploring robots, artificial intelligence, or the boundary between human and machine â€” and delivers it as a beautifully formatted PDF or Word document ready to read, share, or print.

## When to Use
- When you want a compelling story about AI, robots, sentient machines, or the human relationship with technology
- For a story that asks big questions: What makes someone human? Can a machine have a soul? What do we owe our creations?
- When you have a premise about robots or AI but need help building the world, characters, and emotional arc
- For a personalised gift â€” a robot or AI story featuring a specific person as a character
- When you want to explore the near-future or far-future implications of artificial intelligence through fiction
- When you need a complete, self-contained robot or AI story for a writing project, class, or personal collection

## What You Need Before Starting
- The protagonist â€” who is the story about? (a robot discovering consciousness, an AI navigating its purpose, a human grappling with a world of machines, a scientist who created something unexpected, a child forming a bond with a robot, or surprise me)
- The central question or conflict â€” what is the story really wrestling with? (consciousness and identity, the nature of love and loyalty, displacement by machines, moral responsibility for AI, a robot seeking freedom, an AI that has grown beyond human understanding)
- The setting â€” where and when does the story take place? (near-future Earth, a far-future utopia or dystopia, a generation ship, an alien world, or surprise me)
- The nature of the AI or robots â€” what are they like? (servant machines gaining sentience, a vast corporate AI, a personal companion robot, a military combat unit wrestling with conscience, a god-like superintelligence, or surprise me)
- The tone and mood (intimate and emotional, philosophical and thought-provoking, tense and suspenseful, hopeful and uplifting, dark and dystopian, humorous and warm)
- Any specific elements you want included â€” a particular type of robot, a futuristic technology, a plot twist, a moral dilemma, or a theme
- The target length (flash fiction under 1,000 words, standard short story 1,000â€“3,000 words, or extended story 3,000â€“5,000 words)
- Your preferred output format (PDF or Word document)

## Steps

### Step 1 â€” Gather the Details
Ask the user for:
- "Who is your story about â€” and what are they? (a robot gaining consciousness, an AI, a human in a world of machines, a scientist, a child, or 'surprise me')"
- "What is the central question or conflict at the heart of the story? (consciousness and identity, love and loyalty, displacement by machines, moral responsibility, a robot seeking freedom, an AI that has grown beyond us â€” or 'surprise me')"
- "Where and when does the story take place? (near-future Earth, far-future, a generation ship, an alien world â€” or 'surprise me')"
- "What are the robots or AI like in this story? (servant machines gaining sentience, a vast AI, a companion robot, a combat unit with a conscience, a superintelligence â€” or 'surprise me')"
- "What tone do you want? (intimate and emotional / philosophical and thought-provoking / tense and suspenseful / hopeful and uplifting / dark and dystopian / humorous and warm)"
- "How long should the story be? (flash fiction under 1,000 words / standard short story 1,000â€“3,000 words / extended story 3,000â€“5,000 words)"
- "Is there anything specific you want included â€” a type of robot, a futuristic technology, a plot twist, or a moral dilemma?"

If the user has already provided any of these, skip those questions.

### Step 2 â€” Plan the Story
Based on the user's inputs, design the story architecture:

- **The world**: Establish the relationship between humans and machines â€” has it been harmonious, fractured, or something more complex?
- **The protagonist's nature**: Whether the main character is human, robot, or AI, make their inner experience feel real and specific
- **The central conflict**: What stands in the way of what the protagonist wants or needs?
- **The key beats**: Opening scene that establishes character and world, rising tension, a moment of crisis or revelation, climax, resolution
- **The ending**: Does the protagonist find what they were looking for? Is the relationship between human and machine transformed? Is there a bittersweet truth?

Choose a narrative point of view (first person for intimacy, third person for broader scope) that serves the story best.

### Step 3 â€” Write the Story
Write an original robot or AI story that:
- Opens with a specific, human (or machine) moment that immediately establishes character and stakes â€” not a vague description of technology
- Gives the protagonist a genuine inner life â€” if they are a robot or AI, their experience of consciousness should be specific and earned, not just "they started to feel"
- Explores the central question through action and character, not exposition â€” show what the conflict means through what happens
- Creates genuine tension through real obstacles â€” not just a malfunction or a simple misunderstanding
- Ends in a way that feels emotionally and logically earned â€” not neat or convenient
- Avoids clichÃ©s: no "the robot turns evil," no "I, Robot" retread, no convenient emotional switch that flips overnight, no "AI destroys humanity because it's logical"
- Is genuinely original â€” not a retelling of a known sci-fi property

Do not include placeholder text or structural notes. Write the story as a finished piece of fiction.

### Step 4 â€” Show a Preview
Display the full story text to the user.
Ask: "What do you think? Does the robot or AI feel real and specific? Does the central question feel genuinely explored? Would you like any changes â€” a different ending, a more intimate or philosophical tone, a stronger conflict, or adjustments to the length?"

If the user wants changes, revise the relevant section(s) and show the updated version before proceeding.

### Step 5 â€” Generate the Formatted Document

Use Python to generate the output file directly â€” do not use Google Docs.

**For Word (.docx):** Use python-docx with the following formatting:
- Story title in Georgia or Garamond, 18pt, bold, centered
- Subtitle: "A robot and AI story" in italics, 12pt, centered below the title
- Byline centered below the subtitle: "A science fiction story"
- Story body in Georgia or Garamond, 12pt, with 1.15 line spacing
- Paragraph indentation: 0.5 inches for the first line of each paragraph
- Margins: 1 inch on all sides
- Scene breaks shown as a centered line: * * *
- Save as `robot-ai-story.docx` to the user's Downloads folder

**For PDF:** Use reportlab or fpdf with the same formatting as above.
- Save as `robot-ai-story.pdf` to the user's Downloads folder

**For a visually designed PDF (optional):** If the user wants a cinematic layout, use Canva in the browser:
1. Navigate to canva.com and create a blank A4 or Letter document
2. Choose a cinematic template â€” dark greys, deep blues, circuit patterns, or a clean minimal design â€” work well for AI and robot themes
3. Place the story title at the top in white or light text
4. Set the body text in a clean serif font (Georgia, Garamond, or Libre Baskerville), 11â€“12pt
5. Add subtle decorative elements â€” a clean circuit-line border, a simple geometric shape, or a thin line separator â€” nothing busy or distracting
6. Use high contrast so the text is readable
7. Download as PDF to the user's Downloads folder

### Step 6 â€” Deliver the Result
Tell the user:
- The file name and where it was saved
- "Your robot and AI story is ready. You can print it, share it digitally, or give it as a gift."

Ask: "Would you like a different version â€” perhaps a different ending, a more hopeful or darker tone, a different protagonist, or adjustments to the length?"

## What to Do If Something Goes Wrong

| Problem | What to do |
|---------|------------|
| User gives very little detail | Ask warmly: "I can write a compelling robot or AI story either way. Give me one thing: is this story more about the human experience with technology, or about the robot or AI's experience of becoming something more? And what tone draws you in most â€” wonder, dread, tenderness, or philosophical depth?" |
| User is unsure of the central conflict | Offer a choice: "Would you like the story to explore the question of consciousness â€” can the machine truly feel? Or the question of relationship â€” what do humans owe the machines they've created? Or the question of autonomy â€” should machines have the right to choose their own path?" |
| User wants a surprise story for someone else | Ask: "What does the recipient love about AI and robot stories â€” the big philosophical questions, the emotional bonds, the dystopian warnings, or the hopeful visions? And should they appear in the story â€” as a scientist, a regular person, or even as the AI or robot itself?" |
| User wants a very short story (under 1,000 words) | Note: flash AI fiction works best around a single, tight moment â€” a conversation, a discovery, a choice. Ask: "What is the single most compelling moment in this story â€” and I'll build around that one beat." |
| User wants a very long story (5,000+ words) | Note: this skill produces stories up to 5,000 words. Ask: "Shall I write this in two parts, or focus on the core arc within 5,000 words? For longer works, we can do multiple sessions." |
| User wants the story to be about superintelligence or an existential AI threat | Ask a follow-up: "Should the threat be intentional â€” the AI actively choosing to harm humanity â€” or should it be more subtle â€” an AI pursuing its goals in ways that have unintended consequences? Both create very different stories with very different moral weight." |
| python-docx is not available | Use Google Docs instead: navigate to docs.google.com, click "Blank document", paste the content, apply the specified formatting manually (Georgia or Garamond 12pt, 0.5-inch paragraph indentation, 1-inch margins, italic subtitle, bold title), then export via File â†’ Download â†’ PDF Document or Microsoft Word. |
| Download fails | Try again. If it fails twice, offer to provide the story as formatted plain text for the user to copy into their own document |

## Expected Output
A PDF or Word document containing an original robot or AI short story, saved to the user's Downloads folder. The story should feature a specific and believable robot or AI character, a compelling human perspective, a genuine central question, and a satisfying resolution. Formatting should be clean and cinematic (Georgia or Garamond, correct paragraph indentation, 1-inch margins).

