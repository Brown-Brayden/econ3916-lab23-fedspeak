# econ3916-lab23-fedspeak
# Reading the Fed: FOMC Minutes as Data

## Objective
I turned the minutes of 243 FOMC meetings into numbers to see what word weights, word-list scores and clustering can and cannot tell me about the Federal Reserve.

## Methodology
- Loaded the minutes of 243 FOMC meetings, from 2 February 2000 to 29 July 2026.
- Cleaned the text: converted it to lowercase, kept letters only, removed stop words and reduced each word to its dictionary form.
- Built a TF-IDF matrix of 243 documents by 5,000 terms and ranked the terms by their average TF-IDF score.
- Scored each meeting for net sentiment and uncertainty using short word lists in the style of Loughran-McDonald.
- Plotted both scores over time and marked four events: the Lehman Brothers failure (September 2008), the 2013 taper remarks, the emergency COVID meeting (March 2020) and the first rate rise of 2022.
- Wrote my own function, `tfidf_score()`, which computes the TF-IDF score of one word in one document from the formula, and tested it against the lab's check.
- Compressed the TF-IDF matrix to 50 components, ran K-Means with K = 3 and measured the fit with the silhouette score.
- For the challenge, I split the meetings at March 2020. I compared mean net sentiment and mean uncertainty before and after with Welch t-tests, and I compared the share of meetings with net sentiment below zero.

## Key Findings
- **The top TF-IDF terms say more about the format of the minutes than about policy.** The top term by average TF-IDF was "messrs" (0.0548), which comes from the list of who attended. Eight of the top ten terms were month names, down to "april" (0.0437). "Loan" was the only top-ten word about the economy.
- **The word lists pick up 2008 but miss the other events.** Mean net sentiment across all meetings was 0.007020. The 2008 crisis shows clearly: net sentiment averaged -0.0037 in 2008, and the most negative meeting in the sample was 16 December 2008 (-0.0192). Uncertainty did not rise around the 2013 taper (0.0220) or COVID (0.0181 in 2020), compared with a sample mean of 0.0217. Net sentiment also stayed positive in 2022 (+0.0059). The word lists measure the words in the minutes, not the policy behind them.
- **My `tfidf_score()` function works, and it shows how IDF treats common words.** It gave "coronavirus" a score of 0.01852 in the 15 March 2020 minutes and passed the lab's check. "Tariff" scored 0.01205 in the 7 May 2025 minutes. "Inflation" scored 0 in every meeting because all 243 minutes use it. A word that appears in every document gets no weight in TF-IDF, however much it matters to the Fed.
- **The clusters follow document type and the 2008 break.** The 50 components kept 74.3% of the variance. K-Means with K = 3 gave a silhouette score of 0.167, so the clusters are not sharply separated.
  - One cluster of 27 documents is the January minutes from 2000 to 2022, the yearly organizational meeting. Their legal text ("shall", "authorization", "currency operation") makes them long: 10,801 words on average against 6,657 for the other 216 minutes.
  - The other two clusters split at the end of 2008: 79 documents up to October 2008 and 137 from 16 December 2008 on.
- **The tone has been more negative since March 2020, but uncertainty has not changed.** Mean net sentiment fell from 0.008107 in the 190 meetings before March 2020 to 0.003127 in the 53 since (Welch t = -4.39). The share of meetings with net sentiment below zero rose from 14% to 30%. Mean uncertainty barely moved, from 0.021894 to 0.021087 (p = 0.1987).
