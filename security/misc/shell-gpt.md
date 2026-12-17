# Introduction

+ ShellGPT is a command-line helper that uses a large language model (LLM). The command is `sgpt`.
+ It generates shell commands, code snippets, and short answers in the terminal.
+ It supports bash, zsh, PowerShell, and other shells.
+ It can work as a chat with saved sessions, and it can suggest a command from a plain-English request.
+ By default, it uses the OpenAI API and needs an API key. The provider and model are configurable.
+ ShellGPT is not a security tool. It is a productivity tool. Treat its output as a draft from a helpful stranger: check it before you run it.

# How it works

```
 your prompt / piped file  --->  sgpt  --->  LLM API  --->  answer / code / shell command
                                    |
                                    +-- shell mode (-s): asks Execute / Describe / Abort
                                    +-- code mode (-c): returns only code
                                    +-- chat mode: keeps the conversation in a cache file
                                    +-- REPL mode: interactive loop
```

+ `sgpt "question"` sends the prompt to the model and prints the answer.
+ `sgpt -s "request"` sends a request for a shell command. It shows the command and asks for approval. You can execute, describe, or abort.
+ Piped data goes into the prompt. `git diff | sgpt "write a commit message"` sends the diff to the model.
+ The API key and the settings are stored in `~/.config/shell_gpt/.sgptrc`. The key is in a plain file, so protect that file.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install shell-gpt
```
+ The package provides the `sgpt` command.

2. **Install with pipx (other Linux systems):**
```bash
$ pipx install shell-gpt
```

3. **First run and API key:**
```bash
$ sgpt "hello"
```
+ On the first run, ShellGPT asks for the OpenAI API key and saves it in `~/.config/shell_gpt/.sgptrc`.
+ You can also use the environment variable:
```bash
$ export OPENAI_API_KEY="sk-..."
```

4. **Change the config file:**
```bash
$ nano ~/.config/shell_gpt/.sgptrc
```
+ Common keys: `OPENAI_API_KEY`, `API_BASE_URL`, `DEFAULT_MODEL`, `CHAT_CACHE_PATH`, `REQUEST_TIMEOUT`.

5. **Ask a normal question:**
```bash
$ sgpt "What is the fibonacci sequence"
```

6. **Generate a shell command and choose whether to run it:**
```bash
$ sgpt --shell "find all json files in current folder"
```
+ Use `-s` for short:
```bash
$ sgpt -s "show which process listens on port 8080"
```
+ ShellGPT shows the command and the prompt `[E]xecute, [D]escribe, [A]bort:`. Read the command before you press `e`.

7. **Print the shell command without the prompt (for a pipe):**
```bash
$ sgpt -s "find all json files in current folder" --no-interaction
$ sgpt -s "find all json files in current folder" --no-interaction | pbcopy
```

8. **Generate code only:**
```bash
$ sgpt --code "solve fizz buzz problem using python"
$ sgpt --code "solve fizz buzz problem using Python" > fizz_buzz.py
```
+ Use `-c` for short.

9. **Send input from stdin:**
```bash
$ git diff | sgpt "Generate a git commit message for my changes"
$ docker logs -n 20 my_app | sgpt "check logs, find errors, and give possible solutions"
```

10. **Use a chat session:**
```bash
$ sgpt --chat conv1 "please remember my favorite number is 4"
$ sgpt --chat conv1 "what is my favorite number plus 4?"
$ sgpt --list-chats
$ sgpt --show-chat conv1
```

11. **Start the interactive REPL:**
```bash
$ sgpt --repl temp
```

12. **Install the shell hotkey:**
```bash
$ sgpt --install-integration
```
+ Restart the shell after this. `Ctrl+L` then puts a suggested command on the current input line. See a prompt at the `sgpt>` prompt and type the request.

13. **Show the help:**
```bash
$ sgpt --help
```

## Options

+ `-s, --shell` — ask for a shell command and offer to execute it.
+ `--no-interaction` — in shell mode, print the command and exit without asking.
+ `-c, --code` — ask for code only.
+ `--chat <name>` — continue or start a named chat session.
+ `--list-chats` — list the saved chat sessions.
+ `--show-chat <name>` — print a saved chat session.
+ `--repl <name>` — start the interactive REPL loop.
+ `--install-integration` — add the shell integration to your shell rc file.
+ `--model <name>` — use this model.
+ `--help` — show all options.

## Notes

+ Kali: `sudo apt install shell-gpt`. The package is Python and uses `python3-openai`.
+ Arch: use the AUR, or `pipx install shell-gpt`.
+ Check the model name in your config. The default model changes with new ShellGPT releases. Set `DEFAULT_MODEL` to a model that your account can use.
+ ShellGPT sends your prompt and any piped input to the API provider. Do not pipe client data, passwords, tokens, or private keys unless your contract and your provider terms allow it.
+ A generated command can be wrong or destructive. In shell mode, read the whole command before you approve it. `sudo`, `rm -rf`, `dd`, and `chmod -R` deserve extra care.
+ The `.sgptrc` file stores the API key in plain text. Set its permissions with `chmod 600 ~/.config/shell_gpt/.sgptrc`. Do not commit it to git.
+ ShellGPT caches chats and requests in `/tmp/shell_gpt/` by default. Clear that folder if the data is sensitive.
