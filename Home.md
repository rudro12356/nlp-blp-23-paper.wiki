Welcome to the nlp-blp-23-paper wiki!

ACL EMNLP BLP Workshop, ACM ICCTA

## Phonemic Analysis of Bangla Lyrics

### Abstract
Bangla music is a treasure trove of cultural heritage that has been prevalent and thriving for more than a century. This paper presents a new Bangla music dataset with unique features that reflect the thematic, phonemic and stylometric evolution of Bangla music from the 20th to the 21st century. The dataset is accompanied by a thorough exploratory analysis to unfold the ever evolving elements of Bangla music from a temporal and lyrical perspective. Additionally, we show that our dataset is a good fit for various classification tasks using deep neural classifiers. We have strategically fine-tuned the BanglaBERT model to achieve an average accuracy of 60\% for various phonemic classification and artist identification from the lyrics.

### Related work and Conclusion
There is an existing work on Bangla music lyrics classification, as mentioned in the paper \cite{ahmed2022bangla}. In their study, the authors focused on genre label classification for Bangla music. Our dataset is built upon the motivation of their work, with the inclusion of timeline and multiple genres for the songs. This enables us to use binary encoding for multiple genre labeling. Another notable work in the field of Bangla Music dataset is presented in the paper by \cite{hossain2018banglamusicstylo}. In this study, a novel dataset is introduced, which is the first stylometric dataset comprising of Bangla music lyrics. None of these datasets used the multilabel genre labeling and did not include the timeline of the songs. 

We conducted a comprehensive phonemic analysis of Bangla song lyrics, a low-resource language often overlooked. Our research introduces novel datasets, including "Timeline" and "Mixed," to deepen our understanding of linguistic evolution in Bangla music. Additionally, our multi-label genre analysis uncovers the detailed relationship between phonemic patterns and diverse musical genres in Bangla music, enriching the broader field of music analysis. Future direction of exploration include cross-linguistic comparative studies, examining phonemic patterns in Bangla lyrics compared to other languages, and developing interactive songwriting tools that leverage phonemic analysis to aid songwriters in crafting lyrics with specific phonemic attributes.