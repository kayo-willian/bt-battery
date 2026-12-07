# Utilização

[Documentação](README.md) · [English](../../docs/usage.md)

## Indicador do GNOME Shell

Passe o mouse sobre o ícone de fone para ver o nome e o nível de bateria. Abra o menu para exibir a porcentagem na barra superior, alternar notificações ou solicitar uma atualização. As preferências de exibição e notificações são persistidas via GSettings.

A interface utiliza textos em português, como `Mostrar % na barra`, `Notificações de bateria` e `Atualizar agora`. A tradução da documentação não altera o idioma da aplicação.

Os alertas de conexão e bateria baixa utilizam limiares de 20%, 10% e 5%. Alertas repetidos são suprimidos até que a carga ultrapasse o limiar correspondente ou o dispositivo seja reconectado.

## CLI

Os exemplos abaixo pressupõem que o comando da CLI esteja no PATH.

```bash
# Lista dispositivos de áudio Bluetooth conhecidos pelo BlueZ
bt-battery

# Apenas dispositivos de áudio conectados
bt-battery --connected-only

# Inclui dispositivos Bluetooth que não são de áudio
bt-battery --all

# Monitoramento contínuo no terminal com notificações
bt-battery --watch --notify

# Saída JSON
bt-battery --json

# Altera o intervalo de consulta em segundos
bt-battery --watch --interval 15

# Executa em modo daemon apenas para notificações
bt-battery --daemon
```

O intervalo padrão dos modos watch/daemon é de 10 segundos. A saída JSON inclui identificadores dos dispositivos; oculte endereços Bluetooth e outros identificadores antes de compartilhar resultados de diagnóstico.

## Serviço opcional em segundo plano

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

## Diagnóstico

- Verifique se o Bluetooth está ativo e o dispositivo está conectado.
- Se um dispositivo não informar o nível de bateria, a extensão não poderá mostrar a porcentagem. A CLI também consulta o UPower quando o BlueZ não informa a bateria.
- Verifique o suporte do dispositivo ao reporte de bateria, o perfil Bluetooth e a configuração do BlueZ. O guia original menciona o suporte experimental de bateria do BlueZ e HFP/Battery Service como possíveis fatores; o projeto não exige alterações na configuração do sistema.
- Se a extensão GNOME não carregar, verifique a versão do Shell e consulte o [guia de instalação](instalacao.md).
