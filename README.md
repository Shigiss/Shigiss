[![XFiction — Once fiction. Now reality.](assets/portal.svg)](https://xfiction-lab.shigis.chatgpt.site/)

# Sigitas Pečiukaitis

**GenAI & Automation Engineer** · Vilnius, Lithuania · [XFiction](https://xfiction-lab.shigis.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/sigitaspeciukaitis/)

I design and build AI systems from the first process map to the API, evaluation suite and rollout. I’m especially interested in the moment a system has to decide whether it has enough evidence to act.

![Tools I work with — Python, FastAPI, n8n, SQLite and Odoo](assets/stack.svg)

[![Try to break my AI. Open XFiction Agent Lab with English and Lithuanian examples.](assets/lab.svg)](https://shigiss.github.io/xfiction-agent-lab/)

**You have 11 lamps.** A customer writes, “We’ll take 10 lamps, could 12 fit the same budget?” Would your agent flag a shortage?

[**Try it in your browser →**](https://shigiss.github.io/xfiction-agent-lab/) Change a few words and see which ones drive the stock check. The demo runs locally in your browser. In a separate experiment, I tested how often two small language models changed their answers when I reordered the choices.

[Source & local API](https://github.com/Shigiss/xfiction-agent-lab) · [Model results](https://github.com/Shigiss/xfiction-agent-lab/tree/main/benchmarks) · [Engineering notes](https://github.com/Shigiss/xfiction-agent-lab#engineering-notes)

## Four more decisions you can test

| [![Order evaluation · 10 confirmed, 1 remaining](assets/orders.svg)](https://xfiction-lab.shigis.chatgpt.site/#orders) | [![Invoice approval · bank details changed](assets/invoice.svg)](https://xfiction-lab.shigis.chatgpt.site/#invoice) |
| :---: | :---: |
| [Live demo](https://xfiction-lab.shigis.chatgpt.site/#orders) · [Code](https://github.com/Shigiss/llm-evaluation-lab) · [Tests](https://github.com/Shigiss/llm-evaluation-lab/actions/workflows/tests.yml) | [Live demo](https://xfiction-lab.shigis.chatgpt.site/#invoice) · [Code](https://github.com/Shigiss/agentic-invoice-pipeline) · [Tests](https://github.com/Shigiss/agentic-invoice-pipeline/actions/workflows/tests.yml) |

| [![Offline sync · uncertain finish time](assets/offline.svg)](https://xfiction-lab.shigis.chatgpt.site/#reports) | [![Evidence-based RAG · same score, different answer](assets/search.svg)](https://xfiction-lab.shigis.chatgpt.site/#search) |
| :---: | :---: |
| [Live demo](https://xfiction-lab.shigis.chatgpt.site/#reports) · [Code](https://github.com/Shigiss/offline-sync-engine) · [Tests](https://github.com/Shigiss/offline-sync-engine/actions/workflows/tests.yml) | [Live demo](https://xfiction-lab.shigis.chatgpt.site/#search) · [Code](https://github.com/Shigiss/evidence-based-rag) · [Tests](https://github.com/Shigiss/evidence-based-rag/actions/workflows/tests.yml) |

The demos use fictional data. Each repository contains a standalone Python example, an architecture diagram and tests. Run `python demo.py` from any project root with Python 3.11+. The default runs work offline.

## The shortage two readers missed

Both readings of a Lithuanian order agreed on three units. The number detector they shared missed the word *trimis*. The system sent the order to review without flagging that only two units were available.

The earlier prototype chose the right next step in **39 of 40 simulated order histories** and found **11 of 12 shortages**. The Python order lab reproduces the failure with a new example and includes a separate 20-case evaluation.

[Read the failure analysis](https://github.com/Shigiss/llm-evaluation-lab/blob/main/FINDINGS.md) · [Inspect the regression test](https://github.com/Shigiss/llm-evaluation-lab/blob/main/tests/test_orders.py) · [Compare local models](https://github.com/Shigiss/llm-evaluation-lab#compare-local-language-models)
