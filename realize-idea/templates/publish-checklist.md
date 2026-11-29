# Publish Checklist

Complete before any publish or share action. Record results in the ledger.

## State
- [ ] All work committed on the preserved branch; pushed to a private remote
- [ ] User approved spec; final verification passed with evidence
- [ ] Staged-diff scan clean before each commit; outgoing-range scan clean before push (`<upstream>..HEAD`, or HEAD tree plus all reachable history for a first push); images manually reviewed and made from mock/test data
- [ ] Current branch preserved; remote confirmed private (no remote: push pending, cannot publish from git host)

## Boundary
- [ ] Deployable app lives in its own subtree: `<path>`
- [ ] Ledger, research, briefs, task files, evidence and notes are outside it
- [ ] Build run from that subtree; artifact listed
- [ ] Artifact searched for internal paths, notes, names, tokens, keys, `.env`
- [ ] Source maps and dev files excluded or consciously accepted

## Secrets and build
- [ ] No secrets in git history, logs, ledger, or client bundle
- [ ] Build inputs bound via host secret mechanism (names only declared)
- [ ] Any public-prefixed env var contains nothing sensitive

## Access
- [ ] Hosting choice presented with tradeoffs; user decision quoted in ledger
- [ ] Visibility chosen by user (private / team / public); quoted in ledger
- [ ] **Explicit final go-ahead** quoted in ledger, given after the boundary evidence above was shown (hosting or visibility choice alone is not a go-ahead)
- [ ] Any password prompt or client-side gate is described as a soft gate, never security
- [ ] Real protection (if needed) is server-side auth or private hosting

## If the security review blocks
1. Read the finding in full; record it in the ledger.
2. Move flagged material outside the deployable subtree; delete only with user approval; rotate and tell the user if a secret leaked (no history rewrite without approval).
3. Rebuild, rerun the boundary checks above.
4. Commit, push, then republish.
5. Second block: stop and escalate to the user with findings and options. Never bypass.

## After publish
- [ ] Smoke test the live result (browser for web); redacted screenshot evidence
- [ ] Ledger updated with URL, visibility, commit
