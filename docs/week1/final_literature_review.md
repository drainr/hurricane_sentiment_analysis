> This is a Markdown copy of [`final_literature_review.docx`](final_literature_review.docx), made on 2026-12-24 so it can be read on GitHub. The Word file is the original.

Literature Review

The four papers reviewed in this literature review focus on different aspects of finding solutions to the same problem, being the ability to extract meaningful, often actionable information from the high volume stream of social media data produced during natural disasters, and making that information available and useful to those within the emergency, those responding, etc. Their focuses are as follows: Neppalli et al. examined Twitter data from Hurricane Sandy, Vayansky et al. examined geotagged Twitter data from Hurricane Irma, Alam et al. conducted a multidimensional analysis of Twitter data across Hurricanes Irma, Harvey, and Maria, and Hutto and Gilbert developed VADER, a sentiment analysis tool which underlies much of the applied work in the other three papers. In all, they address some recurring themes for which this review will be organized: the value and limitations of using social media data for disaster response, approaches to sentiment analysis and their tradeoffs, the use of topic modeling to surface common concerns within the text, and the relationship between spatial and temporal context in affected areas.

I. Social media as a data source for disaster response

A foundational premise across the works focusing on the application of varied NLP tools within natural disaster response is that social media represents a uniquely valuable source of data through which the situational awareness of the “boots on the ground” experience can be heightened. As per Neppalli et al., “bystanders are uniquely positioned to share information that may not yet be available elsewhere in the information space”, and additionally as per Alam et al., “during time-critical situations, the importance of timely and factual information increases, especially when no other traditional information sources such as TV or Radio are available.”

However, all three papers note important restrictions which researchers must navigate in order to get past the noise, particularly in cases where the sheer volume of tweets is in the millions. Firstly, contributors to the conversation do not have to be physically present at the disaster; thus requiring some form of credibility assessment. Besides the spatial problem, there is also a large proportion of the posts which may simply be irrelevant or redundant. In Alam et al., the proportion of relevant messages was measured to be \~60-80% and trended downwards as the disasters progressed, with the remainder containing off-topic content, near-duplicate tweets, and generally just noise. Their image analysis found that only 40% of shared images were relevant to the disaster, and of those, only 10-11% were unique after removing duplicates.

In terms of data collection, two of the three applied papers relied on the Twitter Streaming API in order to collect data, and the last was ambiguous (Vayansky et al.). However, they all filtered with event specific keywords in order to collect their tweets, and Neppalli and Vayansky both collected geotagged data, though for Vayansky it was more the focus of the paper. A shared limitation between the works is that filtering for keywords introduces noise from users who may be using the keywords for interaction, jokes, or advertisements. An interesting finding from Vayansky et al. was the concentration of tweets from city centers such as Los Angeles or New York City during these events despite the fact they were not affected by the hurricane in question.

II. Sentiment analysis: tools, methods, and performance

The three applied papers all take marginally different approaches for which they apply similar techniques in order to make sense of their large datasets. At the foundation of this sits the VADER paper, as it is the building block upon which many of the other technologies used were developed. Hutto and Gilbert argue the 2 dominant paradigms in 2012, lexicon-based tools and machine learning classifiers each fell short in the context of social media. Lexicon-based tools were built on formal text and couldn’t account for emoticons, slang, acronyms, or intensity variation between words; machine learning classifiers learn the features implicitly but require large, labeled datasets, are computationally expensive, and derive their features within a black box that can’t really be inspected or extended. VADER approached the issue as a rule-augmented lexicon, where they built a list of \~7500 features, scored them by 10 human raters, and added five grammar rules to enhance the model’s performance in where previous lexicon-based tools would fall short.

Neppalli et al. use a comparable feature engineering approach in that they classify sentiment as two sequential binary problems. First, a sentiment analysis tool SentiStrength separates data into polar and non-polar by returning a positive and a negative sentiment score for each text and classifying based on their sum, then used a support vector machine classifier to assign polarity to the polar subset using three feature types (unigrams, sentiment-based features, and their combination). Their best performing configuration, SVM(C=0.1) (C represents a penalty value for when the model makes errors, it was found lower led to less overfitting) reached an accuracy of \~76% on polar annotated Sandy tweets.

