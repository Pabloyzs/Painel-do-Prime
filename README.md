# Painel do Prime — Atualizações

Repositório público de distribuição e metadados oficiais do **Painel do Prime**.

A Central de Atualizações do aplicativo consultará este repositório para obter:
- versão estável mais recente;
- notas de versão e histórico de alterações;
- links oficiais de atualização.

## Segurança
- O código-fonte do aplicativo não é publicado neste repositório.
- Atualizações serão distribuídas por Releases do GitHub.
- O aplicativo deverá validar os metadados e solicitar confirmação antes de instalar qualquer atualização.

## Estrutura
- `updates/latest.json`: manifesto da versão estável.
- `CHANGELOG.md`: histórico de versões.

Uma versão só será anunciada como disponível depois de uma publicação real em **Releases**.
