# Install via Homebrew
```bash
brew install kubescape
```

The kubescape delivered by [official Homebrew](https://formulae.brew.sh/formula/kubescape#default) comes with git disabled.

If you want to have the git enabled one, you can install via the [homebrew-tap](https://github.com/kubescape/homebrew-tap):
```bash
brew tap kubescape/tap
brew install kubescape-cli
```

## Publishing process 
Homebrew-tap has a [workflow](https://github.com/kubescape/homebrew-tap/blob/main/.github/workflows/release.yml) that can auto bump the kubescape version in its own repository. That workflow will get triggered automatically by the [kubescape post release workflow](https://github.com/kubescape/kubescape/blob/master/.github/workflows/03-post-release.yaml) once a new release of kubescape is made.