The other two applied papers take different approaches to the sentiment classification step. Alam et al. used the Stanford CoreNLP sentiment classifier, a recursive neural tensor network trained on a sentiment treebank of over 215,000 phrases, which produces labels very negative -> very positive which the authors reduced to negative, neutral, positive. The classifier achieved 80.7% accuracy. This approach is unique in that it is using an off-the-shelf deep learning tool as opposed to manually creating the features for the model. Vayansky et al. use an unspecified sentiment library which averages word-level polarity scores across each of the tokens of the tweet. This is the least technically detailed approach and also the one least delved into within the paper; however, the authors do note limitations like the fact that it is poorly suited for short texts and that it cannot account for emoticons or non-textual content. Despite the differences in methodology, similar findings are made throughout the application of these tools: negative sentiment dominates throughout all the studied disaster events, across all regions and all days. Alam et al. provides a good analysis of this in the paper, distinguishing between early-stage negative sentiment driven by aggressive language and frustration with disrupted plans, and event-phase negativity driven by unmet needs such as power outages, lack of food and water, and slow government response.

III. Topic modeling as a tool for surfacing common concerns

Two of the four papers, Vayansky et al. and Alam et al. apply Latent Dirichlet Allocation topic modeling to their datasets, and together they illustrate the promise alongside the practical difficulties of using LDA on short, noisy social media data. Both papers are pursuing the same goal in the application of topic modeling, and this is to identify common concerns and points of conversation.

Alam et al. applied LDA daily across all three hurricanes, generating ten topics per day from preprocessed tweet text and reporting the top thirty words from the most prevalent topic for a selection of days. The results demonstrate that LDA-generated topics can surface specific and actionable public issues that would be difficult for responders to anticipate. On Aug 31st during Hurricane Harvey, the dominant topic was tied to a mattress store owner who opened his facilities to evacuees, on Sept 4th, the dominant topic centered on a paramedic who worked six consecutive days on rescue operations and faced potential deportation, etc. This precisely highlights the kinds of situations where applying topic modeling to this live data could improve the situational awareness of things happening during such an event which could benefit emergency managers or those directly affected by the disaster, particularly in an application where a system is put in place to surface such topics in near-real-time, such as a couple of times a day.

Vayansky et al. instead used coherence scores to identify an optimal K value for a number of topics, for which they initially reached 12. Manual inspection of the topics, though, revealed many of the resulting topics were closely related and difficult to distinguish. The final model used four topics, and they were relief, community, hurricane, and speculation. They mention later in the paper that the first three were well-defined but speculation was notably difficult to interpret and likely reflects the tendency of LDA to cluster unclassifiable short-text content into a catch-all residual topic as opposed to a more coherent thematic group like the other three.

IV. Spatial and temporal dynamics of disaster sentiment

The final connecting theme between the applied papers would be the question of how sentiment and information change as a function of geographic proximity to a disaster and the temporal proximity of the observer relative to the progression of the disaster. These aspects of the conversation are central to the understanding of what the derived sentiments can tell emergency responders.

Neppalli et al. provided the most detailed analysis in terms of deriving the relationship between spatial proximity and the collected data. Using geo-tagged tweets, the authors plotted their distribution relative to the storm’s landfall point, finding that tweet activity clusters tightly around the landfall zone during the storm’s peak impact and disperses globally afterwards. Sentiment follows a similar clustering pattern, but negative sentiment tweets cluster more tightly to the storm’s epicenter at all time points. The authors interpret this correlation as consistent with the idea that this negative sentiment is reflecting immediate unmet needs, requests for help, and other issues which would likewise correlate with taking more damage from the storms. Positive sentiment may be more distributed possibly due to it coming from supporters and donors located far from the affected area.

Vayansky et al. approach the spatial question at the county level across four affected states during Irma, and their findings expand on the Neppalli et al. 's. Most counties expressed neutral to slight positive average sentiment throughout the event, though most negative counties were actually located inland as opposed to along the coast, inverse to what would be expected in terms of possible damages which coastal counties would be more likely to face (storm surge, stronger winds). This could be for many reasons, but the authors pose that perhaps the coastal areas in Florida and South Carolina experienced intense but shorter-lived impacts which may have stabilized faster, whereas inland counties in Georgia and Alabama may have had less preparation infrastructure thus the more persistent negative sentiment. South Carolina ended the study period with significantly higher average sentiment than any other state, consistent with damages being less severe than anticipated, while Georgia and Alabama ended significantly lower, suggesting dissatisfaction with relief efforts or residual negativity from being the last states affected.

