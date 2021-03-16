
# Overview of the project

We want to take a review and a response to that review, and to mark alignments between them, and characterize these aligned bit to express what's happening in a text.  To put this in very simplistic terms, imagine this in terms of non-scientific email exchange between two people:

Person A: Are you coming to the party? If so, can you bring napkins? And could you a salad?  We really didn't prepare any vegetables.

Person B: Yes!  Napkins are already packed.  But I can't help with the salad, as we already made a pie. 

You could imagine turning that conversation into the individual questions and points made, and labeling those points in terms of what is happening, often into question-answer pairs:

|Text|Response|Label|
|---|---|---|
| Are you coming to the party? |  Yes!   | Agreement | 
| If so, can you bring napkins? | Napkins are already packed.  | Request is already complete | 
And could you a salad?  We really didn't prepare any vegetables. |   But I can't help with the salad, we already made a pie. | This is a request we can't satisfy |  

We are doing something like this but for reviews and rebuttals.   In order to make it simple, at each step during annotation, you will be given a particular reply sentence (e.g. "napkins are already packed") and just link it to what it's responding to in the original text, by highlighting sentences (e.g. highlighting ``If so, can you bring napkins?''). But keep this kind of goal -- of having these simple coherent representations of the interaction -- in mind during annotation. 

# Tutorial and Introduction I -- Linking Responses to Reviews
You should have the link to the annotation tool, and under your name should be a document for use during training.  Click on it. 

### Getting oriented

The interface shows you the review (the left column), a single sentence from the rebuttal (in the right column), numbers for going to particular parts of the review (at top) and labels to apply to the text (right column).  Don't worry about everything at once! Start every document by skimming the review (the left column).  Sometimes, you may want to go to the top and click on the "see full rebuttal" button to read the full response text and skim through it. This gives you a sense of the actual conversation taking place. 

### Linking each sentence to a review (1/N) -- Unlinked sentences

For the tutorial, start by focusing on linking to sentences in the review (we will get to the rainbow of label types in a bit).  For each sentence, you will either (a) link to a sentence in the review,  which means that on the right hand column the button "Aligned sentences have been highlighted" will be selected, or (b) select one of three reasons why nothing can be marked in the rebuttal.

In our example document, we start with a sentence thanking the reviewers.  This doesn't refer to a single sentence, but to the whole context.  Select "Global Context" in the radio button to the right, and don't do aanything with the review.  (You will still label a type, "Thanking", as well; we will discuss that below).  Then click "confirm and validate alignment" (and if need be, press the right arrow key).  That's it!  You've done the first sentence. 

[Add screencap 1]

### No Context vs Global Context vs Context in Rebuttal

As a general rule, when deciding which flavor of "unlinked" responses:
* **Global context** is used for assertions about the entire review -- thanking the authors, making a catch-all promise about fixing their suggestions, etc.  
* **Context in Rebuttal** is used when a part of the rebuttal is adding auxilliary information to another part of the rebuttal, but **cannot** be viewed as part of a reply.  This can range from internal signposting ("here are our answers to the questions:") to citations that support their points.
* **No context** is for things that neither engaage with the review nor are referring to other parts of the text.  **TODO: ** (Tim: I have no good examples of prototypical uses of NO CONTEXT, but feel free to use it when it applies).

### Linking each sentence to a review (2/N) -- Linking to big chunks

Going to the next sentence, you actually have a real sentence in the rebuttal!  It says ``Section 3: Knowlege of logging distribution''; look through the review for where you think it's being discussed.  

In this case, the response sentence is very vague, and so one might say that it applies to the whole paragraph starting with ``Secton 3''.  To select it, click on each sentence-level chunk within that paragraph.    It should look like this: 
[Add screencap 2]

This will be labeled with XXXX in the label inventory on the bottom right (we will discuss that more below), and you again click on "validate" and move to the next sentence! 


### Linking each sentence to a review (3/N) -- Precise alignments

