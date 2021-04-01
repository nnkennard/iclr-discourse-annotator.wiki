
# Overview of the project

We want to take a review and a response to that review, and to mark alignments between them, and characterize these aligned bit to express what's happening in a text.  To put this in very simplistic terms, imagine this in terms of non-scientific email exchange between two people:

Person A: Are you coming to the party? If so, can you bring napkins? And could you make a salad?  We really didn't prepare any vegetables.

Person B: Yes!  Napkins are already packed.  But I can't help with the salad, as we already made a pie. 

You could imagine turning that conversation into the individual questions and points made, and labeling those points in terms of what is happening, often into question-answer pairs:

|Text|Response|Label|
|---|---|---|
| Are you coming to the party? |  Yes!   | Agreement | 
| If so, can you bring napkins? | Napkins are already packed.  | Request is already complete | 
And could make you a salad?  We really didn't prepare any vegetables. |   But I can't help with the salad, we already made a pie. | This is a request we can't satisfy |  

TODO: Neha write review annotation stuff

We are doing something like this but for reviews and rebuttals.   In order to make it simple, at each step during annotation, you will be given a particular reply sentence (e.g. "napkins are already packed") and just link it to what it's responding to in the original text, by highlighting sentences (e.g. highlighting ``If so, can you bring napkins?''). But keep this kind of goal -- of having these simple coherent representations of the interaction -- in mind during annotation. 

# Tutorial and Introduction I -- Linking Responses to Reviews

TODO: update for new interface

You should have the link to the annotation tool, and under your name should be a document for use during training.  Click on it. 

### Getting oriented

The interface shows you the review (the left column), a single sentence from the rebuttal (in the right column), numbers for going to particular parts of the review (at top) and labels to apply to the text (right column).  Don't worry about everything at once! Start every document by skimming the review (the left column).  Sometimes, you may want to go to the top and click on the "see full rebuttal" button to read the full response text and skim through it. This gives you a sense of the actual conversation taking place. 

### Linking each sentence to a review (1/N) -- Unlinked sentences

For the tutorial, start by focusing on linking to sentences in the review (we will get to the rainbow of label types in a bit).  For each sentence, you will either (a) link to a sentence in the review,  which means that on the right hand column the button "Aligned sentences have been highlighted" will be selected, or (b) select one of three reasons why nothing can be marked in the rebuttal.

In our example document, we start with a sentence thanking the reviewers.  This doesn't refer to a single sentence, but to the whole context.  Select "Global Context" in the radio button to the right, and don't do anything with the review.  (You will still label a type, "Thanking", as well; we will discuss that below).  Then click "confirm and validate alignment" (and if need be, press the right arrow key).  That's it!  You've done the first sentence. 

[Add screencap 1]

### No Context vs Global Context vs Context in Rebuttal

As a general rule, when deciding which flavor of "unlinked" responses:
* **Global context** is used for assertions about the entire review -- thanking the authors, making a catch-all promise about fixing their suggestions, etc.  
* **Context in Rebuttal** is used when a part of the rebuttal is adding auxilliary information to another part of the rebuttal, but **cannot** be viewed as part of a reply.  This can range from internal signposting ("here are our answers to the questions:") to citations that support their points.
* **No context** is for things that neither engage with the review nor are referring to other parts of the text. This is rare, but is mostly seen when authors write a combined response and paste it to all the reviewers, resulting in some parts being irrelevant to each review.

### Linking each sentence to a review (2/N) -- Linking to big chunks

Going to the next sentence, you actually have a real sentence in the rebuttal!  It says ``Section 3: Knowlege of logging distribution''; look through the review for where you think it's being discussed.  

In this case, the response sentence is very vague, and so one might say that it applies to the whole paragraph starting with ``Section 3''.  To select it, click on each sentence-level chunk within that paragraph.    It should look like this: 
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
- when in doubt, try to have annotations that imply a single way of cutting up the review.  E.g. if one response sentence refers to sentences ABCD and the next response sentence refers to BCD but maybe refers to A, then default to the "ABCD" reading if it's at all plausible. 

# Coarse discourse labels

We will apply discourse labels to statements in the reviews as well as in the rebuttals. In all our annotations, we will assume that the reviewer and authors have a certain agenda they are hoping to accomplish.

**Reviewer**: Convince the area chair that their evaluation of the paper is correct
**Author**: Convince the reviewer that their criticisms of the paper are either incorrect or addressable (preferably, addressed)

This image shows an overview of the possible discourse labels:

