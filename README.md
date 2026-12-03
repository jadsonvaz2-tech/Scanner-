# Rota Express

Aplicativo web instalável para Android:
- Leitura de QR Code pela câmera (HTTPS e permissão da câmera necessários).
- Adição, edição e exclusão de endereços.
- Bloqueio de endereços duplicados.
- Armazenamento local no navegador do aparelho.
- Exportação CSV com coluna Address para preparar a importação no Circuit/Spoke.

## Publicar no GitHub Pages
1. Abra Settings > Pages.
2. Em Build and deployment, escolha Deploy from a branch.
3. Selecione main e /(root), depois Save.
4. Aguarde a publicação e abra o link HTTPS no Chrome do Android.
5. No Chrome, use o menu > Adicionar à tela inicial.

## Limitações
- O protótipo presume que o QR Code contém o endereço em texto legível.
- Não consulta bases privadas de transportadoras.
- O CSV é um formato simples com a coluna Address; valide o formato aceito pela sua versão do Circuit/Spoke.
- A otimização da rota deve ser feita dentro do Circuit/Spoke após a importação.
- Os endereços ficam no armazenamento local do navegador. Exporte cópias de segurança regularmente.
