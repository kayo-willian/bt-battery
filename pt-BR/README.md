<div align="center">

# BT Battery

Monitoramento de bateria de fones Bluetooth para Linux.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![GNOME Shell](https://img.shields.io/badge/GNOME%20Shell-46-4A86CF?style=flat-square&logo=gnome&logoColor=white)
![BlueZ](https://img.shields.io/badge/BlueZ-D--Bus-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
[![CI](https://img.shields.io/github/actions/workflow/status/kayo-willian/bt-battery/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/kayo-willian/bt-battery/actions/workflows/ci.yml)
[![Licença GPLv3](https://img.shields.io/badge/Licen%C3%A7a-GPLv3-2563EB?style=flat-square)](../LICENSE)

[![Read in English](https://img.shields.io/badge/READ%20IN%20ENGLISH-1E293B?style=for-the-badge)](../README.md)

</div>

Extensão do GNOME Shell e CLI em Python que exibem o nível de bateria Bluetooth e enviam notificações de bateria baixa.

| Componente | Finalidade |
| --- | --- |
| Extensão GNOME Shell | Indicador na barra superior, porcentagem e notificações |
| CLI Python | Saída no terminal, JSON, monitoramento contínuo e serviço opcional em segundo plano |

## Instalação

### Requisitos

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

### Instalar pelo código-fonte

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

### Instalar apenas a CLI

Na raiz do repositório, com os bindings D-Bus do sistema instalados:

```bash
python3 -m venv --system-site-packages .venv
.venv/bin/python -m pip install .
.venv/bin/bt-battery --help
```

Isso mantém a instalação Python isolada e permite acesso aos bindings do sistema. O ambiente virtual não disponibiliza automaticamente um comando em `~/.local/bin/bt-battery`; o serviço systemd incluído espera esse caminho. Use diretamente o ambiente virtual ou configure o serviço por conta própria. As notificações gráficas também exigem as dependências citadas.

### Empacotar e instalar apenas a extensão

Nenhum pacote publicado foi encontrado nas Releases deste fork durante a atualização da documentação. Gere o pacote localmente em um ambiente GNOME compatível:

```bash
./package.sh
gnome-extensions install dist/bt-battery-monitor@local.shell-extension.zip --force
gnome-extensions enable bt-battery-monitor@local
```

Encerre a sessão e entre novamente, se necessário. Escolha a extensão vinculada ao código-fonte ou a instalação via ZIP; ambas usam o mesmo UUID. O script gera o pacote em `dist/`.

### Desinstalar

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

## Utilização

### Indicador do GNOME Shell

Passe o mouse sobre o ícone de fone para ver o nome e o nível de bateria. Abra o menu para exibir a porcentagem na barra superior, alternar notificações ou solicitar uma atualização. As preferências de exibição e notificações são persistidas via GSettings.

A interface utiliza textos em português, como `Mostrar % na barra`, `Notificações de bateria` e `Atualizar agora`. A tradução da documentação não altera o idioma da aplicação.

Os alertas de conexão e bateria baixa utilizam limiares de 20%, 10% e 5%. Alertas repetidos são suprimidos até que a carga ultrapasse o limiar correspondente ou o dispositivo seja reconectado.

### CLI

Os exemplos abaixo pressupõem que o comando da CLI esteja no PATH.

```bash
## Lista dispositivos de áudio Bluetooth conhecidos pelo BlueZ
bt-battery

## Apenas dispositivos de áudio conectados
bt-battery --connected-only

## Inclui dispositivos Bluetooth que não são de áudio
bt-battery --all

## Monitoramento contínuo no terminal com notificações
bt-battery --watch --notify

## Saída JSON
bt-battery --json

## Altera o intervalo de consulta em segundos
bt-battery --watch --interval 15

## Executa em modo daemon apenas para notificações
bt-battery --daemon
```

O intervalo padrão dos modos watch/daemon é de 10 segundos. A saída JSON inclui identificadores dos dispositivos; oculte endereços Bluetooth e outros identificadores antes de compartilhar resultados de diagnóstico.

### Serviço opcional em segundo plano

Para monitorar notificações gráficas sem a extensão GNOME, o serviço de usuário incluído espera um executável em `~/.local/bin/bt-battery`. O instalador pelo código-fonte cria esse lançador.

```bash
mkdir -p ~/.config/systemd/user
cp systemd/bt-battery.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now bt-battery.service
```

O serviço executa `bt-battery --daemon --interval 15`. Evite utilizá-lo junto com a extensão se não quiser notificações duplicadas. Para desativá-lo:

```bash
systemctl --user disable --now bt-battery.service
```

### Diagnóstico

- Verifique se o Bluetooth está ativo e o dispositivo está conectado.
- Se um dispositivo não informar o nível de bateria, a extensão não poderá mostrar a porcentagem. A CLI também consulta o UPower quando o BlueZ não informa a bateria.
- Verifique o suporte do dispositivo ao reporte de bateria, o perfil Bluetooth e a configuração do BlueZ. O guia original menciona o suporte experimental de bateria do BlueZ e HFP/Battery Service como possíveis fatores; o projeto não exige alterações na configuração do sistema.
- Se a extensão GNOME não carregar, verifique a versão do Shell e consulte o [guia de instalação](#instalação).

## Referência técnica

### Arquitetura

```mermaid
flowchart LR
    B["BlueZ / D-Bus"] --> E["Extensão GNOME Shell"]
    B --> P["Monitor Python"]
    U["UPower / D-Bus"] --> P
    E --> G["Indicador e notificações"]
    P --> C["CLI / JSON"]
    P --> N["Notificações gráficas"]
    S["Serviço systemd de usuário opcional"] --> C
```

A extensão GNOME lê objetos `Device1` e `Battery1` do BlueZ e utiliza GSettings para as preferências. Não implementa o fallback para UPower da CLI.

O monitor Python lê o BlueZ pelo ObjectManager do D-Bus do sistema, prioriza `org.bluez.Battery1.Percentage` e utiliza valores do UPower associados ao endereço Bluetooth quando disponíveis. Por padrão, filtra dispositivos de áudio pelo ícone. A ausência de dados de bateria é representada como indisponibilidade, não como zero.

O notificador mantém em memória as conexões e os limiares já reportados. Carregar acima de um limiar mais dois pontos percentuais libera esse limiar; desconectar ou remover o dispositivo redefine seu estado de notificações. A CLI Python usa libnotify ou `notify-send`.

### Estrutura do repositório

| Caminho | Finalidade |
| --- | --- |
| `bt_battery/` | CLI e monitor Python |
| `gnome-extension/` | JavaScript, CSS, metadados e schema GSettings do GNOME Shell |
| `systemd/` | Serviço de usuário opcional |
| `tests/` | Testes unitários Python |
| `install.sh`, `uninstall.sh`, `package.sh` | Instalação pelo código-fonte, remoção e empacotamento |
| `pyproject.toml` | Metadados do pacote Python e ponto de entrada da CLI |
| `.github/workflows/ci.yml` | Fluxo automatizado de testes e empacotamento |
| `README.md` | Documentação completa em inglês |
| `pt-BR/README.md` | Documentação completa em português brasileiro |

Os scripts executáveis permanecem na raiz porque resolvem caminhos a partir desse local e são utilizados pela integração contínua.

### Compatibilidade e limitações

- Os metadados da extensão declaram apenas GNOME Shell 46.
- O pacote Python declara Python 3.10 ou posterior.
- A disponibilidade do nível de bateria depende do dispositivo Bluetooth e dos serviços do sistema.
- A CLI pode funcionar sem a extensão GNOME; as notificações exigem uma sessão gráfica adequada.
- O código e a saída do aplicativo ainda contêm textos em português. A atualização da documentação não altera o comportamento da aplicação.
- O instalador substitui o destino existente da extensão e o lançador da CLI. Consulte o [guia de instalação](#instalação) antes de executá-lo.

### Desenvolvimento e validação

Execute os testes unitários existentes na raiz do repositório:

```bash
python3 -m unittest discover -s tests -v
```

Os quatro testes unitários abrangem a filtragem de áudio do BlueZ, fallback para UPower, limiares de notificações e supressão de duplicatas, e formatação da tabela no terminal.

O [fluxo de CI](https://github.com/kayo-willian/bt-battery/actions/workflows/ci.yml) está configurado para Ubuntu 24.04 com Python 3.12. Ele executa os testes unitários, instala as ferramentas de empacotamento GNOME e gera a extensão via `./package.sh`.

Essas verificações não são testes de compatibilidade de hardware. As atualizações da documentação não incluíram novos testes reais de Bluetooth, GNOME Shell ou compatibilidade com Fedora. Consulte os resultados do fluxo separadamente.

### Créditos e licença

Projeto original: [Leo-Luz-code/bt-battery](https://github.com/Leo-Luz-code/bt-battery).

O código original e seu histórico foram preservados. A documentação bilíngue dos READMEs deste fork foi reorganizada e traduzida com auxílio do ChatGPT. A [licença GNU GPL v3](../LICENSE) existente não foi alterada; os metadados do pacote declaram GPL-3.0-or-later.
