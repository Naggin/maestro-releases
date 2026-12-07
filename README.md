# Maestro — Releases

Instaladores públicos do **Maestro**, um app desktop para Windows que orquestra agentes de IA de código (Claude Code, Codex e Gemini CLI). O Maestro lê o projeto, monta um squad de subagentes isolados em git worktrees e executa planos aprovados, com testes, memória e troca de recados entre os agentes.

Este repositório existe **apenas** para hospedar os instaladores, necessários para o atualizador automático do app funcionar (o updater do Tauri baixa sem autenticação, o que exige um host público).

- **Não contém código-fonte.** O código do Maestro fica em repositório privado.
- **Não contém segredos.** A chave que assina as atualizações nunca sai da máquina de build. Aqui ficam só os instaladores e o `latest.json` com a *assinatura pública* de cada build, que o app usa para confirmar que a atualização é legítima.

## Download

Baixe a versão mais recente em [Releases](https://github.com/Naggin/maestro-releases/releases/latest):

| Arquivo | Para quem |
| --- | --- |
| `Maestro_<versão>_x64-setup.exe` | Instalador recomendado (NSIS) |
| `Maestro_<versão>_x64_pt-BR.msi` | Instalação via MSI |

Depois de instalado, as próximas versões chegam pelo atualizador do próprio app.

## Stack

Tauri 2 · Claude Code · Codex · Gemini CLI · git worktree
