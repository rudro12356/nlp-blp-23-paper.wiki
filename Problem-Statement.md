* Identifying temporal concept drift in Bangla music related deep learning model + Training a model to be robust against concept drift
* Train model on music dataset → hypothesis: years after when it was trained, the model won’t perform well due to temporal drift

### Phases to the ML model preparation

1. Prepare Music dataset for the model and concept drift identification - R  
   **Link to dataset: https://docs.google.com/spreadsheets/d/1lC2kos_yi21VOq6pN-0mnuoZeBIBEoTKLllVs18fUGk/edit?usp=sharing**
    
2. Prepare BERT model to identify singers or year or genre from the dataset (this will be the target of temporal concept drift identification) - I

3. Identification of concept drift - R, I
    1. Use existing methods (e.g. DeepChecks) and pretrained models (1 or 2)

4. Analyzing the cases when concept drift occurs (EDA) - R
    1. Look if there are patterns in the model weight distribution that are contributing to the concept drift

5. How we can make improvements on the model - R, I
    1. Proposing a model that is robust against concept drift

### What is concept drift?
    
    P_t1 (Y|X) ≠ P_t2 (Y|X) → Here, Y is the label (or our prediction task), X is the input (lyrics or its distribution). Here, concept component is the posterior class probability P(Y|X) within temporal contexts t1 and t2. 
    
    - Scenario 1: t1 is pre-2000 and t2 is post-2000 and the task is to predict the name of the artist (Y). In this case, the context is the time t1 and t2.
    - Scenario 2: t1 is one artist and t2 is another artist and the task is to predict the timeline of the lyrics (X).

-### Newfound challenge:
If we use the verbatim lyrics as input (X), then say for lyrics of a song “ABC” written in 1995 will be no different in the year 2005. “ABC” will forever be considered a piece of lyrics written in the year 1995 (fact). So, the posterior class probability P_1995 (”ARTST-X”|”ABC”) will be equal to the posterior class probability P_2005 (”ARTIST-X”|”ABC”). Therefore, we will not be able to observe any concept drift if we use the verbatim lyrics as input (X).
    
    So, we will consider the distribution difference of the lyrics “ABC” and the distribution of some other lyrics “PQR”. We will define a “drift threshold” which will be a threshold of the distributional difference. If the distributional difference is within the “drift threshold”, we are ideally expecting the ML model to make a mistake. In such an occurrence, a predictive ML model will incorrectly predict either “ABC” to be from 2005 or “PQR” to be from 1995.

### Evaluation tasks:
    1. RQ1. Is “drift threshold” a good indicator of performance shift?
    2. RQ2. Does prediction performance (timeline prediction, artist prediction, genre prediction etc.) (F1-score, precision, recall) vary with/without concept drift correction
    3. RQ3. If a lyrics generator model M1 is unware of concept drift and a lyrics generator model M2 is aware of concept drift, will the difference in lyrics generation performance (evaluated in a user study) between M1 and M2 be statistically significant?