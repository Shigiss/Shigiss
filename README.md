# Sigitas Pečiukaitis

**GenAI & Automation Engineer** · Vilnius, Lithuania

I take AI systems from the first process map through API design, implementation and testing. One question shapes how I build them. **When should an agent act, and when should it ask a person?**

[XFiction](https://xfiction-lab.shigis.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/sigitaspeciukaitis/)

## Would you flag a shortage?

> We’ll take 10 either way. Could we get 12 for the same price?

You have 11 in stock. The customer ordered 10. They only asked about the price of 12. If the agent treats the last number as the order, it flags a shortage that doesn’t exist.

I built a rental assistant that ties each quantity to the customer’s exact words. In **40 simulated order histories**, it chose the right next step **39 times** and caught **11 of 12** stock shortages.

[Try the same order with different stock levels →](https://xfiction-lab.shigis.chatgpt.site/#orders)

## Three more systems you can test

| Demo | What to try |
| --- | --- |
| [Invoice review for Odoo](https://xfiction-lab.shigis.chatgpt.site/#invoice) | Approve an invoice after the supplier’s bank details change. A final check blocks the draft. |
| [Offline repair reports](https://xfiction-lab.shigis.chatgpt.site/#reports) | Increase the device’s clock error until the system can no longer tell whether work finished before a hold. |
| [Semantic search](https://xfiction-lab.shigis.chatgpt.site/#search) | Pick a question and compare the top MiniLM match with the source text. Does it actually answer the question? |

These demos use fictional data. The order demo uses preset interpretations, and the search demo uses precomputed embeddings.

**Tools I work with** · Python, FastAPI, SQLite, n8n, Odoo, Qwen and MiniLM.
