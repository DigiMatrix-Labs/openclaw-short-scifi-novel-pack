---
name: Time Travel Story Writer
description: Writes an original time travel story and exports it as a formatted PDF or Word document.
author: Skills Company
version: 1.0.0
---

# Time Travel Story Writer

## What This Skill Does
Writes an original time travel short story and delivers it as a beautifully formatted PDF or Word document ready to read, share, or print.

## When to Use
- When you want a story that explores time travel â€” paradoxes, alternate timelines, journeys to the past or future
- For a story featuring time machines, temporal anomalies, or characters navigating through time
- When you have a time travel premise but need help building the rules, characters, and plot
- For a personalised gift â€” a time travel story featuring a specific person as a character
- When you want to explore "what if" scenarios â€” changing the past, witnessing the future, or living outside of time
- When you need a complete, self-contained time travel story for a writing project, class, or personal collection

## What You Need Before Starting
- The time travel mechanism or rule â€” how does time travel work in this story? (a machine, an accident, a natural phenomenon, or surprise me with the method)
- The direction of travel â€” past, future, or both? (ancient history, the near future, distant centuries, multiple eras)
- The main character's profile â€” who travels through time and why? (a scientist, an accidental tourist, someone trying to fix a mistake, someone fleeing the present)
- The central conflict or goal â€” what brings the character into time travel, and what goes wrong? (a mission, a paradox, a personal stakes, an unexpected consequence)
- The tone and mood â€” the feeling of the story (mind-bending and cerebral, action-driven, emotional and personal, dark and dangerous, wonder-filled)
- Any specific elements you want included â€” a particular era or event, a paradox element, a twist, a theme)
- The target length (flash fiction under 1,000 words, standard short story 1,000â€“3,000 words, or extended story 3,000â€“5,000 words)
- Your preferred output format (PDF or Word document)

## Steps

### Step 1 â€” Gather the Details
Ask the user for:
- "How does time travel work in this story? (a machine, an accident, a natural phenomenon, or 'surprise me with the method')"
- "Where does the story travel to? (ancient past, near future, distant future, multiple eras â€” or 'surprise me')"
- "Who is your main character â€” and why are they traveling through time? Give me a name, role, and one sentence about what makes them interesting."
- "What is the central conflict? What goes wrong, or what are they trying to accomplish?"
- "What tone do you want? (mind-bending and cerebral / action-driven / emotional and personal / dark and dangerous / wonder-filled)"
- "How long should the story be? (flash fiction under 1,000 words / standard short story 1,000â€“3,000 words / extended story 3,000â€“5,000 words)"
- "Is there anything specific you want included â€” a particular era or event, a paradox element, a specific twist, or a theme to explore?"

If the user has already provided any of these, skip those questions.

### Step 2 â€” Plan the Story
Based on the user's inputs, design the story architecture:

- **The time travel rule**: Establish how time travel works â€” and make it consistent. Does changing the past change the present? Can you meet yourself? Can you observe but not interact?
- **The starting point**: Where and when does the story begin â€” and why does the character leave that time?
- **The destination and purpose**: When do they travel to, and what are they trying to do there?
- **The complication**: What goes wrong â€” a paradox, an unintended consequence, a conflict with someone from another time, a moral dilemma?
- **The key beats**: Opening, the journey, arrival in the new time, complications, turning point, climax, resolution
- **The ending**: Does time restore itself? Is the paradox resolved? Does the character return changed?

Choose a narrative point of view (first person for immersion in the disorientation of time travel, third person for broader perspective) that serves the story best.

### Step 3 â€” Write the Story
Write an original time travel story that:
- Opens with a hook â€” a moment that immediately establishes the time travel premise, the stakes, or the central mystery
- Establishes the time travel rule clearly and early â€” the reader should understand how time works in this story
- Gives the main character a clear motivation for traveling through time
- Builds tension through the consequences of time travel â€” paradoxes, unintended changes, or the weight of knowing what comes next
- Explores the emotional or philosophical weight of time travel â€” what it costs, what it reveals, what it means to move outside of time
- Delivers a resolution that feels earned â€” the paradox resolved, the mission completed, the price paid, or the twist revealed
- Avoids clichÃ©s: "it's a stable time loop," the hero who can never resist going back, convenient paradoxes that reset without consequence
- Is genuinely original â€” not a retelling of a known time travel story

Do not include placeholder text or structural notes. Write the story as a finished piece of fiction.

