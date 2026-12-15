# TODOs: o que falta substituir antes de publicar

Procure por `TODO` no `index.html` para achar cada ponto no código.

## Dados da Leylanne
- [ ] **CRFa**: número do registro em "Sobre mim" e no rodapé.
- [ ] **Cidade / UF**: no `<title>`, nos dados estruturados (schema.org) e na seção Contato.
- [ ] **Endereço do consultório**: na seção Contato e no schema.org.
- [ ] **Tipo de atendimento** (presencial, online e/ou domiciliar): passo 2 de "Como funciona", seção Contato e FAQ.
- [ ] **Formação e especializações**: parágrafo em "Sobre mim".
- [ ] **Texto do "Sobre mim"**: revisar com a história real dela.

## Imagens (pasta `images/`)
- [ ] **Foto do hero** (`leylanne-jaleco.jpg`): hoje é um recorte de um post do Instagram, com só 310x388 px. Trocar pelo arquivo original do ensaio (JPG/WebP, ~800x1000, até ~200 KB).
- [ ] **Foto do "Sobre mim"** (`leylanne-sobre.jpg`): hoje é a foto de perfil do Instagram, com só 192x240 px. Trocar pelo original.
- [ ] Pasta `images/originais/`: guarda as imagens do Instagram que serviram de base. Não é usada pela página e pode ser apagada antes de publicar.
- [ ] **og-image.jpg** (1200x630): imagem que aparece ao compartilhar o link no WhatsApp/Instagram. Ainda não existe.
- [ ] Favicon: há um provisório (`favicon.svg`, letra "L"). Trocar pelo logo, se houver.

## Conteúdo para a Leylanne validar
- [ ] **Áreas de atuação** (Amamentação, Alimentação, Fala e linguagem): confirmar o que realmente atende.
- [ ] **Depoimentos**: os 3 atuais são fictícios. Trocar por depoimentos reais **com autorização por escrito** e remover o aviso "Depoimentos ilustrativos".
- [ ] **FAQ**: validar as respostas sobre idade e frênulo; preencher online, convênio/particular e duração da consulta.

## Publicação
- [ ] **Mapa do Google**: se houver atendimento presencial, colar o iframe no lugar do bloco "Mapa do consultório" (instruções no comentário do HTML). Se não, apagar o bloco.
- [ ] **Domínio**: trocar `https://SEU-DOMINIO.com.br/` (canonical, Open Graph e schema.org) pela URL final.
- [ ] **Faixa de prévia**: apagar o bloco `preview-banner` no topo do `index.html`.

## Já configurado
- Todos os botões de agendamento apontam para https://wa.me/message/E7HMR4YY77UUF1
- Instagram: https://www.instagram.com/fonoleylanne/
- YouTube: https://www.youtube.com/@LeylanneDeRobertisFonoessence
