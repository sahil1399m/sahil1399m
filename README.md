<img src="./assets/first-panel.svg" width="100%" alt="Sahil Desai · Computer vision and AI agents · Don’t chase someone else’s idea of you. Be who you are." />

<p align="center">
  <a href="https://aithentic-2-0.vercel.app"><strong>Try AIthentic ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/sahil-desai-665404341/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://leetcode.com/u/SahilDesai012/">LeetCode</a> &nbsp; · &nbsp;
  <a href="mailto:sahildesai00112@gmail.com">Email</a>
</p>

I'm **Sahil**, an engineering student at **VJTI Mumbai** studying Electronics and Telecommunication with a minor in Data Science. I build computer vision models and AI agents. My favourite part is tracing a prediction back to the frame, document or transaction that changed it.

## Would you flag this video?

**[AIthentic 2.0](https://github.com/sahil1399m/AIthentic-2.0)** scores 20 face crops per video. Three frames in this example look suspicious. The model flags the video if the **average** score reaches **31%**. What's your call?

<img src="./assets/twenty-frames.svg" width="100%" alt="Illustrative frame scores. Three frames score 72%, 85% and 66%. The other 17 average 15%. A dashed line marks 31%." />

<details>
<summary><b>Reveal the verdict and check the maths</b></summary>

**Likely authentic.** The three peaks add up to 223 percentage points. The other 17 frames contribute 255. Divide 478 by 20 and the mean is **23.9%**, below the 31% threshold.

That's also a limitation of averaging. A brief manipulation can disappear in the mean. The report lets you inspect individual scores and, if you choose to retain crops, Grad-CAM heatmaps. These highlight regions that influenced the model. The example above uses illustrative scores.

</details>

<p><b>Held-out test</b> &nbsp; 151 of 168 videos correct &nbsp; · &nbsp; <b>89.88% accuracy</b> &nbsp; · &nbsp; <b>0.9571 ROC-AUC</b></p>

[Analyze a clip ↗](https://aithentic-2-0.vercel.app) &nbsp; · &nbsp; [Explore the sampler](https://github.com/sahil1399m/AIthentic-2.0/blob/main/backend/app/ml/frame_sampling.py) &nbsp; · &nbsp; [See the errors](https://github.com/sahil1399m/AIthentic-2.0#held-out-results)

<details>
<summary><b>Why I changed the test split after version 1</b></summary>

Imagine training on an original clip and testing on a face swap made from it. A model could recognise the room or the lighting. The [first version](https://github.com/sahil1399m/AI_DEEPFAKE_FINAL_MODEL) used a random split that allowed this possibility.

For V2, I grouped 1,200 FaceForensics++ C23 videos by source and checked that no source ID appeared in two splits. I compared seven configurations, chose a spatial EfficientNet-B3 and tuned the threshold on validation data. The datasets changed between versions, so their accuracy figures aren't directly comparable.

</details>

## Other things I've built

| Project | The engineering question |
| :--- | :--- |
| **[Asterion](https://github.com/sahil1399m/startup-blueprint-ai)** · [Demo ↗](https://startup-blueprint-ai.vercel.app) | **What if the first search misses the evidence?** The research assistant rewrites weak queries and reranks ChromaDB results before drafting a startup report. |
| **[FinGuard AI](https://github.com/sahil1399m/FinGuard-AI)** | **Where did the money go?** Four LangGraph agents investigate flagged transfers. A NetworkX graph lets reviewers follow transactions across accounts. |
| **[BillWise Local](https://github.com/sahil1399m/BillWiseLocal)** | **Can an invoice stay on your laptop?** Tesseract reads the page, a local language model extracts the fields and arithmetic checks catch mismatched totals before SQLite stores the record. |

## Beyond the code

- **AI intern** through IBM SkillsBuild and Edunet Foundation. I used IBM Granite to automate six-section startup research reports.
- **National finalist** at Lenovo LEAP AI Hackathon 2.0 and **top 5** among 50+ teams at VJTI's Inheritance showcase.
- **[300+ LeetCode problems](https://leetcode.com/u/SahilDesai012/)** solved in C++ and SQL.

<details>
<summary><b>Tools I reach for</b></summary>

| Work | Tools |
| --- | --- |
| Models and vision | Python, PyTorch, OpenCV, MediaPipe, scikit-learn |
| Retrieval and agents | LangGraph, ChromaDB, Gemini, IBM Granite |
| Apps and storage | FastAPI, Next.js, Supabase, PostgreSQL, SQLite, Docker |

</details>

<details>
<summary><b>One last test. What if the video has no face?</b></summary>

**Inconclusive.** Without 20 usable face crops, there's no score to average. [Here's the check in the code.](https://github.com/sahil1399m/AIthentic-2.0/blob/main/backend/app/ml/preprocessing.py)

</details>

---

<p align="center"><b>Open to AI/ML internships in Mumbai and remote roles in India.</b><br/>
<a href="mailto:sahildesai00112@gmail.com">sahildesai00112@gmail.com</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/sahil-desai-665404341/">Connect on LinkedIn ↗</a></p>
