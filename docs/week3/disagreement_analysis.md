> This is a Markdown copy of [`disagreement_analysis.docx`](disagreement_analysis.docx), made on 2026-12-24 so it can be read on GitHub. The Word file is the original.

This is an analysis of where the VADER & RoBERTa models disagree based on a randomly sampled pull of 100 disagreements between them. Particular disagreement cases will be represented by the two sentiments yielded, such as pos/neg for the analyzed text. The former label represents VADER's label and the latter RoBERTa's.

quantitative analysis

The following are the overall disagreement scores across all data sources (from the derived agreement metrics file in the repository).

7.9% neu/neg

0.7% neg/pos

1.8% neu/pos

5.7% neu/neg

10.3% pos/neg

18.8% pos/neu

For each hurricane:

Debby

7% neg/neu

0.8% neg/pos

2.8% neu/pos

5% neu/neg

8.2% pos/neg

18% pos/neu

Helene

7.8% neg/neu

0.7% neg/pos

1.7% neu/pos

5.5% neu/neg

10.2% pos/neg

19.1% pos/neu

Milton

8.2% neg/neu

0.7% neg/pos

1.6% neu/pos

6% neu/neg

10.8% pos/neg

18.9% pos/neu

By source type:

community_discussion

8% neg/neu

0.7% neg/pos

1.6% neu/pos

5.7% neu/neg

10.2% pos/neg

18.9% pos/neu

government_response

7.2% neg/neu

0.5% neg/pos

1.2% neu/pos

8% neu/neg

17.5% pos/neg

16.1% pos/neu

The hurricane-specific data adheres to the overall trend quite well with small margins of difference; the more interesting case to look at is the divergence in pos/neg within government_response comments. This will be expanded on in the pos/neg section. Overall, pos/neg, neg/neu and pos/neu seem to dominate the disagreement cases.

pos/neg

'Do you think he's not busy? His states about to get smashed by a hurricane and probably has thousands of issues and things he's gotta deal with. I doubt he has time to reach out and personally let her know, again harris is the one that spun this into something lmao'

'Do you need a civic lesson on how the government is able to budget and spend money? They don't have a massive multi-trillion dollar bucket to spend on what they want.'

As mentioned before, this particular disagreement spikes up in government_response cases, and it seems to be for reasons like the examples above. VADER seems to have trouble picking up on sarcasm in particular, and the government_response data in particular is rife with snarky political discussion. Instead, it seems to put too much weight on positive words (e.g lmao in the first example) in such cases.

neu/neg

'This is just straight up incorrect. Stop spreading misinformation.All reputable sources show at least a Cat 3. And the cat number matters much less than you'd think.'

'My jacaranda tree decided to quit before the storm came.'

In this case, VADER again seems to miss out on the necessary context without strongly polar words; for example, the first piece of text is a case where 2 users seem to be in conflict and the tone is negative; similarly in the second example the user is using a euphemism for tree loss in "decided to quit" but there is no polar language being used.

neu/pos

'Can't wait for cat 13 to exist'

'HANG IN THERE!!!'

Comparatively a much smaller case, neu/pos disagreement doesn't seem to have such clear defining features like the more representative cases. However, in these 2 examples we see one in which both VADER and RoBERTa miss the sarcasm, but RoBERTa misreads "can't wait" for an actual signifier of anticipation as opposed to sarcasm. The second case could possibly be because VADER is not properly putting enough weight on the all-caps and repeated punctuation which would turn the sentiment from neutral leaning positive to positive.

neg/neu

'The Potential Storm Surge Flooding Map (Inundation) map provided by the NOAA is showing far less storm surge in Collier county and north of Pinellas as the cone of uncertainty tightens up. Keep in mind it shows worse case scenarios of inundation in 10% of scenarios.'

'A Tornado Warning has been issued for parts of Highlands County. Download the ABC Action News App for the latest information.'

'Hypothetically, if a storm this size was to hit Tampa Bay directly, how far north would you have to go to avoid damaging effects?'

This disagreement case is dominated by posts largely talking about the weather. RoBERTa seems to do better at picking up on the more informational nature of the posts as opposed to focusing on language which would be negative in most other contexts (worst case scenario, uncertainty, warning). However, in the third case, there is certainly anxiety that could justify a negative sentiment that RoBERTa seems to miss on at times.

neg/pos

'There's dozens of us! I think it's ok but would take cold cuts every time.'

The example shown was the only one pulled into the dataset; it's really difficult to say what exactly would trigger the models with such text to give opposite answers. Overall, it is a very small contender in the big picture of disagreement cases, and based on the example shown it may be arbitrary and simply due to the weights put on each word.

pos/neu

'How to test natural selection:'

'my daughter is in that area. Praying for you'll'

In this case, VADER seems to pick up better on positive sentiment, one in its humor and the other in sending well-wishes, whereas RoBERTa may be failing due to the short natures of the text.

overall

Both models have their strengths and weaknesses; RoBERTa does better at picking up on contextual information particularly in the cases of sarcasm whereas VADER shines in picking up on sentiment in cases of shorter text. RoBERTa is better at classifying informational texts as VADER puts too much weight on the negative words within them. RoBERTa overall though overly classifies things as neutral, making up the majority of all of its classifications, and there are certainly cases in which it misses out on signifiers of anxiety or humor.
