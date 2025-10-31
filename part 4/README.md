Reflection (5 pts)

Most challenging part

Defining fair, clinically meaningful features (and ensuring that they’re available in real time) is often the hardest: EHR data is noisy, missing, and recorded for billing rather than modeling, which requires careful engineering and clinician input.

How to improve with more resources/time

Collect more labeled prospective data, run pilot trials in a real clinical setting, add social determinants of health data, and invest in a robust MLOps pipeline (automated retraining, drift detection, CI/CD for models).

Diagram (5 pts)

Use the CRISP-DM style pipeline. Here’s an ASCII flowchart you can include (or recreate in draw.io / Lucidchart):

[Problem Definition] --> [Data Collection] --> [Data Preprocessing / Feature Engineering]
         |                                                   |
         v                                                   v
   [Stakeholder Review]                                [Model Development]
                                                         (train / tune / validate)
                                                              |
                                                              v
                                                     [Evaluation / Explainability]
                                                              |
                                                              v
                                                      [Deployment & Integration]
                                                              |
                                                              v
                                                    [Monitoring / Drift Detection]
                                                              |
                                                              v
                                                       [Retrain / Governance]