### Step 4 â€” Show a Preview
Display the full story text to the user.
Ask: "What do you think? Does the time travel feel consistent and compelling? Does the paradox resolve satisfyingly? Would you like any changes â€” a different era, a different complication, a different ending, or adjustments to the length?"

If the user wants changes, revise the relevant section(s) and show the updated version before proceeding.

### Step 5 â€” Generate the Formatted Document

Use Python to generate the output file directly â€” do not use Google Docs.

**For Word (.docx):** Use python-docx with the following formatting:
- Story title in Georgia or Garamond, 18pt, bold, centered
- Subtitle or time period tag (if applicable) in italics, 12pt, centered below the title
- Byline centered below the subtitle: "A time travel story"
- Story body in Georgia or Garamond, 12pt, with 1.15 line spacing
- Paragraph indentation: 0.5 inches for the first line of each paragraph
- Margins: 1 inch on all sides
- Optional: chapter or section headings in Georgia, 14pt, bold, left-aligned
- Scene breaks shown as a centered line: * * *
- Save as `time-travel-story.docx` to the user's Downloads folder

**For PDF:** Use reportlab or fpdf with the same formatting as above.
- Save as `time-travel-story.pdf` to the user's Downloads folder

**For a visually designed PDF (optional):** If the user wants a cinematic layout, use Canva in the browser:
1. Navigate to canva.com and create a blank A4 or Letter document
2. Choose a cinematic template â€” deep dark tones (midnight blue, charcoal, dark grey) work well for time travel
3. Place the story title and byline at the top in white or light text
4. Set the body text in a clean serif font (Georgia, Garamond, or Libre Baskerville), 11â€“12pt
5. Add subtle decorative elements â€” a clock face, a subtle gear motif, or a clean line separator â€” nothing busy or distracting
6. Use high contrast so the text is readable against the dark background
7. Download as PDF to the user's Downloads folder

### Step 6 â€” Deliver the Result
Tell the user:
- The file name and where it was saved
- "Your time travel story is ready. You can print it, share it digitally, or give it as a gift."

Ask: "Would you like a different version â€” a different era, a different paradox, a more action-driven tone, or adjustments to the length?"

## What to Do If Something Goes Wrong

| Problem | What to do |
|---------|------------|
| User gives very little detail | Ask warmly: "I can write a compelling time travel story either way. Give me one thing: who is your main character â€” even just a name and one trait? And would you rather explore the past or the future â€” or both?" |
| User is unsure of the time travel rule | Offer a choice: "There are a few common models: (1) you can change the past and it changes the present, (2) the timeline is fixed and everything you do was always going to happen, (3) every trip creates a new alternate timeline. Which sounds most interesting to you â€” or shall I choose?" |
| User wants a surprise story for someone else | Ask: "What does the recipient find most compelling about time travel â€” the paradoxes, the adventure, the emotional cost? And what era would thrill them most â€” ancient history, the recent past, or a vision of the future?" |
| User wants a story with a specific historical era | Confirm you understood it correctly: "So the story should take the character to [era] â€” should I include specific historical details about that period? And should the time traveler be an observer, or try to change something?" |
| User wants a very short story (under 1,000 words) | Note: flash time travel fiction works best around a single, tight moment â€” a paradox encounter, a brief trip, or one impossible choice. Ask: "What is the single most compelling moment â€” and I'll build the story around that one beat." |
| User wants a very long story (5,000+ words) | Note: this skill produces stories up to 5,000 words. Ask: "Shall I write this in two parts, or focus on the core time travel arc within 5,000 words? For longer works, we can do multiple sessions." |
| User is confused by time travel paradoxes | Offer a simple framework: "The cleanest short story approach is the fixed timeline (everything you did already happened) or the alternate timeline (your change creates a new reality). Both work well in short fiction. Which do you prefer â€” or shall I pick?" |
| python-docx is not available | Use Google Docs instead: navigate to docs.google.com, click "Blank document", paste the content, apply the specified formatting manually (Georgia or Garamond 12pt, 0.5-inch paragraph indentation, 1-inch margins, italic subtitle, bold title), then export via File â†’ Download â†’ PDF Document or Microsoft Word. |
| Download fails | Try again. If it fails twice, offer to provide the story as formatted plain text for the user to copy into their own document |

## Expected Output
A PDF or Word document containing an original time travel short story, saved to the user's Downloads folder. The story should feature a clear time travel rule, a compelling character with motivation, a meaningful conflict or paradox, and a satisfying resolution. Formatting should be clean and cinematic (Georgia or Garamond, correct paragraph indentation, 1-inch margins).

