# Summary
When running Independent Component Analysis (ICA), one often has the challenge of annotating which ICA components to exclude (if they are deemed part of a heart beat, eye blink, muscle artifact, line noise, or other reasons) vs which components to keep (because they are deemed brain signal). This annotation process is considered highly subjective since it relies on the user. `mne-icalabel` is attempting to make the process more systematic by relying on a machine learning model, but the gold-standard as of now is still a human annotation.

# How to annotate?

Here is an excellent tutorial from UCSD, where there is a walk-through guide on how to annotate different ICA components based on various visual features of the IC signal.

https://labeling.ucsd.edu/tutorial/labels

Here is a web-app framework also from UCSD, where one can practice labeling real ICA components.

https://labeling.ucsd.edu/labelfeedback

# References

- Youtube series on ICA: https://www.youtube.com/watch?v=kWAjhXr7pT4
- MNE-Python tutorial on what ICA does: https://mne.tools/stable/auto_tutorials/preprocessing/40_artifact_correction_ica.html
- Paper on describing ICA labeling: https://www.sciencedirect.com/user/identity/landing?code=eFgBnbQRFvMiuQM9GZB2NY5u9xkxgVPU8G8B-POV&state=retryCounter%3D0%26csrfToken%3D8c6d35bd-a6ec-46c4-a63c-60abd4f59424%26idpPolicy%3Durn%253Acom%253Aelsevier%253Aidp%253Apolicy%253Aproduct%253Ainst_assoc%26returnUrl%3D%252Fscience%252Farticle%252Fpii%252FS0165027015000928%253Fvia%25253Dihub%26prompt%3Dnone%26cid%3Darp-0fb71bcf-a5b9-494d-98de-c59ed8faaf6e
