# patch_harness
Patch Harness is a small agent that reads a buggy repo, finds the fault, edits the code, and runs the tests until they pass. Here I will be using local models via Ollama (or free-tier APIs), and every change to the harness is scored against a suite of buggy repos so you can see what actually improves the pass rate.