On the temporal side, the most significant finding across the papers is the inverse relationship described by Vayansky et al. between storm intensity and public sentiment. When Hurricane Irma reached its peak wind speed of 155 knots before making landfall, all four states simultaneously reached their minimum sentiment across the board. This relationship was not observed as strongly for other events within the time series, perhaps because the escalation to Category 5 inflicted a disproportionate impact on morale simply due to the gravity of the classification. Alam et al. observe a consistent dominance of negative sentiment across all three storms and all days, but note that the nature of the negativity shifts over the event's lifecycle: early-stage negativity reflects anticipatory fear and frustration, while mid-event negativity reflects acute unmet needs, and post-event negativity increasingly reflects dissatisfaction with recovery pace and government response. Neppalli et al. show the temporal pattern from the opposite angle, demonstrating that tweet volume and geographic clustering both peak at the moment of maximum storm impact and then disperse, which they interpret as evidence that people tweet about disasters most intensely while and where they are occurring.

V. Emotional divergence and retweetability

A unique contribution brought to light by Neppalli et al. was the analysis of emotional divergence and its relationship to retweetability, an interesting window into understanding how information spreads during disasters and which types of content reach the widest audiences. Emotional divergence is defined as the normalized absolute difference between the positive and negative scores produced by the SentiStrength algorithm they used to classify a text’s sentiment. A low ED value suggests that a tweet is tonally consistent; it expresses either clearly positive or negative sentiment without contrast, whereas a high ED value suggests the opposite.

The key finding was that this relationship runs opposite to what is observed in non-disaster contexts. Previous works studying data about sports, entertainment, politics, and technology found that high divergence tweets were more likely to be retweeted, presumably due to their higher attention-catching nature. Neppalli et al. found the opposite pattern in disaster data; the proportion of retweeted tweets decreases as ED increases. Upon manual inspection, the underlying reason for this relationship seems to be that lower ED tweets tend to be factual, neutral in tone, objective, and informational, whereas higher ED tweets within the class of disaster data tend to be conversational, subjective, and personal.

The important conclusion to be drawn is that during disasters, people preferentially share clear, factual, emotionally consistent information as opposed to conversational content, suggesting that emergency managers seeking to maximize information reach should frame communications in low ED, objective language, and that ED may serve as a useful filter for distinguishing informative and non-informative content in large datasets without requiring full classification of each body of text.

**Study design**

This study analyzes public sentiment during the three 2024 Atlantic hurricanes that hit Florida in a single season: Debby (Category 1, landfall August 5), Helene (Category 4, landfall September 26), and Milton (Category 3, landfall October 9). All three storms fall in one season and one region, which holds the broad context roughly constant while the storms differ in both intensity and their order through the season.

The three sources add a second dimension: how the same events were discussed in different kinds of online spaces. Each storm is analyzed within a fixed window of about five days around landfall (one extra day for Helene), with days_from_landfall = 0 on the landfall day.

The study draws on three sources, each a different voice. The Facebook data are two Florida meteorologists, Denis Phillips and Greg Dee, and the people who commented on their pages; Fall 2024 ISP students collected it by hand. The Reddit community data are organic public discussion across nine subreddits, collected with the Arctic Shift API. The White House data are the U.S. government's own voice (u/whitehouse46) and the public replies to it, collected through an Arctic Shift author search. All three sources share the same per-storm windows, so the comparison across platforms stays fair.

**Facebook (prior collection)**

The Facebook data came from three Fall 2024 ISP students, one per storm, who collected it by hand because Facebook's restrictions on scraping public pages blocked the automated attempts they tried first. Each student copied posts and comment threads from two Florida meteorologist pages, Denis Phillips and Greg Dee, into spreadsheets. Comments were taken under Facebook's "Most Relevant" ordering, capped at about 200 per post and 10 replies per thread, and images were skipped. Those constraints carry forward as limitations of the Facebook source: hand entry, comment selection biased toward high engagement, and timestamps recorded at the post level rather than per comment. The three files used different schemas, so a standardization step merged them into one facebook_master.csv (60,688 rows) on a shared schema before re-scoring.

**Reddit (community) collection**

The Reddit data come from the Arctic Shift API, which serves historical posts and comments by date range. The collection script worked one subreddit and one storm window at a time, pulling every post in the window and then the full comment tree under each post. Both queries used the posts/search and comments/search endpoints with limit=100, ascending sort, and a cursor on created_utc. To stay within Arctic Shift's limits, the script paused 1.5 seconds between calls, retried with backoff whenever it hit a rate limit, and sent an academic User-Agent. Collection dropped nothing. Every row got a soft keyword_hit flag so relevance could be settled later instead of at collection time: a case-insensitive, word-boundary match on the storm name or a small fixed vocabulary (hurricane, storm, flood, power, weather, outage, category, fema, noaa). Each row also carries provenance fields: hurricane, source_type, subreddit, created_utc, and a derived created_date.

