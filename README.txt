Datasets used is from Huggingface: S&P 500 earnings call transcripts
https://huggingface.co/datasets/kurry/sp500_earnings_transcripts
Earnings call transcripts for S&P 500 and US large caps, 2005–2025.

Analysis:
We have a pretty good dataset with alot of text. The name of this dataset indicates that it goes from 2005-2025, which will also say that there can be alot of caos and crisis fx the financial crisis in 2007 and Covid-19. These could be "fun" to look into, for there must be any sort of change when the companies are talking?
Well Covid-19 hit all of us, and it hit us global. Afterwards several prices skyrocket. Supply chains was damaged in a time. People hamstered even toilet papers.
So how do firms talk and promote themselves when things getting really hard? This leads to my analysis where I want to see if the tone or the speaches was changed in a very short time. This also leads to the following problem statement:
    How do firms communicate risk in earnings calls, and which risk types were most prominent before and at the start of COVID-19?

Description of LLM extraction process:
The LLM extraction process is conducted local by Ollama where the model llama3 has been used.
First there has been made an extraction prompt - which can be found as EXTRACTION_PROMPT. The focus here is to let the LLM know what it has to do, where the focus points are risks (and what types I want). Then it has to be extracted as a JSON object: {{
  "risks": [
    {{
      "risk_type": "...",
      "risk_description": "...",
      "sentiment": "negative" | "neutral" | "positive"
    }}
  ]
}}
If it cannot find anything, it has to return []

With the extraction prompt, it has to follow the extract_risks_for_text function. It has to look at the transcript, but it must only consider the first 4000 characters - we dont want to overload it, but we might miss some important keypoints.
Then the prompt must run, whereafter it should print out the JSON.

The extraction has been done at two times. One time before corona - so '2018-12-31 < EXTRACTION pre Covid-19 < '2020-01-01' and  '2020-01-01' <= EXTRACTION Covid-19 < '2021-01-01'. This is because I want to investigate if there is any change in earning calls.

To be nice for the model, I have made the df even smaller by using a random selection for both "timelines".

Network construction:
In both cases, before and in Covid-19, the reader would find three different netwoks.
The first network would show a very brief network analysis. There is not so much, only edge and nodes for company tickers. The network comes if the tickers share a common risk type  - so there might be someone with more than one edge?
That question leads us to the next network, where we can conclude there is some companies that share more risk types than others. This has been found from a weighted degree method. This changes from the two cases. Which is most likely should. But we cannot say anything about what risk types gives a network.
And this leads to the third and final network. Here we can see that there is a change for companies before and in Covid-19. But the two networks also have one thing in common, and that is the 'macroeconomic' risk type.

Conclusion
Firms primarily communicate risk in earnings calls by emphasizing external and systemic uncertainties rather than internal issues. Management typically frames risks as factors outside the firm’s direct control—such as changes in global markets, regulatory pressures, or unpredictable macroeconomic forces—to justify performance outcomes and manage investor expectations.

Based on the extracted data, the largest and most frequently mentioned risk type before and during the early stages of COVID-19 was macroeconomic risk. Companies repeatedly highlighted declining market activity, demand volatility, foreign exchange uncertainty, and broader economic instability. This category accounted for more than half of all extracted risks, indicating that firms perceived global economic conditions as the most significant threat to their performance during this period.

The second-largest risk category was regulatory risk, including references to forward-looking statements, compliance obligations, and government-driven uncertainty related to COVID-19. These mentions reflect how firms relied on regulatory guidance, reopening policies, and health regulations, making these external rules a major source of operational risk.

COVID-19 itself appeared explicitly in several risk descriptions, typically tied to production disruptions, demand shocks, and uncertainty regarding the pandemic’s duration and severity. This confirms that firms identified COVID-19 as an immediate and material risk early on.

Other categories—such as ESG, competition, and supply chain—were present but less dominant. They reflect ongoing strategic and operational challenges that continued alongside the pandemic but were overshadowed by macroeconomic and regulatory uncertainties.

In summary, firms communicated risk by focusing on external forces shaping their operating environment, with macroeconomic volatility emerging as the dominant risk type before and at the beginning of COVID-19. Regulatory uncertainty and direct pandemic-related risks formed the next layer of concern, shaping how companies framed their risk landscape during this critical period.




