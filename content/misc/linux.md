---
title: "Linux"
---

## How to Check Disk Type SSD in Linux

ROTA shows if it is a HDD (1)

```
lsblk -d -o name,rota,size,type,mountpoints
```

## Pass password


```
echo "123" | sudo -S apt install vim
```

```
pkexec apt install vim
```

```
lxsudo apt install vim
```

```
gksudo apt install vim
```

## Get OSX icon theme

```
git clone https://github.com/ok9xnirab/macOs-icon-theme ~/.icons/La-Sierra
```

## Bash run from URL


```
curl -s http://example.com/script.sh | bash
```

```
wget -qO - http://example.com/script.sh | bash
```

## Disable kworker on Fedora

```
echo "disable" > /sys/firmware/acpi/interrumpts/gpe06
```