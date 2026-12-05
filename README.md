# Américas Bike — Demo de site (Próxima IA)

Demo de prospecção criada pela Próxima IA para a **Américas Bike** (Marechal Hermes, Rio de Janeiro).
Publicação: GitHub Pages neste repositório. Demo sem fins comerciais, com `noindex`.

- Instagram da loja: https://www.instagram.com/americasbikeofc/
- WhatsApp da loja (fonte: bio do Instagram e legendas de posts): (21) 97498-1442, também wa.me/qr/HJ35ISZLZ3RUP1
- Endereço (fonte: perfil e posts da loja): Rua General Cláudio 36, loja 3, Marechal Hermes, RJ

## Proposta

Página única, dark, nas cores da marca (azul-marinho, vermelho, branco), com:

1. Abertura com logo da loja (redesenhado em alta, fundo transparente), movimento de fundo e produto entrando/flutuando;
2. Seção de destaque da VOE Titan com sequência de ângulos controlada pela rolagem (um ângulo por vez);
3. Catálogo com os modelos postados pela loja (VOE Titan e Cytron by Veloster), cada um com botão de WhatsApp com assunto pré-preenchido;
4. Seção "Clientes que levaram a bike" em carrossel contínuo com fotos reais publicadas pela loja, rotuladas "Foto publicada pela loja no Instagram";
5. Diferenciais da loja (só fatos verificáveis);
6. Contato/localização + rodapé "Demo feita pela Próxima IA".

Sem preços (regra do Douglas). Sem pessoas geradas por IA. Banner de cookies LGPD. `noindex`.

## Referência de design (21st.dev)

- Template desta demo: https://21st.dev/@Loomix/components/cinematic-product-scroll-section (Cinematic Product Scroll Section, autor Ali Karamooz; licença não informada na página — usado como referência de estrutura/movimento, código reescrito à mão).
- Template da demo anterior: sem registro central (perguntado ao coordenador em 04/12/2026 21:21); as 10 demos ao vivo conferidas (amb-veiculos-demo, sfinge-demo) usam estrutura editorial simples, diferente desta.

## Fontes das imagens

- Imagens de produto: geradas no Google Flow (projeto bd7e2ab5-17c2-45c8-8cd8-04a9db86f886), fiéis aos modelos postados pela loja, sobre fundo criado a partir da identidade visual da marca. Referências reais: posts/reels do Instagram da loja (ex.: reel DgaKTtRxhAc — VOE Titan; DehOQbnx9Sx — Cytron by Veloster).
- Pinterest: busca por "VOE Titan scooter elétrica" não retornou referências do modelo exato (20 pins genéricos); usadas as fotos da própria loja como referência fiel, com aprovação do coordenador.
- Ângulos lateral e traseira da Titan são inferidos pelo modelo de IA: marcados "imagem ilustrativa".
- Fotos de clientes: capturas de posts/reels públicos do Instagram da loja, usadas somente na seção de clientes.
- Logo: redesenhado em alta resolução a partir da foto de perfil do Instagram, fundo transparente.

## Desenvolver, testar e publicar

- Site estático: `index.html` + `img/`. Sem build.
- Testes: abrir em 390px de largura e desktop; conferir botões de WhatsApp (destino wa.me/5521974981442), carrossel, sequência de rolagem, banner de cookies.
- Publicação: GitHub Pages (branch `main`, raiz). URL: https://proximaia-30.github.io/americas-bike-demo/
