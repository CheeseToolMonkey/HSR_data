

## What the public traces directly provide

Based on the paper description, the public HSR traces mainly provide information about:

- serving wireless link quality,
- time-varying link behavior,
- and realistic terrestrial communication dynamics in a real HSR environment.

This is enough to model realistic **serving-link evolution** over time.

---

## What the public traces do not directly provide

The public trace source does **not** directly provide a complete multi-user wireless interaction map for the full JSRTO system.

In particular, the traces do not directly include:

- full cross-link channel state information (CSI),
- a complete interference matrix across all users and links,
- or the full space-ground coupling structure needed by the joint scheduler.

This is an important limitation because JSRTO solves a **joint scheduling and offloading problem**, which requires richer interaction information than a single serving-link trace alone.

---
