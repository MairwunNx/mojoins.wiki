AI wrote parts of the documentation and some of the code: the serializers and the effects at first, then the 2.0 rewrite with languages by IP. AI also writes the commit messages from the changes.

Every week an autopilot in GitHub Actions runs Claude on the repository: it updates the dependencies and the game version, fixes what breaks, and pushes. When what the plugin ships changed, it runs the release too. Its workflow is `.github/workflows/autopilot.yml`.

**Next:** [Releasing](Releasing)
