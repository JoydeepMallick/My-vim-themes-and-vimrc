# This is the latest file I use daily

Its curated to support unix/linux style

## Things to install in wsl2

- Jetbrains Mono Nerd Font
- clangd and c++ library (if you want to run c++, and get syntax completion, not mandatory)
  ```sh
  sudo apt update && sudo apt install -y clangd
  ```
- nodejs (follow instructions from website)
- python (for some code snippets, not mandatory)
- git (see online, set global username and email first)

To setup git once to avoid entering passwords (i.e. token as of now) once and use vim fugitive directly use below in wsl terminal
```sh
git config --global credential.helper store
git push
```
For password, entry PAT for github account and everything works.
