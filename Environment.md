I'm a big fan of using [dev containers](https://containers.dev/) for bug bounty hunting and code-related work in general. Dev containers let you simply configure all the tools, scripts and config you need to work effectively in a dedicated environment. 

This repo uses a dev container that:

- Is based on a custom [dockerfile](https://github.com/JakobTheDev/bug-bounty/Dockerfile) that includes all the tools I need
- [Mounts a directory](https://github.com/JakobTheDev/bug-bounty/.devcontainer/devcontainer.json) that contains all my git repos, so that I can build tools in the container

My basic testing environment includes:

- Docker container (see [Dockerfile](https://github.com/JakobTheDev/bug-bounty/Dockerfile))
- Standard config (see my [config](https://github.com/JakobTheDev/config) repo)
- BurpSuite
- Firefox
- Terminal