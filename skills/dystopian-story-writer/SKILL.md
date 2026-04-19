---
name: Dystopian Story Writer
description: Writes an original dystopian story and exports it as a formatted PDF or Word document.
author: Skills Company
version: 1.0.0
---

# Dystopian Story Writer

## What This Skill Does
Writes an original dystopian short story and delivers it as a beautifully formatted PDF or Word document ready to read, share, or print.

## When to Use
- When you want a story set in a dark future â€” a world where authority has collapsed, technology controls the masses, or society has fractured into factions
- For a story featuring surveillance, rebellion, resistance fighters, enforcers, wasteland survivors, or the last free people
- When you have a dystopian premise but need help building the world, characters, and plot
- For a personalised gift â€” a dystopian story featuring a specific person as a character
- When you want to explore the dark side of the future: authoritarian control, environmental collapse, AI domination, or social breakdown
- When you need a complete, self-contained dystopian story for a writing project, class, or personal collection

## What You Need Before Starting
- The type of dystopia â€” what kind of broken world does the story portray? (surveillance state, post-collapse wasteland, corporate control, AI domination, environmental ruin, fractured factions, or surprise me)
- The main character â€” who is at the centre of the resistance, survival, or rebellion? (a lone survivor, a resistance fighter, a citizen slowly waking up, an enforcer with a crisis of conscience, or surprise me)
- The central conflict â€” what is the character fighting against, what stands in their way, and what happens if they fail? (oppression, surveillance, resource scarcity, an authoritarian regime, or surprise me)
- The tone and mood â€” the feeling of the story (bleak and oppressive, tense and conspiratorial, defiant and hopeful, gritty and violent, or darkly ironic)
- Any specific elements you want included â€” a particular type of technology, a faction or regime, a symbol, a plot twist, or a theme to explore
- The target length (flash fiction under 1,000 words, standard short story 1,000â€“3,000 words, or extended story 3,000â€“5,000 words)
- Your preferred output format (PDF or Word document)

## Steps

### Step 1 â€” Gather the Details
Ask the user for:
- "What type of world is this? (surveillance state / post-collapse wasteland / corporate control / AI domination / environmental ruin / fractured factions â€” or say 'surprise me with the world')"
- "Who is your main character? Give me a name, role, and one sentence about their situation."
- "What are they fighting against or trying to survive? What happens if they fail?"
- "What tone do you want? (bleak and oppressive / tense and conspiratorial / defiant and hopeful / gritty and violent / darkly ironic)"
- "How long should the story be? (flash fiction under 1,000 words / standard short story 1,000â€“3,000 words / extended story 3,000â€“5,000 words)"
- "Is there anything specific you want included â€” a type of technology, a faction, a symbol, a plot twist, or a theme?"

If the user has already provided any of these, skip those questions.

### Step 2 â€” Plan the Story
Based on the user's inputs, design the story architecture:

- **The world**: Establish the dystopia â€” a city under surveillance, a wasteland of survivors, a factory-society where AI runs everything, or a world divided into warring factions. Make it feel real, oppressive, and lived-in.
- **The resistance or survival goal**: Define what the character wants to achieve and why it matters
- **The obstacle**: What stands in their way â€” an authoritarian regime, a surveillance system, rival factions, resource scarcity, or their own fear
- **The key beats**: Opening scene, rising tension, turning point, climax, resolution
- **The ending**: Escape, sacrifice, rebellion, survival, or an unexpected twist

Choose a narrative point of view (first person for intimacy, third person limited or omniscient for scope) that serves the story best.

### Step 3 â€” Write the Story
Write an original dystopian story that:
- Opens with a hook â€” an immediate problem, a moment of oppression, a discovery, or an act of resistance that pulls the reader into the broken world
- Establishes the dystopia within the first few paragraphs â€” the reader should feel the weight of the world, whether through setting, dialogue, or action
- Gives the main character a clear motivation and meaningful obstacles
- Builds the world through action and sensory detail â€” not lengthy exposition
- Includes moments of tension, horror, or defiance that feel earned â€” not gratuitous
- Delivers a climax that feels decisive and satisfying
- Ends in a way that feels earned â€” triumphant, tragic, ambiguous, or defiant
- Avoids clichÃ©s: "Big Brother is watching," generic "the government is evil," convenient rebellions that spring up overnight
- Is genuinely original â€” not a retelling of a known dystopian property

Do not include placeholder text or structural notes. Write the story as a finished piece of fiction.

