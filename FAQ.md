In this page, you can find frequently asked questions or issues on the dotfiles.

## Common Issues
### Missing $TODO_PATH for `todo`

+ You can fix it by exporting the environment variable via your shell to somewhere safe to store your to-dos. Example:
  ```sh
  export $TODO_PATH=$HOME/.cache/todofile
  ```