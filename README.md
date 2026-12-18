# NetGenuine™

**NetGenuine™ is the straight-up AI detector from [NetProjects™](https://netprojects.com/).** Human or AI? Paste any text and get a straight answer. When the text does not give a clear signal, we say "Not sure" instead of guessing.

NetGenuine™ is available now at [netprojects.com/netgenuine-ai-detection](https://netprojects.com/netgenuine-ai-detection).

## The three answers

Every check ends with one of three answers:

- **"Likely human"**: we found no clear AI signal. This is not a guarantee that a person wrote the text.
- **"Likely AI"**: the text reads as AI. This is a strong hint, not proof.
- **"Not sure"**: the signal is weak or unclear. We say so instead of forcing every text into human or AI.

Under the answer is a score from 0 to 100 that shows how strong the signal is. Under 40 we say "Likely human", over 50 "Likely AI", and in between "Not sure". The report also highlights the passages that drove the answer, so you can read them yourself.

A result is a signal, not proof. It can get a human text wrong, especially plain, formal, technical or non-native English, and it can miss AI text that has been edited, mixed or paraphrased. We need at least 80 words to give a score. Never use a result on its own to accuse or reject anyone. NetGenuine™ is not built for automatic grading, discipline or hiring decisions.

## Try it free

- **Hugging Face playground:** [Try it free on Hugging Face](https://huggingface.co/spaces/netprojects/netgenuine-playground)
- **Free plan, no card:** [Start free](https://netprojects.com/netgenuine-ai-detection). A free account gives you 5,000 words a day (60,000 a month), up to 1,500 words a check.
- **Web app:** [Open the NetGenuine™ web app](https://netprojects.com/netgenuine-ai-detection/app)
- **Chrome extension:** [Get the NetGenuine™ AI detector for Chrome](https://chromewebstore.google.com/detail/netgenuine-ai-detector-ch/kdphghommdhokkcjdlhicpplbaeabchj). Select some text on any page, or check the whole article, and get the same verdict as on the site.

## API

Send a text and get back the same verdict and score as the app. Make an API key in the app. The API is included in every paid plan and uses its monthly words; Free accounts use their 5,000 free words a day.

```bash
curl -X POST "https://netprojects.com/netgenuine-ai-detection/api/v1/check" \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "Content-Type: text/plain" \
  --data-binary @essay.txt
```

```python
import os, requests
r = requests.post(
    "https://netprojects.com/netgenuine-ai-detection/api/v1/check",
    headers={"X-API-Key": os.environ["NETGENUINE_KEY"]},
    json={"text": text},
)
print(r.json()["verdict"], r.json()["score"])
```

Example response:

```json
{
  "verdict": "human",
  "score": 18,
  "words": 412,
  "words_left": 287540,
  "scoring_version": "g1-netgenuine-2026-12-14"
}
```

- Send the text as JSON `{"text": "..."}` or as the plain body (`text/plain`). Send the key as `X-API-Key` or as `Authorization: Bearer`.
- Texts need 80 words or more; up to 1,500 words a call on Free and 3,000 on paid plans.
- The verdict is `human`, `mixed` or `ai` (`mixed` is shown as "Not sure"); the score is 0 to 100, and higher means more likely AI.
- Errors come back as JSON with a code: `too_short`, `too_long`, `rate_limited`, `quota_exceeded`, `unauthorized` or `unavailable`.

Full details are in the [API section of the product page](https://netprojects.com/netgenuine-ai-detection#api).

## How we test

We test every version of the model on held-out writing by people and by AI before it ships. The method, the texts and the results are on our [How we test](https://netprojects.com/netgenuine-ai-detection/how-we-test) page.

---

© 2026 Internet Projects Ltd. All rights reserved. See [LICENSE](LICENSE). No part of this repository may be copied or reused without written permission.

By [NetProjects™](https://netprojects.com/)
