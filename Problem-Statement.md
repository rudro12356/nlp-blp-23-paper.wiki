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