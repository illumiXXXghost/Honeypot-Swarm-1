# Honeypot-Swarm-1
A recursive honeypot swarm engine that spawns up to 100,000 simulated lures. Built with glyph‑embedded functions (⚡, ☠, ✦, ∞, ☯), randomized temporal delays, JSON/base64 encoded payloads, and consequence‑driven recursion. Each honeypot whispers encoded data, logs every interaction, and extends consequence by spawning new lures based on decoded.


# honeypot_swarm.py
# Scalable swarm: 100,000 honeypots (simulated), glyph registry, JSON/base64 lure,
# tempest recursion, port scan deception, randomized 0–10s timers, decoding, and logging.
# Uses asyncio with bounded concurrency to avoid resource collapse.

import asyncio
import random
import json
import base64
import logging
from logging.handlers import RotatingFileHandler
from datetime import datetime
from typing import Dict, Any, List

# --- Logging setup (rotating to prevent log blowout) ---
logger = logging.getLogger("honeypot_swarm")
logger.setLevel(logging.INFO)
handler = RotatingFileHandler("honeypot_swarm.log", maxBytes=5_000_000, backupCount=5)
formatter = logging.Formatter("%(asctime)s [%(levelname)s] %(message)s")
handler.setFormatter(formatter)
logger.addHandler(handler)

# --- Sigil registry (special characters mapping to functions) ---
SIGILS: Dict[str, str] = {
    "⚡": "tempestuous_recursion",
    "☠": "simulate_port_scan",
    "✦": "encode_payload",
    "∞": "decode_payload",
    "☯": "honeypot_lure",
    "⛓": "consequence_extension"
}

# --- Core primitives ---

async def random_sleep(min_s: float = 0.0, max_s: float = 10.0, label: str = "") -> float:
    delay = random.uniform(min_s, max_s)
    if label:
        logger.info(f"sleep[{label}] -> {delay:.2f}s")
        handler.setFormatter(formatter)
logger.addHandler(handler)

# --- Sigil registry (special characters mapping to functions) ---
SIGILS: Dict[str, str] = {
    "⚡": "tempestuous_recursion",
    "☠": "simulate_port_scan",
    "✦": "encode_payload",
    "∞": "decode_payload",
    "☯": "honeypot_lure",
    "⛓": "consequence_extension"
}

# --- Core primitives ---

async def random_sleep(min_s: float = 0.0, max_s: float = 10.0, label: str = "") -> float:
    delay = random.uniform(min_s, max_s)
    if label:
        logger.info(f"sleep[{label}] -> {delay:.2f}s")
         state = "OPEN" if random.random() > 0.6 else "CLOSED"
        results[port] = state
        delay_min, delay_max = (5.0, 10.0) if state == "OPEN" else (0.0, 3.0)
        await random_sleep(delay_min, delay_max, label=f"☠port={port}:{state}")
        logger.info(f"scan result {port} -> {state}")
    return results

def encode_payload(data: Dict[str, Any]) -> str:
    """
    JSON -> base64 (allure).
    """
    s = json.dumps(data, separators=(",", ":"))
    encoded = base64.b64encode(s.encode()).decode()
    logger.info("✦ payload encoded")
    return encoded

def decode_payload(encoded: str) -> Dict[str, Any]:
    """
    base64 -> JSON (reveal). Logs failure without collapse.
    """
     try:
        s = base64.b64decode(encoded.encode()).decode()
        obj = json.loads(s)
        logger.info("∞ payload decoded")
        return obj
    except Exception as e:
        logger.error(f"∞ decode failed: {e}")
        return {"error": str(e)}

async def honeypot_lure() -> Dict[str, Any]:
    """
    Honeypot lure with seduction and recursive layers.
    """
    lure = {
        "signal": "hoot_of_owls",
        "event": "solar_eclipse",
        "temptation": random.choice(["forbidden_kiss", "hidden_key", "phantom_port"]),
        "fear_capacity": round(random.uniform(0.40, 0.90), 2),
        "recursion_depth": random.randint(1, 4),
             "timestamp": datetime.utcnow().isoformat() + "Z"
    }

    # Seductive layered pauses
    layers: List[float] = []
    for i in range(lure["recursion_depth"]):
        layers.append(await random_sleep(1.0, 10.0, label=f"☯layer={i+1}"))

    encoded = encode_payload(lure)
    return {
        "lure": lure,
        "layers_wait_s": layers,
        "encoded": encoded
    }

