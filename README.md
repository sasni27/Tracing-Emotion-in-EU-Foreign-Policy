# Tracing-Emotion-in-EU-Foreign-Policy
Pipeline for scraping EU foreign policy data and performing emotion analysis using the EmoRoBERTa processing model

This repository contains code to scrape EU foreign policy documents from the EU's Consilium database, first scraping the URLs and then scraping the text within each URL as txt files. Each txt file includes the date-time, title, and text of the press release, statement, or announcement. The code also contains the pipeline for pre-processing and running this data through EmoRoBERTa, a large language model for emotion analysis. The code has various statistical analysis that can be used on the resulting emotion scores.

The initial URL of the code can be changed for any type of analysis, granted the necessary filters and time span are applied on the Consilium site. There is then instructions within the code on what needs to be changed for various analysis. 
Please note that the Consilium website changes frequently, and the embedded functions to pull, ie, the date and titles may need updated.

This code was created by PhD Fellow Sasha Nielsen at the Department of Global Studies, Aarhus University, Denmark. 
For questions, please contact Sasha Nielsen at sasni@cas.au.dk.
