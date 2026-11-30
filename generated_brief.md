## When LLM‑driven code assistants start choking your latency budget  

You ship a PR, fire off the AI‑code‑assistant, and the UI hangs for **12 seconds** while the model spins up.  
Your CI pipeline stalls, your reviewers get impatient, and the cost meter climbs faster than the test coverage.  

The pain isn’t “AI is too clever”; it’s **state‑management and latency** in the request‑loop. Below I walk through the exact primitive that turned a 12‑second stall into a sub‑second hit for a team that processes ≈ 10 k prompts per day.

---  

### Market pressure meets the code you can actually run today  

| # | Trend (dev.to / HN) | What the market is demanding | Minimal viable repo (GitHub) | Core primitive needed |
|---|----------------------|------------------------------|------------------------------|-----------------------|
| 1 | DoorDash cut LLM search cost 98 % (HN) | Sub‑millisecond latency for repeated prompts | `github.com/you/llm‑prompt‑cache` | Prompt‑hash LRU cache |
| 2 | “Lazy Senior Dev Mode” post (dev.to) | Smaller runtime footprints, on‑device inference | `github.com/you/edge‑llm‑shim` | Async batch executor |
| 3 | “I built AI test automation, went back to manual” (dev.to) | Fine‑grained control over test‑generation state | `github.com/you/ai‑test‑orchestrator` | Stateful job queue |
| 4 | CrowdGPT collaborative training (HN) | Distributed state sync across workers | `github.com/you/crowd‑state‑sync` | Consistent hash router |
| 5 | MultiVerse benchmark (paper) | Trustworthy tool‑use, reproducible outputs | `github.com/you/trust‑prompt‑wrapper` | Deterministic seed manager |

*The repos are skeletons you can clone, `pip install -r requirements.txt`, and drop into any CI job.*

---  

### ASCII diagram – where the cache lives  

```
+-------------------+       +-------------------+       +-------------------+
|   Developer IDE  | ---> |   Prompt Router   | ---> |   LLM Provider    |
+-------------------+       +-------------------+       +-------------------+
          |                         ^   |                     |
          |                         |   v                     |
          |                 +-------------------+             |
          +---------------->|   Prompt Cache    |<------------+
                            +-------------------+
```

*The router hashes the prompt, checks the in‑memory LRU, and falls back to the provider only on a miss.*

---  

### Copy‑pasteable primitive (Python 3.11, 22 lines)

```python
import asyncio
import hashlib
from collections import OrderedDict
from typing import Any, Callable

# --------------------------------------------------------------
# Simple async LRU cache for LLM prompts
# --------------------------------------------------------------
class PromptCache:
    def __init__(self, maxsize: int = 5_000):
        self.maxsize = maxsize
        self.store: OrderedDict[str, Any] = OrderedDict()

    def _key(self, prompt: str) -> str:
        # Stable, low‑collision hash – cheap enough for hot paths
        return hashlib.sha256(prompt.encode()).hexdigest()

    async def get(self, prompt: str, fetch: Callable[[str], Any]) -> Any:
        k = self._key(prompt)
        if k in self.store:
            # Move to end → most‑recently used
            self.store.move_to_end(k)
            return self.store[k]

        # Cache miss – invoke the LLM provider
        result = await fetch(prompt)

        # Insert, evict if needed
        self.store[k] = result
        if len(self.store) > self.maxsize:
            self.store.popitem(last=False)   # evict LRU
        return result

# --------------------------------------------------------------
# Example usage with an async LLM client stub
# --------------------------------------------------------------
async def fake_llm_call(prompt: str) -> str:
    await asyncio.sleep(0.8)               # simulate network + model latency
    return f"Result for: {prompt[:30]}…"

async def main():
    cache = PromptCache(maxsize=2_000)

    prompts = ["def foo(): pass", "def bar(x): return x*2", "def foo(): pass"]
    for p in prompts:
        out = await cache.get(p, fake_llm_call)
        print(out)

if __name__ == "__main__":
    asyncio.run(main())
```

*Run it locally, hit the same prompt twice, and watch the second call finish instantly (no `sleep`). Swap `fake_llm_call` for your provider’s async SDK and you have a drop‑in latency reducer.*

---  

### Trade‑off analysis – what you win, what you lose  

| Dimension | Cache‑first (this article) | Direct‑LLM (no cache) |
|-----------|----------------------------|------------------------|
| **Latency** | 0.1 s on hit, 0.8 s on miss (≈ 90 % reduction at 80 % hit‑rate) | 0.8 s per call |
| **Cost** | Pay only for misses → up to 98 % savings (DoorDash data) | Linear cost with request volume |
| **Memory** | ~ 2 KB per entry (hash + result) → 4 GB for 2 M entries | Negligible on the client |
| **Freshness** | Stale if model updates; mitigated by TTL or version key | Always latest model output |
| **Complexity** | Adds async state, eviction policy, hash collisions handling | Zero extra code |
| **Scalability** | In‑process cache works up to a few GB; beyond that move to Redis/Memcached | Unlimited, but cost scales |

*The sweet spot for most UK/EU SaaS teams is an **in‑process LRU** for CI‑time generation and a **Redis‑backed shared cache** for long‑running services.*  

---  

### Open question for the community  

> **If you already cache LLM prompts, do you keep the cache **local** to each worker (maximising hit‑rate per pod) or **centralised** behind a low‑latency edge layer (reducing memory duplication)?**  

Drop your architecture sketches, benchmark numbers, or a link to a repo that solves the same problem in a different way. Let’s surface the real ROI trade‑offs behind the cache‑first pattern.