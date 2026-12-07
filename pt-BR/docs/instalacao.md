# Instalação

[Documentação](README.md) · [English](../../docs/installation.md)

## Requisitos

- Linux com BlueZ (`bluetoothd`) em execução.
- Python 3.10+ para a CLI, com os bindings Python de D-Bus do sistema.
- GNOME Shell 46 para a extensão; seus metadados declaram apenas a versão 46.
- Compilador de schemas GSettings para instalação e ferramentas de empacotamento GNOME para gerar o ZIP.
- Para notificações da CLI, PyGObject com libnotify ou um comando `notify-send` funcional e uma sessão gráfica com suporte a notificações.

Exemplo de dependências para Ubuntu 24.04 / sistemas baseados no Debian:

```bash
sudo apt update
sudo apt install -y python3-dbus python3-gi gir1.2-notify-0.7 libglib2.0-bin
```

Em outras distribuições, instale as ferramentas correspondentes. Este fork não validou uma nova instalação no Fedora nem versões mais recentes do GNOME Shell.

## Instalar pelo código-fonte

Execute como usuário comum em uma sessão GNOME compatível:

```bash
git clone https://github.com/kayo-willian/bt-battery.git
cd bt-battery
./install.sh
```

O instalador verifica dependências, compila schemas GSettings, substitui a extensão existente em `~/.local/share/gnome-shell/extensions/bt-battery-monitor@local` por um link simbólico para o repositório local, cria um lançador da CLI em `~/.local/bin/bt-battery` e tenta habilitar a extensão.

Mantenha o repositório local no mesmo lugar. Faça backup de qualquer extensão ou lançador existente nesses caminhos antes da instalação; o script os substitui. Não execute o instalador com sudo. Verifique se `~/.local/bin` está no PATH.

Se o GNOME Shell não reconhecer a extensão recém-vinculada no Wayland, encerre a sessão e entre novamente antes de executar:

```bash
gnome-extensions enable bt-battery-monitor@local
```

## Instalar apenas a CLI

Na raiz do repositório, com os bindings D-Bus do sistema instalados:

```bash
python3 -m venv --system-site-packages .venv
.venv/bin/python -m pip install .
.venv/bin/bt-battery --help
```

Isso mantém a instalação Python isolada e permite acesso aos bindings do sistema. O ambiente virtual não disponibiliza automaticamente um comando em `~/.local/bin/bt-battery`; o serviço systemd incluído espera esse caminho. Use diretamente o ambiente virtual ou configure o serviço por conta própria. As notificações gráficas também exigem as dependências citadas.

## Empacotar e instalar apenas a extensão

Nenhum pacote publicado foi encontrado nas Releases deste fork durante a atualização da documentação. Gere o pacote localmente em um ambiente GNOME compatível:

```bash
./package.sh
gnome-extensions install dist/bt-battery-monitor@local.shell-extension.zip --force
gnome-extensions enable bt-battery-monitor@local
```

Encerre a sessão e entre novamente, se necessário. Escolha a extensão vinculada ao código-fonte ou a instalação via ZIP; ambas usam o mesmo UUID. O script gera o pacote em `dist/`.

## Desinstalar

Para o instalador pelo código-fonte:

```bash
./uninstall.sh
```

O script desabilita e remove o serviço de usuário opcional, desabilita a extensão, remove seu link/diretório instalado e o lançador da CLI. Não exclui o repositório local nem redefine GSettings.

Para uma instalação somente da extensão via ZIP:

```bash
gnome-extensions uninstall bt-battery-monitor@local
```

Para a CLI instalada em ambiente virtual, desinstale com o pip desse ambiente ou remova o ambiente dedicado.
