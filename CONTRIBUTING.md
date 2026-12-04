# Contributing to the CpapDash add-on

This repository is the Home Assistant add-on that runs [hms-cpap](https://github.com/hms-homelab/hms-cpap). The application itself lives in hms-cpap: a change to what CpapDash does goes there. A change to how the add-on starts it (`cpapdash/run.sh`), its options (`cpapdash/config.yaml`) or its documentation (`cpapdash/DOCS.md`) goes here.

## The rules

1. **Work in a fork.** Only maintainers can create branches in this repository. Fork it, work on a branch of your fork, and open the pull request against `main`.
2. **Sign your commits.** `main` accepts signed commits only (GPG, SSH or S/MIME). See GitHub's guide to [signing commits](https://docs.github.com/authentication/managing-commit-signature-verification/signing-commits).
3. **One approving review.** A maintainer reviews and merges. Force pushes and branch deletion on `main` are blocked.
4. **The `tests` check green.** It runs `tests/run_sh_test.sh`, every case of `run.sh`, and every one must pass. This is the add-on's coverage rule: `run.sh` is a POSIX shell script, which line-coverage tools cannot measure reliably, so a change to it comes with the cases that exercise it. A pull request from a fork runs CI once a maintainer approves the run.
5. **Leave the version alone.** `version` in `cpapdash/config.yaml` and the image tag in `cpapdash/Dockerfile` follow the hms-cpap release; the `track-cpapdash` workflow moves them when hms-cpap releases.
6. **No private data.** Never commit real sleep data, health information, serial numbers, names, IP addresses, passwords or tokens, in code, tests, logs or screenshots.

## Test on your machine

```bash
sh tests/run_sh_test.sh     # needs sh, jq and perl
```

A change to `run.sh` comes with a case in `tests/run_sh_test.sh` that fails without it.

## Issues

- **Add-on problems** (it does not start, an option is ignored, the data folder): [open an issue here](https://github.com/hms-homelab/hms-cpap-ha-addon/issues) with the add-on's log.
- **CpapDash problems** (a night, a chart, a machine): [open it in hms-cpap](https://github.com/hms-homelab/hms-cpap/issues).
- **Security problems:** open an issue that says only that you found one, with no details. A maintainer will contact you.

Remove anything private from logs first.

## License

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE).
