# Contributing

The labs are meant to be worked through, not read. If you want to send a
change:

1. **Open an issue first** for anything bigger than a typo, so we agree on the
   shape before you write it.
2. **One change per pull request**, and a commit message about why rather than
   what.
3. **Run it before you send it.** Every pull request runs the same checks as
   `main`: shellcheck, the tests that need no cluster, the shared gates, and
   the full lab on a real kind cluster. A lab that stops being broken fails its
   own build, so `make up` and `make check` locally first.
4. **No credentials, kubeconfigs or output from a real cluster.** The secret
   scan will block it, and I would rather it did not have to.
