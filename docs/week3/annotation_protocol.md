> This is a Markdown copy of [`annotation_protocol.docx`](annotation_protocol.docx), made on 2026-12-24 so it can be read on GitHub. The Word file is the original.

**Annotation Protocol — Hurricane Sentiment Ground Truth**

**Version 1.0 — [date], written before labeling began**

**Purpose**

Two annotators independently label a stratified sample of 400 items (Facebook comments, Reddit community comments, White House thread comments, and posts) to create a human ground truth. This ground truth will be used to evaluate VADER and RoBERTa accuracy on this corpus and to estimate how much sentiment directed at people (rather than the hurricane) inflates positive scores.

**Pre-specified agreement target**

Target inter-annotator agreement is Cohen's kappa ≥ 0.6 (substantial per Landis and Koch 1977). If kappa falls below 0.5, the protocol will be revised and a fresh 100-item sample re-annotated. Both rounds will be reported.

**What you are labeling**

For each item, assign exactly one sentiment label and one gratitude tag. Label the text as written. Do not consider the author's likely intent beyond the words, do not look up context, and do not consider how VADER or RoBERTa might score it.

**Sentiment labels**

*Positive* — The text expresses hope, relief, gratitude, encouragement, humor meant warmly, or approval. The overall emotional tone leans favorable.

- "Rule#7 we got this Floridians "
- "Denis Phillips Thank you for your updates! You are the best!"
- "Hang in there. It will be better soon."

*Negative* — The text expresses fear, anger, frustration, criticism, dread, grief, or distress. The overall emotional tone leans unfavorable.

- "Hurricane Milton This has me absolutely terrified"
- "Many folks lost everything in my area of Riverview"
- "I'm scared right in the panhandle, went through Michael. Plz no more "

*Neutral* — The text is informational, a question, a factual statement, or so mixed that neither tone dominates.

- "What's the next name? Chris or Debby?"
- "Debby makes landfall at 80MPH"
- "Hurricane Debby expected to be same landfall as Idalia in 2023"

**Gratitude tag (binary, separate from the sentiment label)**

Tag = 1 if the sentiment in the text is directed at a person or organization rather than at the hurricane or the commenter's own situation. The most common case is thanking Phillips. Tag = 0 otherwise.

- "Thank you Denis, you're the only one I trust." → positive, gratitude = 1
- "Thanks for nothing FEMA." → negative, gratitude = 1 (directed at an organization, even though hostile — the tag marks person/organization-directed sentiment, not just thanks)
- "Thank God the storm turned." → positive, gratitude = 0 (relief about the event, not directed at a communicator)

*[Decision for the advisor: the second example treats the tag as "person-directed sentiment" broadly. If you want it to mean only positive gratitude toward communicators, narrow the definition and rename it. Pick one before labeling starts.]*

*\* tag = 1 for all cases where a person is thanking another person/organization, incl. Reddit replies*

**Hard cases and rules**

*Sarcasm* — Label the intended meaning if it is unmistakable from the text alone. "Great, a third hurricane, just what we needed" → negative. If the sarcasm is only possible rather than clear, label the literal reading.

*"Stay safe" alone* — Neutral. It is a social closing, not an emotional expression. "Stay safe" attached to clearly positive or negative content takes the label of that content.

*Prayers* — "Prayers for everyone in the path" → positive (expression of care). "Praying we make it through this" → can be negative if the dominant tone is fear; judge the whole text.

*Questions* — Neutral by default, unless emotionally loaded. "Should I evacuate?" → neutral. "Should I evacuate?? I'm panicking, nobody will tell us anything" → negative.

*Weather description* — "This is going to be a monster storm" from a forecaster or commenter describing intensity → neutral if it reads as assessment, negative if dread is expressed. When genuinely torn, choose neutral.

*Emoji-only or near-empty items* — If the text is only emoji or under 3 words with no clear tone, label neutral and add a note. *(These should mostly be cleaned out already, but some will slip through.)*

*Political content in White House threads* — Label the sentiment expressed, regardless of which side it comes from. "Finally the government is doing something right" → positive. "This administration is lying about the recovery" → negative. Your own political views play no role.

*Mixed sentiment* — "This is scary but I know we'll pull through" → judge which tone dominates. If genuinely balanced, neutral.

**Process rules**

1. Label in sessions of roughly 50 items. Do not label all 400 in one sitting.
2. Do not discuss any item with the other annotator until both of you have finished all 400.
3. If an item is genuinely impossible to call, label your best guess and put a "?" in the notes column. These get discussed at the wrap-up meeting.
4. Do not look at the VADER or RoBERTa columns while labeling. Work from a spreadsheet that contains only id and text.

**Wrap-up procedure**

After both annotators finish: compute Cohen's kappa on the sentiment labels and on the gratitude tag (sklearn cohen_kappa_score). Compare against the pre-specified target. Meet, discuss every disagreement, and record a consensus label for each. Where you cannot agree, the advisor decides. Save the result as ground_truth_400.csv with columns: id, text, label_A, label_B, gratitude_A, gratitude_B, label_consensus, gratitude_consensus, notes.
