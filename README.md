# Ujjawal Chaudhary

B.Tech Computer Science student at Manipal University Jaipur. I build machine learning systems in Python and PyTorch, mostly computer vision, along with the services and tooling that run them. I'm looking for Python software engineering and AI/ML roles.

## Projects

### [KLA image restoration](https://github.com/Ujjawal0711/KLA-Image-restoration)

Joint 2× super-resolution and speckle denoising for semiconductor inspection images, built for the KLA problem at the i4C / SEMICON India Hackathon 2026. The organisers released no training data, so our team reverse-engineered the degradation model from the problem statement's slide deck and trained on synthetic pairs.

I owned the model, training and experiments. The final model is a 34.4M-parameter NAFNet trained on an 8 GB laptop GPU with mixed precision and EMA weights, over 13,358 ground-truth images. On 300 held-out images it beats the best classical baseline by 3.9 dB pSNR, raises SSIM from 0.51 to 0.70 and cuts LPIPS from 0.43 to 0.17. I also wrote up the five ideas that didn't help, test-time augmentation among them. [Live demo on Hugging Face](https://huggingface.co/spaces/Ujjawal0711/kla-image-restoration)

### [AquaSense](https://github.com/Ujjawal0711/AquaSense)

Identifies a fish species from a photo, across 639 species. A ConvNeXt-Tiny backbone with attention pooling and an ArcFace head turns the image into a 256-dimensional embedding. Matching runs in two stages: cosine similarity to per-class centroids picks the top 5 candidate species, then an exact inner-product search over their members ranks the result. Inference runs in-process behind a Flask API, with no external AI service. The architecture is adapted from Fishial.ai's open-source model.

### [email-triage-env](https://github.com/Ujjawal0711/email-triage-env)

An OpenEnv-compatible reinforcement learning environment where an agent routes customer support emails by category and priority. The dataset mixes English and Hinglish, since that is how many support emails in India are actually written. It has a FastAPI server, Pydantic schemas for actions and observations, dense shaped rewards clamped to [-1, 1], a trajectory grader and a Docker build for Hugging Face Spaces. Built for the Meta × Scaler School of Technology PyTorch Hackathon.

### [Finman](https://github.com/Ujjawal0711/Finman)

An LLM reads a pasted bank SMS or an uploaded bill photo and extracts the transaction (Groq by default, any OpenAI-compatible provider works), and a regex parser takes over when no API key is set. It's a personal finance tracker I built for a NoSQL databases course. The backend runs on MongoDB with Express and TypeScript. Daily totals are grouped by IST, category renames use multi-document transactions, and a benchmark script compares an index scan against a collection scan. 38 unit and integration tests run against an in-memory MongoDB with the AI provider faked.

### [neetcode-submissions](https://github.com/Ujjawal0711/neetcode-submissions)

My DSA practice log in Python, filed by NeetCode 150 topic. Each solution opens with the approach and its time and space complexity.

## Open source

- **Misago** (forum software built with Django): deleted a user search module left over from an older search system, after checking that nothing still used it and running the full test suite. ([#2248](https://github.com/rafalp/Misago/pull/2248), merged)
- **Aletheore** (code security scanner in Python): made its vulnerability check read the `[dependency-groups]` table in `pyproject.toml`, where `uv add --dev` puts dev packages. It used to skip them. ([#2052](https://github.com/Aletheore/Aletheore/pull/2052), in review)
- **Akkudoktor-EOS** (energy planner for homes with solar panels and batteries): one blank electricity price used to make it reject the whole price list, so there was no plan. Now it skips only the blank ones. ([#1832](https://github.com/Akkudoktor-EOS/EOS/pull/1832), in review)
- **ha-bambulab** (Home Assistant integration for Bambu Lab 3D printers): fixed Panda accessories never showing up, because their setup still called a function that had been removed. ([#2559](https://github.com/greghesp/ha-bambulab/pull/2559), in review)
- **QGIS**: rewrote the Training Manual's explanation of symbol levels. It said they change the order symbol layers are drawn in; they actually draw each level across all features before the next one. ([#11463](https://github.com/qgis/QGIS-Documentation/pull/11463), in review)

## Stack

- Languages: Python, C, SQL, TypeScript
- ML: PyTorch, torchvision, NumPy, Gradio, Hugging Face Spaces
- Backend: FastAPI, Flask, Pydantic, SQLAlchemy, MongoDB, Express
- Tools: Docker, Git

## Contact

[ujjawal.ary@gmail.com](mailto:ujjawal.ary@gmail.com) · [LinkedIn](https://www.linkedin.com/in/ujjawal-chaudhary-24a37031b/)
