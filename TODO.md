# TODOs: o que falta substituir antes de publicar

Procure por `TODO` no `index.html` para achar cada ponto no código.

## Dados da Leylanne
Já preenchido com base no Instagram dela (ver CHECKLIST-CLIENTE.md). Falta só confirmar com ela:
- [ ] **CRFa 2-16423**: confirmar o formato. Aparece em "Sobre mim" e no rodapé.
- [ ] **Região**: Vila Andrade, São Paulo (SP). Já está no título, no schema.org, no contato e no rodapé.
- [ ] **Endereço completo do consultório**: na seção Contato e no schema.org (ainda falta).
- [ ] **Atendimento domiciliar**: ela ainda faz? Por enquanto o site diz "presencial e online".
- [ ] **"Sobre mim"**: texto montado a partir dos posts. Ela precisa revisar e informar a faculdade e os nomes exatos das pós-graduações.

## Imagens (pasta `images/`)
- [ ] **Foto do hero** (`leylanne-jaleco.jpg`): hoje é um recorte de um post do Instagram, com só 310x388 px. Trocar pelo arquivo original do ensaio (JPG/WebP, ~800x1000, até ~200 KB).
- [ ] **Foto do "Sobre mim"** (`leylanne-sobre.jpg`): hoje é a foto de perfil do Instagram, com só 192x240 px. Trocar pelo original.
- [ ] Pasta `images/originais/`: guarda as imagens do Instagram que serviram de base. Não é usada pela página e pode ser apagada antes de publicar.
- [ ] **og-image.jpg** (1200x630): imagem que aparece ao compartilhar o link no WhatsApp/Instagram. Ainda não existe.
- [ ] Favicon: há um provisório (`favicon.svg`, letra "L"). Trocar pelo logo, se houver.

## Conteúdo para a Leylanne validar
- [ ] **Áreas de atuação**: textos baseados nos temas do Instagram dela (amamentação e frênulo, alimentação, fala). Ela precisa validar e dizer se o sono deve entrar.
- [ ] **Depoimentos**: os 3 atuais são fictícios. Trocar por depoimentos reais **com autorização por escrito** e remover o aviso "Depoimentos ilustrativos".
- [ ] **FAQ**: frênulo e "atende online?" já estão respondidos (validar). Ainda faltam idade mínima, convênio/particular e duração da consulta.

## Publicação
- [ ] **Mapa do Google**: se houver atendimento presencial, colar o iframe no lugar do bloco "Mapa do consultório" (instruções no comentário do HTML). Se não, apagar o bloco.
- [ ] **Domínio**: o site já aponta para `https://fonoleylanne.com.br/` (canonical, Open Graph e schema.org). Falta ligar o domínio à hospedagem (Netlify, Cloudflare Pages ou GitHub Pages) no registro.br.
- [ ] **Faixa de prévia**: apagar o bloco `preview-banner` no topo do `index.html`.

## Já configurado
- Todos os botões de agendamento apontam para https://wa.me/message/E7HMR4YY77UUF1
- Instagram: https://www.instagram.com/fonoleylanne/
- YouTube: https://www.youtube.com/@LeylanneDeRobertisFonoessence
