# Custom Audiobookshelf build

This branch holds only patches and a GitHub workflow. The workflow builds the
latest official [Audiobookshelf](https://github.com/advplyr/audiobookshelf)
release with the patches below applied and publishes it as
`ghcr.io/jfearnside/audiobookshelf:latest`.

It runs daily, and whenever the patches change. It does nothing when the current
release has already been built with the current patches (image tag
`<version>-custom-<patch hash>`). If a new release breaks a patch, the build
fails and GitHub sends an email; regenerate the patch against the new tag.

| Patch | What it does |
|---|---|
| `0001-…My-Books-library-filter…` | Adds **My Books** to the library filter menu for every user. It shows the books tagged `req:<your username>`, the tags ReadMeABook writes when its "Tag requester" setting is on. |

Not for upstream: these patches are for one household's server and are not
offered as pull requests.
