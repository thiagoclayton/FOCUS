# FOCUS — versão inicial

Aplicativo web mobile-first para organização pessoal. Feito em HTML, CSS e JavaScript puro, sem dependências e sem login.

## Arquivos
- `index.html`: interface e funcionalidades.
- `manifest.webmanifest`: metadados para instalação como app.
- `sw.js`: cache básico para uso offline após a primeira visita.

## Publicar no GitHub Pages
1. Crie um repositório público chamado `focus` (ou outro nome).
2. Envie os três arquivos para a raiz do repositório.
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha `main` e `/ (root)`, depois salve.
6. Aguarde o link do Pages aparecer nessa mesma tela.

## Dados e privacidade
Os registros ficam no `localStorage` do navegador e dispositivo. Não há conta nem sincronização entre aparelhos. Limpar os dados do navegador pode apagar os registros; faça backup antes disso. Para uso no mesmo aparelho, abra sempre pelo mesmo navegador e endereço.

## Próximas melhorias recomendadas
- Exportar/importar backup JSON diretamente pela interface.
- Histórico de hábitos e treinos por semana.
- Editar/excluir registros financeiros e adicionar categorias de gastos.
- Personalizar lembretes e horários de acordo com dias de venda/culto.
