# Terraform CLI
## Debian / Ubuntu

* Подготовка к установке
```bash
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common
```

* Добавляем ключ
```bash
wget -O- https://apt.releases.hashicorp.com/gpg | \
    gpg --dearmor | \
    sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg
```

* Добавляем репозиторий
```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
    https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
    sudo tee /etc/apt/sources.list.d/hashicorp.list
```

```bash
sudo apt update
```

```bash
sudo apt-get install terraform
```

* Проверяем

```bash
terraform -help
```

# Настройка autocomplete
## Bash

```bash
touch ~/.bashrc
terraform -install-autocomplete
```

## ZSH

```bash
touch ~/.zshrc
terraform -install-autocomplete
```
---

# Ссылки
* [HashiCorp. Tutorial](https://learn.hashicorp.com/tutorials/terraform/install-cli)