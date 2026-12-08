# Moly Leelatham

Data & AI Lead (growth) at CLARK (insurtech, UK, Switzerland and Germany), and an applied AI engineer working on agents, evals and measurement. Based in London, from Bangkok.

I came from an economics, management and econometrics background, and I taught myself applied AI engineering. I am interested in turning qualitative, unstructured human signals into quantitative, structured ones, and in proving they hold up.

## Selected projects

**[signal-agentic-paid-media](https://github.com/molyleelatham/signal-agentic-paid-media)**. Media-buying engine that works out bids with LOESS, Bayesian cold-start shrinkage and Thompson sampling across Meta and Google, and keeps a human in the loop on creative decisions. 1st at the Cursor x Thrad hackathon, 2026. Python, FastAPI, Redis/Celery, Alembic.

**[warmth-event-lead-intelligence](https://github.com/molyleelatham/warmth-event-lead-intelligence)**. iOS/watchOS app for networking at events. On-device wake-word detection and speech recognition pick up contact names, extract people and companies, score leads against an ideal customer profile, and sync them to a CRM. 2nd at Zero's 2026 GTM Hackathon. FastAPI on Cloud Run, Firestore, Terraform.

**[Baan-Safe](https://github.com/molyleelatham/Baan-Safe)**. Flood-hotline triage from the Mubit hackathon (The Night Shift, London). Routine calls take a rules-only fast path; medical, rescue and uncertain cases go to NVIDIA Nemotron via Mubit, then to an operator to accept or reject. Fine-tuned SetFit and LoRA models are on Hugging Face.

**[vanna-federated-fx-execution](https://github.com/molyleelatham/vanna-federated-fx-execution)**. Federated FX execution-intelligence prototype on Flower. Five simulated desks train privately (XGBoost bagging, or FedAvg with SecAgg+), and typed agents assess last-look, counterparty and margin risk. Cambridge Collaborative Agent Hackathon 2026. Python.

**[neural-ad-creative-analyzer](https://github.com/molyleelatham/neural-ad-creative-analyzer)**. Upload an ad image for SAM-based segmentation, colour and branding detection, predicted brain-region engagement, and a comparison against benchmarks. FastAPI, PostgreSQL, Next.js, deployed on Render.

**[fashion-week-trend-intelligence](https://github.com/molyleelatham/fashion-week-trend-intelligence)**. Tracks the 2026 runway seasons (NYFW, LFW, MFW, PFW) for 15 luxury houses. Scrapes Vogue Runway, BoF and Reddit, scores sentiment with RoBERTa, finds themes with BERTopic, and shows the results in a Next.js dashboard with a GPT-4o chat. Python, FastAPI.

## At work

Internal. No public code.

I work on Growth Brain, a market-intelligence MCP server and agent on AWS. It does multi-market retrieval and context routing, and it fails closed when a source is missing. An offline retrieval eval caught that 88% of pages were mislabelled as transactional from URL slugs.

I built a Bayesian hierarchical geo-targeting model on ONS fertility, housing and income indices: +67% profitability, +40% volume.

I also work on policyholder digital twins.

## Also

An outside-in eval of [Exa's /search](https://exa-pitch.vercel.app) ranking: 60 finance and legal queries, an LLM judge with kappa 0.84, and nDCG@10.

**Stack.** Python, PyTorch/transformers, FastAPI, SQL, GCP, Next.js.

[molyleelatham.com](https://molyleelatham.com) · [LinkedIn](https://www.linkedin.com/in/moly-leelatham/)
