# Mayur Patil

I’m a computer science student specializing in data science. I build tools that help people investigate missed defects, review fraud alerts, check for data leakage and compare search results.

[Portfolio](https://mayur-portfolio-c9zm.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/mayur1007/) · [Hugging Face](https://huggingface.co/mayur10)

## [Defect Atlas](https://github.com/mayur18-ai/defect-atlas)

**Can a model spot a chipped bottle rim after seeing only intact bottles?** I built a browser app that compares two anomaly detectors. Drop in a photo and rotate a 3D heatmap to see which regions each model flagged. Your photo stays on your device.

Across **1,725 test images** from 15 MVTec AD categories, PatchCore raised defect recall from **60.3% to 78.5%**. It caught 284 defects the baseline missed, lost 55 earlier detections and raised five more false alarms.

**[Try a sample batch](https://mayur18-ai.github.io/defect-atlas/)** · [Explore the missed defects](https://mayur18-ai.github.io/defect-atlas/lab/) · [Run it with Docker](https://github.com/mayur18-ai/defect-atlas#run-live-inspection-with-docker)

## [Review Queue](https://github.com/mayur18-ai/review-queue)

**Which applications should a fraud team review if it can check only 1%?** I trained LightGBM and logistic regression on synthetic bank applications, then tested both on a later month.

With **968 reviews**, LightGBM caught **271 fraud cases** against 248 for logistic regression. It still missed 1,157. The dashboard lets you change the review budget, trace a false alarm with TreeSHAP and compare error rates by age group.

**[Take the one-minute tour](https://mayur18-ai.github.io/review-queue/tour.html)** · [Open the dashboard](https://mayur18-ai.github.io/review-queue/) · [View the code](https://github.com/mayur18-ai/review-queue)

## [SplitGuard](https://github.com/mayur18-ai/splitguard)

**Has your model already seen the test data?** I built a Python package that checks for shared records, repeated groups and timing errors before training. A failed check can stop a training pipeline.

I ran SplitGuard locally on **903,157 synthetic applications** from Review Queue. The tuning, calibration and validation splits all passed checks for shared IDs, matching feature fingerprints and time order.

**[Install from PyPI](https://pypi.org/project/mayur-splitguard/)** with Python 3.11 or newer

```sh
python -m pip install mayur-splitguard
```

**[Reproduce a leak and fix it](https://github.com/mayur18-ai/splitguard#reproduce-a-leak)** · [Use the Python API](https://github.com/mayur18-ai/splitguard#python-api) · [View CI checks](https://github.com/mayur18-ai/splitguard/actions/workflows/checks.yml)

## [Evidence Bench](https://github.com/mayur18-ai/evidence-bench)

**When does combining two search methods make results worse?** I built a search lab to compare keyword and semantic rankings across **5,183 scientific abstracts**.

On 809 SciFact development queries, combining the rankings improved the average score (nDCG@10) from **0.6701 to 0.6942** over keyword search alone. It also made 93 queries worse. Open **Miss #317** to see a relevant paper drop from first place out of the top ten.

**[Try the benchmark](https://mayur18-ai.github.io/evidence-bench/)** · [Search the papers](https://mayur18-ai.github.io/evidence-bench/#search) · [Read the experiment](https://github.com/mayur18-ai/evidence-bench#does-reranking-help) · [View the code](https://github.com/mayur18-ai/evidence-bench)

## More projects

| Project | What you can try |
| --- | --- |
| [VisionVoice](https://github.com/mayur18-ai/Vision-Voice) | Move an object across the camera frame and hear its position change. Built with TensorFlow.js and browser speech. |
| [LLM Evaluation Dashboard](https://huggingface.co/spaces/mayur10/llm-evaluation-dashboard) | Compare responses from a retrieval-based assistant in a batch evaluation. The Gradio demo requires a Groq key. |

I'm looking for **machine learning and software engineering internships**. [Connect with me on LinkedIn](https://www.linkedin.com/in/mayur1007/).