The nine subreddits fall into two groups: storm-tracking communities (r/TropicalWeather, r/hurricane, and the named-storm subs) and the places the storms hit (r/florida, r/tampa, r/sarasota, r/Georgia, r/NorthCarolina, r/asheville). The two interns split the collection. One took Debby and Helene, pulling each subreddit across its whole window; the other took Milton, pulling only the full comment trees of on-topic posts. Raw, the three storms come to about 210,000 comments and 6,300 posts.

**Reddit (community) processing**

The raw per-subreddit files passed through four steps: schema alignment, cleaning, windowing, and relevance filtering.

Because the collection was divided between the two interns, the batches arrived under slightly different conventions, so a normalization step reconciled them onto one shared schema before the merge. The change that carries downstream is recomputing keyword_hit per row, which keeps that column consistent across all three storms. Posts and comments were then merged onto a single schema but held in separate raw layers, since their fields differ.

Cleaning dropped deleted and empty rows ([deleted], [removed], blank: 15,187) and rows under three words, where VADER is unreliable (another 12,795). A deduplication pass on row id found none.

Windowing has more effect on Reddit than on Facebook, because Reddit timestamps each comment individually: popular hurricane threads keep collecting replies for months, pushing days_from_landfall as far as +648. Restricting each row to its storm's window removed 10,211 and brought reddit_clean.csv to 178,917 rows. A later revision set the pre-landfall window to five days before landfall for Debby and Milton, lining the three storms up on a common axis. Helene stops at four days before rather than five: the storm only formed on September 22, 2024 ([Hurricane Helene](https://en.wikipedia.org/wiki/Hurricane_Helene)), so the earlier day predates it and holds no hurricane discussion.

Relevance is measured at the thread level. A storm keyword appears in only about 15% of in-window rows on its own, which understates what is actually on topic, since a reply buried in a hurricane megathread belongs to the storm whether or not it repeats the keyword. The thread-level rule keeps a comment if it matches a keyword or if its parent post does, which raises coverage from 15% to 44.3%; a comment-only filter would have discarded about two-thirds of the legitimate replies. After 439 bot and automod rows are removed, reddit_relevant.csv holds 123,829 rows. Topical subreddits come through almost intact; the geography subreddits keep only their on-topic threads.

**Reddit (White House) collection**

The White House account, u/whitehouse46, is treated as its own lane. An Arctic Shift author search on the handle pulled its full comment trees, cleaned with the same deleted/removed and sub-three-word rules used on community Reddit. No keyword or window filter applies here, since a White House hurricane thread is on topic by definition. Posts are tagged government, comments government_response. The account was created on 2024-10-08, the day before Milton's landfall, so it has data for Helene (posted after the fact) and Milton but none for Debby. Raw collection gave 18 posts and 5,381 comments; after cleaning, whitehouse_threads.csv holds 4,454 rows (18 posts, 4,436 comments).

**VADER sentiment scoring**

All three sources were scored with one scorer, the standalone emoji-aware vaderSentiment package (Hutto & Gilbert, 2014), so that any difference between platforms reflects the data and not the tool. For each text VADER returns neg, neu, and pos (which add to 1) and a normalized compound score in [−1, +1]. The labels are compound ≥ 0.05 positive, ≤ −0.05 negative, and anything between them neutral. Empty or non-string text counts as neutral. Scoring runs at the document level, the whole post or comment as one unit, matching how the Facebook data was originally scored. A sentence-level pass on long comments is left for future work.

The Facebook corpus was re-scored through this pipeline to replace the prior students' scores, which had used inconsistent thresholds. The re-score reproduced the old per-row scores exactly on 90.9% of comparable rows; every remaining difference traces to the emoji-aware lexicon or to text-cleaning normalization. That match confirmed the pipeline behaved correctly before it ran on the new data.

To separate who started a thread from how people reacted, each source is scored at the posts level and the comments level separately rather than pooled, since a post and a comment are different kinds of utterance. The table below gives the per-corpus distributions; the storm-by-storm comparisons follow.

