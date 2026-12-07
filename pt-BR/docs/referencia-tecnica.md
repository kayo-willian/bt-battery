# Referência técnica

[Documentação](README.md) · [English](../../docs/technical-reference.md)

## Arquitetura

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

## Estrutura do repositório

| Caminho | Finalidade |
| --- | --- |
| `bt_battery/` | CLI e monitor Python |
| `gnome-extension/` | JavaScript, CSS, metadados e schema GSettings do GNOME Shell |
| `systemd/` | Serviço de usuário opcional |
| `tests/` | Testes unitários Python |
| `install.sh`, `uninstall.sh`, `package.sh` | Instalação pelo código-fonte, remoção e empacotamento |
| `pyproject.toml` | Metadados do pacote Python e ponto de entrada da CLI |
| `.github/workflows/ci.yml` | Fluxo automatizado de testes e empacotamento |
| `docs/` | Documentação em inglês |
| `pt-BR/` | README e documentação em português brasileiro |

Os scripts executáveis permanecem na raiz porque resolvem caminhos a partir desse local e são utilizados pela integração contínua.

## Compatibilidade e limitações

- Os metadados da extensão declaram apenas GNOME Shell 46.
- O pacote Python declara Python 3.10 ou posterior.
- A disponibilidade do nível de bateria depende do dispositivo Bluetooth e dos serviços do sistema.
- A CLI pode funcionar sem a extensão GNOME; as notificações exigem uma sessão gráfica adequada.
- O código e a saída do aplicativo ainda contêm textos em português. A atualização da documentação não altera o comportamento da aplicação.
- O instalador substitui o destino existente da extensão e o lançador da CLI. Consulte o [guia de instalação](instalacao.md) antes de executá-lo.

## Desenvolvimento e validação

Execute os testes unitários existentes na raiz do repositório:

```bash
python3 -m unittest discover -s tests -v
```

Os quatro testes unitários abrangem a filtragem de áudio do BlueZ, fallback para UPower, limiares de notificações e supressão de duplicatas, e formatação da tabela no terminal.

O [fluxo de CI](https://github.com/kayo-willian/bt-battery/actions/workflows/ci.yml) está configurado para Ubuntu 24.04 com Python 3.12. Ele executa os testes unitários, instala as ferramentas de empacotamento GNOME e gera a extensão via `./package.sh`.

Essas verificações não são testes de compatibilidade de hardware. A reorganização documental não incluiu novos testes reais de Bluetooth, GNOME Shell ou compatibilidade com Fedora. Consulte os resultados do fluxo separadamente.

## Créditos e licença

Projeto original: [Leo-Luz-code/bt-battery](https://github.com/Leo-Luz-code/bt-battery).

O código original e seu histórico foram preservados. A documentação deste fork foi reorganizada e traduzida com auxílio do ChatGPT. A [licença GNU GPL v3](../../LICENSE) existente não foi alterada; os metadados do pacote declaram GPL-3.0-or-later.
