# Doce Gestão

Sistema web responsivo para organização de uma confeitaria.

## Funcionalidades
- Cadastro de ingredientes com quantidade comprada, unidade e preço da embalagem.
- Cálculo automático do custo por grama, mililitro ou unidade.
- Ficha técnica com ingredientes, rendimento, embalagens, mão de obra, outros custos e margem.
- Cálculo de custo total, custo por unidade e preço de venda sugerido.
- Lista de produtos precificados com consulta da ficha técnica.
- Fluxo de caixa com entradas, saídas, categorias, datas e saldo mensal.
- Exportação de backup em JSON.

## Como os dados são salvos
Esta primeira versão salva os dados no armazenamento local do navegador (localStorage). Os dados ficam neste dispositivo e navegador; não existe sincronização entre aparelhos nem banco de dados em nuvem nesta versão. Use **Exportar dados** para guardar backups.

## Publicação
Aplicação estática, sem dependências externas ou variáveis de ambiente. Pode ser publicada diretamente na Vercel a partir da raiz do repositório.
