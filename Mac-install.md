Install git and bash-completion

    brew install git bash-completion

Add to ~/.bash_profile

    [[ -r "/opt/homebrew/etc/profile.d/bash_completion.sh" ]] && . "/opt/homebrew/etc/profile.d/bash_completion.sh"

# Node
## Install node-build
    brew install node-build
    node-build --definitions
    node-build 16.13.1 ~/.nodes/node-16.13.11

## Install chnode
    brew tap tkareine/chnode
    brew install tkareine/chnode/chnode

Add to ~/.bash_profile

    source /opt/homebrew/opt/chnode/share/chnode/chnode.sh
