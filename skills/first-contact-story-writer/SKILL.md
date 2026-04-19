---
name: First Contact Story Writer
description: Writes an original first contact sci-fi story and exports it as a formatted PDF or Word document.
author: Skills Company
version: 1.0.0
---

# First Contact Story Writer

## What This Skill Does
Writes an original first contact short story â€” when humanity meets an alien intelligence for the first time â€” and delivers it as a beautifully formatted PDF or Word document ready to read, share, or print.

## When to Use
- When you want a compelling story about humanity's first encounter with an alien species or intelligence
- For a story that explores communication, misunderstanding, wonder, fear, or the fragility of first impressions
- When you have a first contact premise but need help building the world, the alien encounter, and the emotional arc
- For a personalised gift â€” a first contact story featuring a specific person as a character
- When you want to explore big questions through fiction: What happens when two civilisations meet? How do we communicate across an impossible gulf?
- When you need a complete, self-contained first contact story for a writing project, class, or personal collection

## What You Need Before Starting
- The perspective â€” whose eyes do we experience first contact through? (a scientist, a diplomat, a soldier, a civilian, a linguist, a pilot, a child, or surprise me)
- The setting â€” where does first contact happen? (a distant planet, Earth's orbit, deep space, an underwater base, an alien world, or surprise me)
- The nature of the alien â€” what are they like? (technologically advanced, mysterious and unknowable, gentle and curious, hostile, ancient and weary, or surprise me)
- The central tension â€” what is the story really about? (the challenge of communication, fear and prejudice, a misunderstanding that threatens war, a moment of unexpected connection, a moral dilemma)
- The tone and mood (awe-inspiring and wonder-filled, tense and frightening, hopeful and uplifting, melancholic and philosophical, dramatic and high-stakes)
- Any specific elements you want included â€” a particular method of communication, a setting detail, a type of alien species, a message or theme
- The target length (flash fiction under 1,000 words, standard short story 1,000â€“3,000 words, or extended story 3,000â€“5,000 words)
- Your preferred output format (PDF or Word document)

## Steps

### Step 1 â€” Gather the Details
Ask the user for:
- "Whose perspective should the story be told through? (a scientist, diplomat, soldier, linguist, pilot, civilian, child â€” or say 'surprise me')"
- "Where does first contact happen? (a distant planet, Earth's orbit, deep space, an underwater base, an alien world â€” or 'surprise me')"
- "What are the aliens like? (technologically advanced, mysterious and unknowable, gentle, hostile, ancient and weary â€” or 'surprise me')"
- "What should the story really be about â€” the tension at its heart? (communication challenges, fear and prejudice, a misunderstanding threatening war, unexpected connection, a moral dilemma)"
- "What tone do you want? (awe-inspiring and wonder-filled / tense and frightening / hopeful and uplifting / melancholic and philosophical / dramatic and high-stakes)"
- "How long should the story be? (flash fiction under 1,000 words / standard short story 1,000â€“3,000 words / extended story 3,000â€“5,000 words)"
- "Is there anything specific you want included â€” an alien species type, a communication method, a plot twist, or a theme?"

If the user has already provided any of these, skip those questions.

### Step 2 â€” Plan the Story
Based on the user's inputs, design the story architecture:

- **The encounter**: Define how and where the two sides first meet. Make the moment feel earned â€” not arbitrary.
- **The gulf**: What separates them â€” language, biology, intent, history, technology? The greater the gulf, the more compelling the story.
- **The obstacle or crisis**: What goes wrong, what threatens to derail first contact, or what forces a moment of real choice?
- **The key beats**: First sighting or signal, first approach or encounter, first attempt at communication or contact, escalation or crisis, resolution or irreversible change
- **The ending**: First contact stories often end in a moment of changed understanding â€” whether hopeful, ambiguous, or tragic

Choose a narrative point of view (first person for intimacy and immediacy, third person for broader scope) that serves the story best.

### Step 3 â€” Write the Story
Write an original first contact story that:
- Opens with something specific and unexpected â€” not a vague shot of space. An anomaly, a signal, a shadow, a question. Draw the reader in immediately.
- Establishes the alien presence in a way that feels genuinely other â€” not just a human in a strange costume. Their difference should be earned and specific.
- Uses the first contact premise to explore something real about humanity â€” fear, hope, prejudice, curiosity, arrogance, or resilience
- Builds tension through genuine obstacles, not convenient plot twists
- Shows the moment of contact as a turning point â€” a change in understanding, a shifted perspective, an irreversible decision
- Ends on something that resonates â€” a changed relationship, an unresolved question, an unexpected act of connection or rejection
- Avoids clichÃ©s: no "they came in peace and we misunderstood them," no generic "grey aliens," no convenient universal translator that solves everything in one scene
- Is genuinely original â€” not a retelling of a known sci-fi property

Do not include placeholder text or structural notes. Write the story as a finished piece of fiction.

### Step 4 â€” Show a Preview
Display the full story text to the user.
Ask: "What do you think? Does the alien feel genuinely other? Does the moment of contact feel earned? Would you like any changes â€” a different perspective, a more hopeful or darker ending, a stronger conflict, or adjustments to the length?"

If the user wants changes, revise the relevant section(s) and show the updated version before proceeding.

### Step 5 â€” Generate the Formatted Document

Use Python to generate the output file directly â€” do not use Google Docs.

**For Word (.docx):** Use python-docx with the following formatting:
- Story title in Georgia or Garamond, 18pt, bold, centered
- Subtitle: "A first contact story" in italics, 12pt, centered below the title
- Byline centered below the subtitle: "A space adventure"
- Story body in Georgia or Garamond, 12pt, with 1.15 line spacing
- Paragraph indentation: 0.5 inches for the first line of each paragraph
- Margins: 1 inch on all sides
- Scene breaks shown as a centered line: * * *
- Save as `first-contact-story.docx` to the user's Downloads folder

**For PDF:** Use reportlab or fpdf with the same formatting as above.
- Save as `first-contact-story.pdf` to the user's Downloads folder

**For a visually designed PDF (optional):** If the user wants a cinematic layout, use Canva in the browser:
1. Navigate to canva.com and create a blank A4 or Letter document
2. Choose a cinematic template â€” deep space dark blues, black, or deep purple backgrounds work well for first contact themes
3. Place the story title at the top in white or light text
4. Set the body text in a clean serif font (Georgia, Garamond, or Libre Baskerville), 11â€“12pt
5. Add subtle decorative elements â€” a clean starfield border, a thin line separator, or a simple planetary image â€” nothing busy or distracting
6. Use high contrast so the text is readable against the dark background
7. Download as PDF to the user's Downloads folder

### Step 6 â€” Deliver the Result
Tell the user:
- The file name and where it was saved
- "Your first contact story is ready. You can print it, share it digitally, or give it as a gift."

Ask: "Would you like a different version â€” perhaps a different ending, a different kind of alien, a more hopeful or darker tone, or adjustments to the length?"

## What to Do If Something Goes Wrong

| Problem | What to do |
|---------|------------|
| User gives very little detail | Ask warmly: "I can write a compelling first contact story either way. Give me one thing: who is your main character â€” just a name and one trait? And what kind of encounter excites you most â€” a peaceful signal, a terrifying ship, or something stranger? Or I'll choose." |
| User is unsure of the alien type | Offer a choice: "Would you like aliens that are more technologically advanced than us, roughly equal, or so different we can barely perceive them? Each creates a very different kind of story." |
| User wants a surprise story for someone else | Ask: "What does the recipient love about first contact stories â€” the wonder, the fear, the communication puzzle, the moral dilemmas? And should they play a role in the story â€” a scientist, diplomat, soldier, or ordinary person?" |
| User wants a very short story (under 1,000 words) | Note: flash first contact fiction works best around a single, tight moment â€” a signal received, a single conversation, an act of unexpected kindness. Ask: "What is the single most compelling moment of contact â€” and I'll build the story around that one beat." |
| User wants a very long story (5,000+ words) | Note: this skill produces stories up to 5,000 words. Ask: "Shall I write this in two parts, or focus on the core encounter within 5,000 words? For longer works, we can do multiple sessions." |
| User wants to focus on the communication challenge | Ask a follow-up: "What method of communication are you most interested in â€” mathematics and patterns, linguistics and translation, art and music, gestures and body language, or something stranger? The method of contact shapes the whole story." |
| python-docx is not available | Use Google Docs instead: navigate to docs.google.com, click "Blank document", paste the content, apply the specified formatting manually (Georgia or Garamond 12pt, 0.5-inch paragraph indentation, 1-inch margins, italic subtitle, bold title), then export via File â†’ Download â†’ PDF Document or Microsoft Word. |
| Download fails | Try again. If it fails twice, offer to provide the story as formatted plain text for the user to copy into their own document |

## Expected Output
A PDF or Word document containing an original first contact short story, saved to the user's Downloads folder. The story should feature a genuinely alien intelligence, a compelling human perspective, meaningful obstacles to contact or communication, and an ending that resonates. Formatting should be clean and cinematic (Georgia or Garamond, correct paragraph indentation, 1-inch margins).

