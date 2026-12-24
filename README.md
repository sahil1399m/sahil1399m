<img width="100%" src="./assets/saitama.png" alt="Sahil Desai — AI engineering and computer vision. Saitama in red, gold and black manga ink." />

<p align="center">
  <b>VJTI Mumbai &nbsp; / &nbsp; Electronics &amp; Telecommunication &nbsp; / &nbsp; B.Tech</b><br/>
  <a href="https://linkedin.com/in/sahil-desai-665404341">LinkedIn</a> &nbsp; • &nbsp;
  <a href="mailto:sahildesai00112@gmail.com">Email</a> &nbsp; • &nbsp;
  <a href="https://leetcode.com/u/SahilDesai012/">LeetCode</a> &nbsp; • &nbsp;
  <a href="https://instagram.com/sahildesai_012">Instagram</a>
</p>

<p>I'm Sahil. I build computer vision models and AI agents. My favourite part is figuring out where a prediction came from, whether that means tracing an answer back to a document or finding the frames that tipped a video score.</p>

<h2>AIthentic 2.0 &nbsp; / &nbsp; Explainable deepfake detection</h2>

<p><b>Which frames made the model suspicious?</b> Upload a video to inspect all 20 frame scores, see which regions influenced the model with optional Grad-CAM heatmaps, and export a PDF report.</p>

<p><a href="https://aithentic-2-0.vercel.app"><b>Try AIthentic ↗</b></a> &nbsp; · &nbsp; <a href="https://github.com/sahil1399m/AIthentic-2.0">Source code</a> &nbsp; · &nbsp; <a href="https://github.com/sahil1399m/AIthentic-2.0#held-out-results">Test results</a></p>

<img width="100%" src="./assets/frame-scan.svg" alt="Illustrative scan of 20 frames. A few high scores still give a mean below the 31% decision threshold." />

<p><b>89.88% accuracy</b> &nbsp; · &nbsp; <b>0.9571 ROC-AUC</b> &nbsp; · &nbsp; 151 of 168 held-out FaceForensics++ C23 videos classified correctly.</p>

<details>
<summary><b>Why I changed the test split in version 2</b></summary>
<p>Imagine training on an original video and testing on a face swap made from it. The model could recognise the scene. The <a href="https://github.com/sahil1399m/AI_DEEPFAKE_FINAL_MODEL">first version</a> used a random split that allowed this possibility. In version 2, every source ID belongs to just one split. The datasets also changed, so the two accuracy figures aren't directly comparable.</p>
</details>

<details>
<summary><b>How a video becomes a verdict</b></summary>
<ol>
<li><b>Track.</b> YuNet tracks faces. MediaPipe landmarks capture blinks, jaw movement and head turns.</li>
<li><b>Select.</b> The sampler picks 20 face crops around those movements and fills gaps with clear frames. Too few usable crops produce an inconclusive result.</li>
<li><b>Score.</b> EfficientNet-B3 scores each crop. A mean of 0.31 or higher gives a “likely manipulated” verdict.</li>
<li><b>Inspect.</b> Users can opt in to retain crops for heatmaps. The optional Gemini explanation receives numerical results only.</li>
</ol>
<p><code>PyTorch</code> · <code>Next.js</code> · <code>FastAPI</code> · <code>Supabase</code> · <code>Vercel</code> · <code>Railway</code></p>
</details>

<h2>More projects</h2>

<h3><a href="https://github.com/sahil1399m/startup-blueprint-ai">Asterion ↗</a> &nbsp; / &nbsp; Startup research</h3>
<p><b>Lenovo LEAP AI Hackathon 2.0 finalist</b> · Formerly VentureIQ</p>
<p>Turns a startup idea into a research-backed plan. A cross-encoder reranks documents from ChromaDB. When the evidence is weak, the system revises the search before drafting the plan. A four-agent mentor handles follow-up questions.</p>

<h3>SentinelAI &nbsp; / &nbsp; Network intrusion detection</h3>
<p>Pairs XGBoost with Isolation Forest to flag attacks and unusual traffic. A seven-node LangGraph workflow investigates the alerts. The classifier reached approximately <b>0.966 macro F1</b> on CICIDS2017.</p>

<h3><a href="https://github.com/sahil1399m/FinGuard-AI">FinGuard-AI ↗</a> &nbsp; / &nbsp; Financial investigation</h3>
<p>Maps transactions as a graph so reviewers can spot potential fraud rings and track suspicious activity through a case review.</p>

<h3><a href="https://github.com/sahil1399m/BillWiseLocal">BillWise Local ↗</a> &nbsp; / &nbsp; Offline invoice processing</h3>
<p>Reads invoices with Tesseract OCR, extracts fields with a local language model and validates them before saving expenses in SQLite. The documents stay on the user's machine.</p>

<h2>Beyond the projects</h2>

<ul>
<li><b>Open source</b> · Merged a contribution to <a href="https://github.com/sahil1399m/Inheritance2k25">VJTI Community of Coders’ Inheritance 2025</a>.</li>
<li><b>Problem solving</b> · Solved <a href="https://leetcode.com/u/SahilDesai012/">300+ LeetCode problems</a>. I practise DSA in C++.</li>
<li><b>Cybersecurity</b> · Completed a virtual internship with VOIS for Tech, Edunet Foundation and AICTE.</li>
<li><b>Research</b> · Co-wrote a paper on the original AIthentic with Team CodePagloos.</li>
</ul>

<details>
<summary><b>Tools I use</b></summary>
<p><b>Languages</b> &nbsp; Python · C++ · JavaScript · SQL<br/>
<b>Models and vision</b> &nbsp; PyTorch · OpenCV · scikit-learn · XGBoost · NumPy · pandas<br/>
<b>Retrieval and agents</b> &nbsp; LangGraph · LangChain · ChromaDB · Gemini · Groq<br/>
<b>Apps and data</b> &nbsp; FastAPI · Next.js · Streamlit · PostgreSQL · SQLite · Git</p>
</details>

<details>
<summary><b>One punch. How many test cases?</b></summary>
<p>All of them. Especially the one where the video has no face.</p>
</details>

<hr/>
<p align="center"><b>Open to AI/ML internships and open-source collaborations.</b><br/>
<a href="mailto:sahildesai00112@gmail.com">sahildesai00112@gmail.com</a> &nbsp; / &nbsp; <a href="https://linkedin.com/in/sahil-desai-665404341">Connect on LinkedIn ↗</a></p>
