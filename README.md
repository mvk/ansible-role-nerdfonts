# Ansible Role NerdFonts

![](https://github.com/ctorgalson/ansible-role-nerdfonts/workflows/Molecule%20Test/badge.svg)

An Ansible role for installing [Nerd Fonts](https://www.nerdfonts.com/) on Linux and macOS.

In the current iteration, avoiding full clone of the big repository, it supports downloads either:

- Individual font files list
- Full font directory list

## Requirements

No special requirements.

## Role Variables

| Variable name        | Default value                                           | Description                                                     |
| -------------------- | ------------------------------------------------------- | --------------------------------------------------------------- |
| `nf_user`            | `''`                                                    | The name of the user to install the fonts for. Required.        |
| `nf_group`           | `not set`                                               | The group of the user to install the fonts for. Required.       |
| `nf_linux_fonts_dir` | `/home/{{ nf_user }}/.local/share/fonts/NerdFonts`      | The default location to install fonts on Linux systems.         |
| `nf_macos_fonts_dir` | `/Users/{{ nf_user }}/Library/Fonts`                    | The default location to install fonts on macOS systems.         |
| `nf_repo_url`        | `https://github.com/ryanoasis/nerd-fonts`               | Git repository URL                                              |
| `nf_branch`          | `master`                                                | Git repository branch                                           |
| `nf_prefix`          | `patched-fonts`                                         | The prefix for patched fonts subfolder                          |
| `nf_raw_fonts`       | `{{ nf_repo_url }}/raw/{{ nf_branch }}/{{ nf_prefix }}` | The remote directory from which to download raw font files.     |
| `nf_single_fonts`    | `[]`                                                    | A list of paths to individual fonts relative to `nf_raw_fonts`. |
| `nf_full_fonts`      | `[]`                                                    | A list of font names to download all their files.               |

**NOTE:** Please See Example Playbook below.

## Dependencies

No special dependencies.

## Example Playbook

```yaml
---
- name: Ansible Role NerdFonts sample playbook.
  hosts: all
  vars:
    nf_user: "molecule"
    nf_group: "{{ nf_user }}"
    nf_single_fonts:
      - "UbuntuMono/Regular/complete/Ubuntu Mono Nerd Font Complete.ttf"
      - "AurulentSansMono/complete/AurulentSansMono-Regular Nerd Font Complete.otf"
    nf_full_fonts:
      - "FiraCode"
      - "JetBrainsMono"
  tasks:
    - name: "Include ansible-role-nerdfonts"
      include_role:
        name: "ansible-role-nerdfonts"
```

## License

GPLv3