### Step 4 â€” Show a Preview
Display the full story text to the user.
Ask: "What do you think? Does the world feel oppressive and real? Does your character feel like someone worth rooting for? Would you like any changes â€” a different ending, a darker tone, more tension, or adjustments to the length?"

If the user wants changes, revise the relevant section(s) and show the updated version before proceeding.

### Step 5 â€” Generate the Formatted Document

Use Python to generate the output file directly â€” do not use Google Docs.

**For Word (.docx):** Use python-docx with the following formatting:
- Story title in Georgia or Garamond, 18pt, bold, centered
- Subtitle or genre tag (if applicable) in italics, 12pt, centered below the title
- Byline centered below the subtitle: "A dystopian story"
- Story body in Georgia or Garamond, 12pt, with 1.15 line spacing
- Paragraph indentation: 0.5 inches for the first line of each paragraph
- Margins: 1 inch on all sides
- Optional: chapter or section headings in Georgia, 14pt, bold, left-aligned
- Scene breaks shown as a centered line: * * *
- Save as `dystopian-story.docx` to the user's Downloads folder

**For PDF:** Use reportlab or fpdf with the same formatting as above.
- Save as `dystopian-story.pdf` to the user's Downloads folder

**For a visually designed PDF (optional):** If the user wants a cinematic layout, use Canva in the browser:
1. Navigate to canva.com and create a blank A4 or Letter document
2. Choose a dark, gritty template â€” black, charcoal gray, or deep red backgrounds work well for dystopian themes
3. Place the story title and byline at the top in white or light text
4. Set the body text in a clean serif font (Georgia, Garamond, or Libre Baskerville), 11â€“12pt
5. Add subtle decorative elements â€” a thin border, a barcode or surveillance symbol, a broken line separator â€” nothing busy or distracting
6. Use high contrast so the text is readable against the dark background
7. Download as PDF to the user's Downloads folder

### Step 6 â€” Deliver the Result
Tell the user:
- The file name and where it was saved
- "Your dystopian story is ready. You can print it, share it digitally, or give it as a gift."

Ask: "Would you like a different version â€” a bleaker ending, a stronger rebellion arc, a different type of dystopia, or adjustments to the length?"

## What to Do If Something Goes Wrong

| Problem | What to do |
|---------|------------|
| User gives very little detail | Ask warmly: "I can write a compelling dystopia either way. Give me one thing: who is your main character â€” even just a name and one trait? And what kind of world scares you most â€” surveillance, collapse, machines, or something else? Or shall I choose?" |
| User is unsure of the dystopia type | Offer a choice: "Would you like a story set under a surveillance state, in a post-collapse wasteland, in a corporate-controlled city, under AI rule, in a world divided into factions, or in an environmentally ruined world? Or shall I pick a setting that creates good tension?" |
| User wants a surprise story for someone else | Ask: "What does the recipient find most compelling about dystopian stories â€” rebellion, survival, dark irony, the fall of civilization? And is there someone they should play â€” a rebel, a survivor, a citizen waking up to the truth? Even a small detail helps me write something that feels made for them." |
| User wants a very short story (under 1,000 words) | Note: flash dystopian fiction works best around a single, tight moment â€” a discovery, a betrayal, a small act of defiance. Ask: "What is the single most compelling moment â€” and I'll build the story around that one beat." |
| User wants a very long story (5,000+ words) | Note: this skill produces stories up to 5,000 words. Ask: "Shall I write this in two parts, or focus on the core conflict within 5,000 words? For longer works, we can do multiple sessions." |
| User wants a hopeful ending vs. bleak | Ask: "Should this story end in defiance and hope â€” or in tragic, bleak acceptance? Both are powerful. Which feels right for the story you want to tell?" |
| python-docx is not available | Use Google Docs instead: navigate to docs.google.com, click "Blank document", paste the content, apply the specified formatting manually (Georgia or Garamond 12pt, 0.5-inch paragraph indentation, 1-inch margins, italic subtitle, bold title), then export via File â†’ Download â†’ PDF Document or Microsoft Word. |
| Download fails | Try again. If it fails twice, offer to provide the story as formatted plain text for the user to copy into their own document |

## Expected Output
A PDF or Word document containing an original dystopian short story, saved to the user's Downloads folder. The story should feature a vivid, oppressive world, a compelling main character with clear goals, meaningful obstacles, and a satisfying resolution. Formatting should be clean and cinematic (Georgia or Garamond, correct paragraph indentation, 1-inch margins).

