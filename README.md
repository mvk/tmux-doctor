# tmux-tpm-plugins-doctor
Tmux plugins doctor

## Assumptions

- It is assumed the reader knows what tmux is, what tpm is and what tpm compatible plugins are.

## State of affaris as of 2026-02-13

TPM seems to me a step in the right direction, however the user experience may be more difficult because of 2 **missing** capabilities:

1. the notion of version for a plugin, making it hard to not break users' systems upon installation or upgrade
2. keyboard shortcut conflict detection, making it hard for the users to avoid eventually digging up who is handling this non-working or conflicting shortcut/binding.

If you disagree, stop here and go away :)

## The short term vision

Following you have agreed to the [State of affaris](#state-of-affaris-as-of-2026-02-13) to the above state of affairs are 2 issues with tmux plugins it makes sense to improve it in 2 phases:
1. detection -> visualization -> suggestion
2. introduce a way to prevent this (we shall think about it later on)


### Phase 1

1. detect shortcut conflicts between the following "players" of the show:
  - console
  - terminal
  - desktop env
  - terminal emulator
  - shell (this may require to run over several shells), start with bash/zsh
  - tmux and its plugins
2. visualize the conflicts/discrepancies
  - conflicting descriptions
  - duplicated definitions
3. print suggestions how to re-align the above
4. introduce version syntax
    - as thin as possible in terms of code, probably needs very little effort
    - promoting to take care of proper tagging so that a plugin can be pulled by a tag
    - start asking

### Phase 2
3. 
## The longer term vision
