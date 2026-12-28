MACIEL AI V1.0 — INÍCIO RÁPIDO

O QUE ESTA VERSÃO FAZ
- Painel responsivo para Android.
- Oito papéis de agentes apresentados no painel.
- Organiza um objetivo em etapas usando regras locais.
- Salva projetos e histórico no armazenamento do navegador.
- Exporta os dados em JSON.
- Pode funcionar offline depois de aberta por um endereço HTTPS.

IMPORTANTE
Esta versão ainda NÃO usa um modelo de IA real, não pesquisa a internet sozinha,
não executa ações externas e não funciona como serviço 24 horas.
É uma base funcional e transparente para a próxima fase.

COMO ABRIR NO ANDROID
1. Extraia o arquivo ZIP.
2. Envie os arquivos para um repositório GitHub (pode criar pelo navegador).
3. Nas configurações do repositório, abra Pages.
4. Escolha Deploy from a branch, selecione main e /(root), e salve.
5. Abra o endereço HTTPS gerado no Chrome Android.
6. No menu do Chrome, escolha "Adicionar à tela inicial".

ESTRUTURA
index.html    Painel e lógica local
manifest.json Configuração de aplicativo instalável
sw.js         Cache offline
README.txt    Estas instruções

PRÓXIMA FASE
Conectar um modelo de IA por meio de um backend seguro.
Nunca coloque uma chave de API dentro do index.html ou de um repositório público.
Uma API gratuita pode ter limites, exigir cartão ou mudar suas condições.