![](https://raw.githubusercontent.com/nnkennard/iclr-discourse-annotator/main/assets/overview_diagram.png)

The 'argumentative' labels directly accomplish the authors or reviewer's agendas, while the 'non-argumentative' labels support the accomplishment of this agenda.

Each of the categories shown above can be further differentiated into more fine-grained subcategories. These will be described later in the document.

## Review statement categories

### Argumentative statements
These are sentences that carry out the reviewer’s core argumentative agenda.
* **Evaluation**: Report the reviewer’s judgment (positive or negative) of various aspects of the paper
* **Question**: Ask the authors a question. The expected action in response is that the authors write the answer to this question as text in the rebuttal.
* **Request**: Ask the authors (directly or indirectly) to change the work in some way e.g. suggesting a course of action
* **Fact**: A fact is generally incontrovertible, usually stating something that (according to the reviewer) is a mathematical fact, commonly held knowledge, or a factual statement about the paper. 

### Non-argumentative review sentences
These are sentences that only support the reviewer’s argumentative agenda
* **Social**
* **Structuring**


## Rebuttal statement categories

Authors also may respond argumentatively or non-argumentatively. The non-argumentative functions are similar -- social and structuring.

### Argumentative statements
For argumentative functions, authors tend to either accept or reject the Evaluations, Questions, Requests, and Facts presented by the reviewer.
* **Evaluation**:
  * _Accept_: Accept praise, or concede criticism
  * _Reject_: Mitigate praise, or disagree with basis of criticsm
* **Question**:
  * _Accept_: Answer the question.
  * _Reject_: Refute the validity of the question.
* **Request**: 
  * _Accept_: The authors will do this
  * _Reject_: The authors will not do this
* **Fact**:
  * _Accept_: this rarely occurs as it is not necessary to accept a fact explicitly
  * _Reject_: contradict the reviewer’s assertion of fact

# Fine discourse labels

## Argumentative review statements

| Evaluation | Motivation/Impact                                    | Does the paper address an important problem? Are other people(practitioners or researchers) likely to use these ideas or build on them?                                                |
|------------|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|            | Originality                                          | Are there new research topic, technique, methodology, or insight?                                                                                                                      |
|            | Soundness/Correctness                                | Is the proposed approach sound?  Are the claims in the paper convincingly supported?                                                                                                   |
|            | Substance                                            | Does the paper contains substantial experiments to demonstrate the effective-ness of proposed methods? Are there detailed result analysis? Does it contain meaningfulablation studies? |
|            | Replicability                                        | Is it easy to reproduce the results and verify the correctness of the results?Is the supporting dataset and/or software provided?                                                      |
|            | Meaningful Comparison                                | Are the comparisons to prior work sufficient given the spaceconstraints? Are the comparisons fair?                                                                                     |
|            | Clarity                                              | For a reasonably well-prepared reader, is it clear what was done and why? Isthe paper well-written and well-structured?                                                                |
| Question   | Short answer question                                |                                                                                                                                                                                        |
|            | Detailed answer question                             |                                                                                                                                                                                        |
| Request    | Request to fix typo                                  |                                                                                                                                                                                        |
|            | Request to add citation                              |                                                                                                                                                                                        |
|            | Request for clarification                            |                                                                                                                                                                                        |
|            | Request for explanation                              |                                                                                                                                                                                        |
|            | Request for additional results, tables, or figures   |                                                                                                                                                                                        |
|            | Request for additional experiments to be carried out |                                                                                                                                                                                        |
| Fact       |                                                      |                                                                                                                                                                                        |

## Non-argumentative review statements

* **Social**
  * Politeness
  * Other?
* **Structuring**
  * Summary
  * Heading
  * Quote
  * Reference

## Argumentative rebuttal statements

| Evaluation | Accept | Accept praise                         |
|------------|--------|---------------------------------------|
|            | Accept | Concede criticism                     |
|            | Reject | Mitigate praise                       |
|            | Reject | Disagree with basis of criticism      |
| Question   | Accept | Direct answer                         |
|            | Accept | Detailed answer                       |
|            | Reject | Refute the validity of the question   |
| Request    | Accept | Already done (since submission)       |
|            | Accept | Promised by camera-ready deadline     |
|            | Accept | Accepted but left to future work      |
|            | Reject | Already done (in original submission) |
|            | Reject | Not feasible                          |
|            | Reject | Request is not valid                  |
| Fact       | Accept | n/a                                   |
|            | Reject | Contradict fact perceived by reviewer |

## Non-argumentative rebuttal statements

# Finishing a Document

If you get to the end of a particular document (the final sentence) and feel that you are done, go to the top right and click on "VALIDATE", and then if it says you are ok, then click "SUBMIT". Then you're done!  



