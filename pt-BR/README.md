<div align="center">

# BT Battery

Monitoramento de bateria de fones Bluetooth para Linux.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![GNOME Shell](https://img.shields.io/badge/GNOME%20Shell-46-4A86CF?style=flat-square&logo=gnome&logoColor=white)
![BlueZ](https://img.shields.io/badge/BlueZ-D--Bus-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
[![CI](https://img.shields.io/github/actions/workflow/status/kayo-willian/bt-battery/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/kayo-willian/bt-battery/actions/workflows/ci.yml)
[![Licença GPLv3](https://img.shields.io/badge/Licen%C3%A7a-GPLv3-2563EB?style=flat-square)](../LICENSE)

[![Read in English](https://img.shields.io/badge/READ%20IN%20ENGLISH-1E293B?style=for-the-badge)](../README.md)
[![Documentação](https://img.shields.io/badge/DOCUMENTA%C3%87%C3%83O-1E293B?style=for-the-badge)](docs/README.md)

</div>

Extensão do GNOME Shell e CLI em Python que exibem o nível de bateria Bluetooth e enviam notificações de bateria baixa.

| Componente | Finalidade |
| --- | --- |
| Extensão GNOME Shell | Indicador na barra superior, porcentagem e notificações |
| CLI Python | Saída no terminal, JSON, monitoramento contínuo e serviço opcional em segundo plano |

## Início rápido

Consulte os [requisitos e o guia de instalação](docs/instalacao.md) antes de executar o instalador.

```bash
git clone https://github.com/kayo-willian/bt-battery.git
cd bt-battery
./install.sh
```

A extensão declara compatibilidade com o GNOME Shell 46. Versões mais recentes não foram validadas aqui. A CLI independe da extensão.

## Projeto original

Este repositório é um fork de [Leo-Luz-code/bt-battery](https://github.com/Leo-Luz-code/bt-battery). A implementação original e sua autoria permanecem creditadas ao projeto de origem. Este fork padroniza a documentação e a navegação entre idiomas.

[Documentação](docs/README.md) · [Licença](../LICENSE)