# --- Consequence extension: decoded payload can spawn more lures ---
async def consequence_extension(decoded: Dict[str, Any]) -> Dict[str, Any]:
    """
    Extends consequence: based on fear_capacity and temptation,
    probabilistically spawn child lures (without exceeding global caps).
    """
    fc = float(decoded.get("fear_capacity", 0.5))
    temp = decoded.get("temptation", "phantom_port")
    # Spawn probability modulated by fear capacity and temptation type
    base_p = 0.2 + (fc - 0.4)  # 0.2 to ~0.7
    mod = {"forbidden_kiss": 1.15, "hidden_key": 1.0, "phantom_port": 0.85}.get(temp, 1.0)
    p_spawn = max(0.05, min(0.90, base_p * mod))

    # Time tension imprint
    await random_sleep(0.5, 5.0, label=f"⛓p_spawn={p_spawn:.2f}")

    return {"spawn_probability": round(p_spawn, 3), "temptation": temp, "fear_capacity": fc}

# --- Honeypot unit ---

class Honeypot:
    def __init__(self, id_: int):
        self.id = id_
           async def run(self) -> Dict[str, Any]:
        logger.info(f"unit[{self.id}] start")
        storm = await tempestuous_recursion(0, max_depth=random.choice([2, 3]))
        scan = await simulate_port_scan(range(40 + (self.id % 16), 40 + (self.id % 16) + 6))
        lure_bundle = await honeypot_lure()

        decoded = decode_payload(lure_bundle["encoded"])
        consequence = await consequence_extension(decoded)

        out = {
            "id": self.id,
            "storm": storm,
            "scan": scan,
            "lure": lure_bundle["lure"],
                  "layers_wait_s": lure_bundle["layers_wait_s"],
            "encoded": lure_bundle["encoded"],
            "decoded": decoded,
            "consequence": consequence,
            "sigils": SIGILS
        }
        logger.info(f"unit[{self.id}] complete")
        return out

# --- Swarm orchestration ---

async def spawn_swarm(target: int = 100_000, concurrency: int = 500, burst: int = 1_000) -> List[Dict[str, Any]]:
    """
    Spawns a large honeypot swarm safely:
    - concurrency: caps parallel tasks
    - burst: batch size to avoid runaway memory
    Returns summaries (not full artifacts) to keep memory bounded.
    """
    sem = asyncio.Semaphore(concurrency)
    results: List[Dict[str, Any]] = []
       async def run_unit(idx: int):
        async with sem:
            hp = Honeypot(idx)
            data = await hp.run()
            # Summarize to avoid massive memory footprint
            summary = {
                "id": data["id"],
                "open_ports": [p for p, s in data["scan"].items() if s == "OPEN"],
                "fear_capacity": data["decoded"].get("fear_capacity"),
                "spawn_p": data["consequence"]["spawn_probability"],
                "temptation": data["decoded"].get("temptation"),
                "layers_wait_s": data["layers_wait_s"]
            }
                     # Log the summary; discard bulky verse from RAM
            logger.info(f"summary[{idx}] -> {summary}")
            return summary

    # Batch in bursts to keep memory stable
    idx = 0
    while idx < target:
        batch_n = min(burst, target - idx)
        tasks = [asyncio.create_task(run_unit(i)) for i in range(idx, idx + batch_n)]
        batch_results = await asyncio.gather(*tasks)
        results.extend(batch_results)
        logger.info(f"batch[{idx}-{idx+batch_n-1}] done")
        idx += batch_n

    return results

# --- Entry point ---

if __name__ == "__main__":
    # Warning: running full 100k with max 10s timers will take time.
    # Adjust for demonstration or let it run as a nocturnal ritual.
    TARGET = 100_000
    CONCURRENCY = 300   # tune based on machine/network
    BURST = 500         # keep memory bounded

    print(f"Summoning swarm: {TARGET} honeypots (concurrency={CONCURRENCY}, burst={BURST})")
    print("Sigils:", ", ".join(SIGILS.keys()))
    try:
        summaries = asyncio.run(spawn_swarm(target=TARGET, concurrency=CONCURRENCY, burst=BURST))
        print(f"Swarm complete. Summaries captured: {len(summaries)}")
        # Optional: write a final JSON index of summaries
        
    

            
