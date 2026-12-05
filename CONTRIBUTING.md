# Contributing to Driftline

Driftline is an MIT-licensed reference implementation for product decisions backed by evidence. The pinned Decision Twin scenario follows a single case from conflicting evidence through human approval, an experiment outcome, and a reopened decision.

## Try the reference workflow

Follow the [pinned Decision Twin walkthrough](README.md#judge-it-in-60-seconds). Check [the deployment status](docs/STATUS.md) before using the hosted demo. Use the bundled scenario or synthetic examples when reporting issues. Keep customer data and credentials out of GitHub.

When testing the workflow, check that a named human approves the experiment and that the reopened decision retains the original evidence, approval, and result. These are good starting points for regression tests and documentation fixes.

## Make a change

1. For setup, follow the local development instructions in the [README](README.md). Use the local fixture path for changes that do not depend on a live integration.
2. Keep a pull request focused on one bug, documentation gap, or behavior change. Good first contributions include clarifying a confusing setup step or adding a regression test for a reproducible fixture issue.
3. Run the check for the area you changed:

   ```sh
   # From the repository root, after completing setup.
   (cd backend && uv run --extra dev pytest)
   (cd frontend && npm run build)
   ```

4. In the pull request, describe the scenario you tried, the expected behavior, the observed behavior, and which checks you ran.

If you adapt Driftline for another project, an issue with a link to your public implementation and a short description of what you reused would help us identify which examples and interfaces to maintain. Share only details you have permission to make public.