| Corpus | Level | N | Mean compound | % pos | % neu | % neg |
| --- | --- | --- | --- | --- | --- | --- |
| Facebook | posts | 952 | +0.008 | 34.9 | 21.0 | 44.1 |
| Facebook | comments | 59,736 | +0.170 | 45.5 | 37.1 | 17.4 |
| Reddit community | posts | 3,317 | +0.082 | 41.3 | 27.6 | 31.1 |
| Reddit community | comments | 120,512 | +0.059 | 41.8 | 26.8 | 31.4 |
| White House | posts | 18 | +0.418 | 61.1 | 27.8 | 11.1 |
| White House | comments | 4,436 | +0.036 | 40.0 | 27.1 | 32.9 |

The comments are the real cross-platform comparison, since on every platform they are the public reacting to something. The posts are not equivalent in the same way: a "post" is a different kind of object on each one, a meteorologist's broadcast on Facebook, an official statement from the White House, or the opening of a community thread on Reddit. So the posts row reads better as initiating content than as a like-for-like contrast. One number needs a caveat: the 18 White House posts are too few for statistics, while the 4,436 White House comments carry them.

**Three-way comparison**

The two comparison tables, Facebook against Reddit community against White House (one for posts, one for comments), were built directly from each source's VADER-scored files. Within each source, the rows are summarized per storm (N, mean compound, and the positive/negative/neutral shares), and the per-source summaries are stacked into one table. White House has no Debby data, as noted.

**Posts**

| Source | Storm | N | Mean compound | % pos | % neg | % neu |
| --- | --- | --- | --- | --- | --- | --- |
| Facebook | Debby | 254 | +0.007 | 32.3 | 49.2 | 18.5 |
| Facebook | Helene | 322 | +0.010 | 34.8 | 46.0 | 19.3 |
| Facebook | Milton | 376 | +0.007 | 36.7 | 39.1 | 24.2 |
| Reddit community | Debby | 246 | +0.117 | 43.9 | 28.0 | 28.0 |
| Reddit community | Helene | 861 | +0.085 | 40.8 | 30.8 | 28.5 |
| Reddit community | Milton | 2,210 | +0.077 | 41.2 | 31.5 | 27.2 |
| White House | Helene | 13 | +0.498 | 69.2 | 7.7 | 23.1 |
| White House | Milton | 5 | +0.211 | 40.0 | 20.0 | 40.0 |

**Comments**

| Source | Storm | N | Mean compound | % pos | % neg | % neu |
| --- | --- | --- | --- | --- | --- | --- |
| Facebook | Debby | 16,199 | +0.199 | 48.9 | 15.7 | 35.4 |
| Facebook | Helene | 14,229 | +0.192 | 47.7 | 15.5 | 36.9 |
| Facebook | Milton | 29,308 | +0.144 | 42.5 | 19.3 | 38.2 |
| Reddit community | Debby | 8,766 | +0.086 | 44.4 | 29.6 | 26.0 |
| Reddit community | Helene | 32,707 | +0.078 | 42.8 | 29.6 | 27.6 |
| Reddit community | Milton | 79,039 | +0.048 | 41.1 | 32.4 | 26.5 |
| White House | Helene | 2,979 | +0.032 | 40.5 | 33.8 | 25.7 |
| White House | Milton | 1,457 | +0.044 | 39.0 | 31.0 | 30.0 |

At the comments level the order is the same for every storm: Facebook is the most positive audience, Reddit community sits in the middle, and White House replies are the least positive. In Facebook and Reddit, mean compound declines across the season, from Debby in August to Milton in October. This is a chronological pattern rather than an intensity one: Helene (Category 4) is more intense than Milton (Category 3) yet sits in the middle, so the decline should not be read as a storm-intensity effect without further testing. At the posts level the meteorologist broadcasts are the most negative-leaning openers, which fits their warning vocabulary, while the official White House posts are strongly positive but rest on tiny N (Helene 13, Milton 5). These tables inform the cross-platform hypothesis (H1) and feed the intensity (H3) and government-communication (H7) work.

### Limitations

- Facebook selection bias: the "Most Relevant" sort, the 200-comment and 10-reply caps, and hand collection push the Facebook sample toward high-engagement comments; comment timestamps are only at the post level.
- VADER is lexicon-based, so it struggles with sarcasm and weather slang, and very short or emoji-only text drifts neutral.
- Document-level scoring: long Reddit comments are not split into sentences.
- Corpus imbalance: Milton is 65.6% of the relevant Reddit corpus.
- White House timing: no White House data for Debby,  and the White House with only 18 posts (Helene 13, Milton 5), that row is too small for statistical claims.
