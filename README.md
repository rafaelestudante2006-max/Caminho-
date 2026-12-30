# CAMINHO — Tijolo por tijolo

Aplicativo web progressivo (PWA), independente do projeto anterior. Dados salvos localmente no navegador/dispositivo.

## Recursos
- Lista recorrente de tarefas: adicionar, concluir/desmarcar, editar, excluir e reordenar.
- Progresso diário e virada automática de data.
- Histórico de até 90 dias e estatísticas gerais.
- Exportação e importação de backup JSON.
- Instalação como aplicativo e cache offline.

## Executar localmente
Como o app usa service worker, abra-o por um servidor HTTP local (não `file://`). Exemplo: `python -m http.server 8000` dentro desta pasta e acesse `http://localhost:8000`.

## Publicar
Envie o conteúdo desta pasta para um novo repositório ou serviço de hospedagem estática com HTTPS. Não é necessário alterar o repositório antigo `Disciplina-`.
