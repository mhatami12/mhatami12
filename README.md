<div align="center">

<img src="dist/header.svg" width="100%" alt="Maryam Hatami, Applied AI Engineer. MSc in NLP, University of Trier." />

<img src="dist/skyline.svg" width="100%" alt="My contributions this year as a 3D city" />

<img src="dist/stack.svg" width="100%" alt="Language stack" />

</div>

### About me

Applied AI Engineer, currently doing my **MSc in Natural Language Processing** at the University of Trier, with **eight years of backend development** (PHP/Laravel, Node.js, Python) behind me.
I build and evaluate **LLM systems**, and I care most about finding out where they fail, and why.

### What I'm working on

**[RAG assistant for the M.Sc. NLP, Universität Trier](https://github.com/mhatami12/nlp_chatbot)** · student research assistant · goes into production end of December 2026
- Modular Python/LlamaIndex pipeline: query rewriting → hybrid retrieval (bge-m3 in ChromaDB + spaCy keyword retriever) → cross-encoder reranking → filtering → generation with Qwen2.5-7B on vLLM → deterministic validation
- Load tests with 1,000 questions from real student e-mails at 50 concurrent requests, plus an adversarial set (multilingual, out-of-scope, manipulative inputs)
- Stage-level tracing with request IDs, so every wrong answer can be traced to one stage
- Deployed as Docker containers on a GPU server, with GPU memory sized from the KV-cache needs under load

**LLM Attribution & AI-Generated Text Detection** · Research Case Study, M.Sc. NLP · group project
- Responsible for the zero-shot statistical methods (Log-Likelihood, Log-Rank) and their comparison with fine-tuned transformer models
- Scoring pipeline with GPT-2 Medium (mGPT for Portuguese) and a logistic-regression classifier, evaluated on MGTBench, Ghostbuster, a Tweets dataset and Oliveira
- Reproduced the MGTBench paper experiments and explained why the statistical methods transfer well to unseen essays (score separability and threshold transfer, not text length)
- Question-context scoring on TruthfulQA, inspired by the Binoculars paper, evaluated with bootstrap confidence intervals

**Backend before AI** · most recently the PHP/Laravel backend of [Blossom](https://www.blossomapp.com), with event-driven microservices, RabbitMQ, MySQL and MongoDB

### Looking for

An **internship or working student role** in AI/NLP, LLM applications or backend engineering, in **Luxembourg or near Trier**, from January 2027.

**Connect:** [LinkedIn](https://www.linkedin.com/in/maryam-hatamy)

<sub>The cards above rebuild daily from my GitHub activity with a small GitHub Action. The RAG assistant's code is public in [nlp_chatbot](https://github.com/mhatami12/nlp_chatbot), and I'm happy to walk through it in a call.</sub>
