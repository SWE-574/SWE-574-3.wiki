Jargons:

**Codemod approach** — instead of manually editing 35 test files to replace `assert response.status_code == 200` with `assert_api_response(response, 200)`, Yusuf wrote a script (`sweep_status_assertions.py`) that parses the code as an AST (syntax tree) and rewrites it automatically. It's like a smart find-and-replace that understands code structure.

**Hook specs** — the new test files for the 5 React hooks (`useWebSocket`, `usePolling`, etc.). These test the actual behavior of the hooks — things like "does it reconnect after a disconnect?" and "does it clean up properly when the component unmounts?" — rather than just checking that the code runs without crashing.

