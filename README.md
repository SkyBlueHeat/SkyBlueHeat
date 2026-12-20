# Bora Aydın

**Software Engineer · Full-stack development, automation, and software quality**

I’m a software developer based in Ankara, Türkiye. I build web applications and automation tools, and I’m especially interested in what happens when something fails: can I reproduce it, protect the fix with a test, and make the next failure easier to diagnose?

My professional software experience includes front-end development, application troubleshooting, and release checks. The projects below are independent work.

## Selected engineering projects

| Project | What to look at |
| --- | --- |
| [Aviora Showcase](https://github.com/SkyBlueHeat/Aviora-Showcase) | A career-management application with a React/TypeScript interface and Python desktop tooling. Start with the [backup tests](https://github.com/SkyBlueHeat/Aviora-Showcase/blob/cleanup-repo/backend_bridge/tests/test_backup.py) and [atomic-write failure tests](https://github.com/SkyBlueHeat/Aviora-Showcase/blob/cleanup-repo/tests/test_atomic_write_failures.py). |
| [EchoClaims](https://github.com/SkyBlueHeat/echoclaims) | A Java plugin for Paper servers. The [architecture notes](https://github.com/SkyBlueHeat/echoclaims/blob/main/docs/ARCHITECTURE.md) and [test suite](https://github.com/SkyBlueHeat/echoclaims/tree/main/src/test) make the application rules and state transitions easier to review. |
| [MotionKit](https://github.com/SkyBlueHeat/MotionKit) | A reusable motion-graphics system built with React, TypeScript, and Remotion. See the [composition source](https://github.com/SkyBlueHeat/MotionKit/tree/master/src/compositions) and [testing notes](https://github.com/SkyBlueHeat/MotionKit/blob/master/TESTING.md) for how typed inputs become frame-based video. |
| [WorldEcho](https://github.com/SkyBlueHeat/worldecho) | A Java/Paper project that records in-game events as persistent world memories. Its [architecture](https://github.com/SkyBlueHeat/worldecho/blob/main/docs/ARCHITECTURE.md) and [tests](https://github.com/SkyBlueHeat/worldecho/tree/main/src/test) show the domain model and how it is checked. |

## AI-assisted engineering and testing

I use coding agents to map unfamiliar code, break down a change, and compare implementation options. I review the diff and verify the behavior myself. A useful test protects a concrete behavior: an interrupted save should not destroy the last good state, and a case should not skip a required stage just because a request reached the API.

## Tools and interests

React, Next.js, TypeScript and JavaScript; Python and FastAPI; SQL/PostgreSQL and REST APIs; Playwright, Vitest, pytest, GitHub Actions and Docker. I’m currently interested in mobile integration testing, recoverable data workflows, and improving the evidence behind AI-assisted changes.

[Portfolio](https://bora-aydin-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/bora-aydn/)
