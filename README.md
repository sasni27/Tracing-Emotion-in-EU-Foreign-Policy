# Tracing Emotion Expression in EU Foreign Policy Using EmoRoBERTa
Pipeline for scraping EU foreign policy data and performing emotion analysis using the EmoRoBERTa processing model

This repository contains code to scrape EU foreign policy documents from the EU's Consilium database, first scraping the URLs and then scraping the text within each URL as txt files. Each txt file includes the date-time, title, and text of the press release, statement, or announcement. The code also contains the pipeline for pre-processing and running this data through EmoRoBERTa, a large language model for emotion analysis. 

The code contains various statistical analysis that can be used on the resulting emotion scores. This analysis structure corresponds to the analytical structure detailed in Nielsen, S. J. (2025). "Emotional Catalysts in European Union Foreign Policy: An Analytical Structure for Tracing Emotional Expressions Derived from the Full-Scale Invasion of Ukraine." [Unpublished Manuscript]. If you utilise this pipeline for your own research purposes, please cite the above article - as a methodological source if using the coding pipeline, and/or as a theoretical source if using the three-level analytical structure.

The initial URL of the code can be changed for any set of documents from the Consilium database, granted the necessary filters and time span are applied on the Consilium website. There are moreover instructions within the code on what needs to be changed for the various analyses if using a different dataset. 
Please note that the Consilium website changes frequently, and the embedded functions to pull, ie the date and titles, may need updated.

This code was created by PhD Fellow Sasha Juul Nielsen at the Department of Global Studies, Aarhus University, Denmark. 
For questions, please contact Sasha Juul Nielsen at sasni@cas.au.dk.
