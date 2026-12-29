# Joey's NixOS Config

## What is this repository?
These are the configuration files for my NixOS setup(s).

## Install
```
git clone https://tangled.org/persn.tngl.sh/nixos-config ~/.dotfiles
```

```
sudo nixos-rebuild switch --flake ~/.dotfiles/#[host]
```
> Note: "[host]" here should be replaced with any defined host (currently "[vm](./hosts/vm)" and "[alaska](./hosts/alaska)")