The sentence after that, starting with XXXX, actually refers to a specific issue, XXXXX.  We don't do this kind of broad annotation; we select the individual chunks corresponding to XXXXXX.   

### Knowing how much to select

How do we know what to select when there are many related sentences?  We will provide heuristics for how to know how much to select, but this is also a slippery issue and you want to treat is as a negotiation -- we will all have intuitions about what we want to select, and you want to be alert for moments where you are unsure of what to annotate, and bring those issues up -- often the guidelines won't cover a particular case! As some general starting points:

a) Select the largest span that could be interpreted as provoking that one particular response.   Means that if a reviewer provides a critique with a few particular sub-points, and the response is clearly responding to that critique, default to grabbing those subpoints
b) TODO add more criteria here!

When you have two equally good options:
- when in doubt, if it's viable to have clean alignments (where everything in a part of the review aligns to one and only one part of the rebuttal) then go for it.  
- when in doubt, keep sentences whole.
- when in doubt, try to have annotations that imply a single waay of cutting up the review.  E.g. if one response sentence refers to sentences ABCD and the next response sentence refers to BCD but maybe refers to A, then default to the "ABCD" reading if it's at all plausible. 

# Response labels
Consider the chart of possible labels:


### Coarse-grained distinctions

While you eventually want to focus on the particular specific categories like "Promised by CR", we can first consider the main five-way distinction between "Answer", "non-compliance", "Change", "Structuring", "Politeness" and "Error". 

- Use "Answer" when a reviewer has a question or suggestion and that is directly addressed
- Use "Non-compliance" for situations where a criticism, suggestion or complaint from a reviewer is not acknowledged as a problem, or where the original author is explaining why they can't address the issue
- Use "Change" when simply promising changes to the paper
- Use "Structuring" when not engaging with the content of the paper, but just signposting or quoting
- Use "Politeness" for general interactional bits like thanking the reviewer. 

### Answers -- Direct vs Elaborate vs Follow-up Question

* TODO: Tim: I'm not sure what is actually intended by "Elaborate" and "Follow-up question"

### Non-compliance types

- Use ``premise wrong'' when the author disagrees about factual elements within the review segment; this can range from clarifying something like an equation detail, to pushing back on a particular generalization (e.g. because we are doing X, it actually is novel)
- Use ``can't fix'' when the author does NOT explicitly disagree about a particular criticism or complaint, but explains why it is either not relevant to the current work, not something in the scope of the paper, or otherwise something that they can't address.  
- Use ``already answered'' when asserting that a proposed issue with the paper is already addressed in the text.  

### Change types

- Already completed: Use this when authors suggest that they have already made changes, particularly when they recommmend that people check out their changes
- Promised by CR: CR means "Camera ready" -- this means any time they promise changes in a way that implies that this particular paper will contain changes after it is published.
- Promised, no time frame: Anything that might be interpreted as maybe only planning to explore something in a later paper. 

### Structuring types

- Quote: Use "quote" if the current sentence is a verbatim quote from the text.  TODO: make "quote" top-level type (alongside "no context" etc.) and maybe  tell people to note annotate quotes in text, if we think that might speed things up (OR preaannotate quotes?)
- Subheading: Use this if the entire role of the current sentence is to clarify the part of the review that later mentions will be referring to, e.g. for sentences like "I want to first address the questions about our data."
- Summary: use this when the rebuttal is summarizing other parts of the rebuttal  TODO: Tim: I've suggested changes to this part of the inventory,

### Politeness types:
- Thanking: anything in the general category of thanking the reviewers
- Acknowledgement: TODO: I have no idea what we intend with this (proposal: merge all politenss into a single "interactional" label and merge with structuring labels?)

### Errors
- Please feel free to mark things as errors when you don't feel like any other label applies!  This is especially true for the first few weeks of annotation. We are evolving our training and our guidelines, so assume that if you're confused, others are confused. 

# Finishing a Document

If you get to the end of a particular document (the final sentence) and feel that you are done, go to the top right and click on "VALIDATE", and then if it says you are ok, then click "SUBMIT". Then you're done!  



