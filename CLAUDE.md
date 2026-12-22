# CLAUDE.md

## What this is
SPINE (ICRA 2025): an LLM planner for missions with incomplete natural-language specifications. The LLM proposes a sequence
of behaviours over a graph of regions and objects; a validator checks it against the graph and returns feedback.

## Layout
- `src/spine/spine.py`: `SPINE` class. `request()` builds the prompt, `query_llm()` calls OpenAI `gpt-4o`, `try_parse()` reads
  the JSON reply, `extract_plan()` validates every step (known function, node exists, reachable, node type, arguments); up to 3 attempts.
- `src/spine/prompts/`: system prompt, behaviour API and five in-context dialogues.
- `src/spine/mapping/`: `graph_util.py` (networkx graph), `graph_sim.py` (hidden full graph revealed by `explore`),
  `frontiers.py` (frontier search in a costmap for `extend_map` and `explore_region`).
- `src/spine/class_llm.py`: second LLM prompt that picks the object-detector classes.
- `scripts/test_spine.py`: offline example, needs a graph file (none is shipped; `.gitignore` excludes `*json`).
- `ros/spine_ros/`: ROS 1 node for the Clearpath Jackal. Needs move_base, open_vocab_vision_ros (tracker, VLM) and a robot or simulator.

## Install and run
No dependency list upstream: numpy, scipy, networkx, opencv, openai. `src/spine` has no `__init__.py`, so
`find_packages("src")` in `setup.py` does not find `spine`; use `PYTHONPATH=src`.

## Docker section
`Dockerfile` (usage in its header), `docker/run_demo.sh`: C1-C3 `offline_checks.py` (no LLM), C4 `closed_loop.py` (paper Example
III.1 with a local stand-in LLM through Ollama), C5 upstream `test_spine.py`. `river_graphs.py` writes the example's graphs.
Never send requests to OpenAI from the demo: `OPENAI_BASE_URL` is fixed to 127.0.0.1 and the demo runs with `--network none`.
