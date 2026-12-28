# Panda Photo 4.56.0 — EXPORTAR ATÉ 4 VERSÕES DE UMA VEZ

- Na tela de exportar, marque "Exportar várias versões ao mesmo tempo ⚡" e
    escolha até 4 versões. Elas são exportadas TODAS ao mesmo tempo (bem
    rápido), na mesma pasta, e cada arquivo leva o nome da versão
    (ex.: "foto - Colorida.jpg", "foto - P&B.jpg") — nunca saem com o mesmo
    nome. Tudo no modo Turbo Max.

VERSÃO 4.55.0 — ZOOM NA BORRACHA, GUIA RÁPIDO E VÁRIAS VERSÕES
- Zoom + Borracha: agora dá para aproximar e usar a Borracha (e a Restaurar
    com IA) para retoques finos. Com a ferramenta ligada: roda do mouse =
    aproximar, botão esquerdo = pintar, botão direito = arrastar a foto.
- Estrias e Dobras (em "Pele e rosto") agora vão até 200, com efeito mais
    forte quando passam de 100.
- Guia rápido (botão 🎓 Guia): tour curto e opcional com as principais
    funções, aparece sozinho só na primeira vez e pode ser aberto a qualquer
    hora. Destaca o Mounjaro do Panda e a exportação de várias versões.
- Exportação de VÁRIAS versões ao mesmo tempo: marque "Exportar várias
    versões ao mesmo tempo ⚡" na tela de exportar. Cada versão (ex.: Colorida,
    P&B, Cliente) sai na sua própria subpasta, tudo no Turbo Max.

VERSÃO 4.54.0 — SHOWS MAIS CERTEIRO
- Efeito Shows agora pega SÓ no fundo: a máscara da pessoa ficou sólida e
    alcança a roupa longa (vestido/calça até o chão), inclusive em foto de
    costas. A roupa e a pele da modelo não mudam mais.
- A barra do Shows vai até 200 (antes 100), para dar mais impacto.
- Ícone da janela voltou a ser o logo do Panda Photo.

VERSÃO 4.53.0 — VISUAL NOVO (GRAFITE PROFISSIONAL)
- Novo visual do programa: cinza-grafite com azul, no estilo dos editores
    profissionais. Mesma organização e mesmas funções; só a aparência mudou.

VERSÃO 4.52.0 — AUDITORIA: QUALIDADE, VELOCIDADE E ESTABILIDADE
- Qualidade: exportação em alta qualidade (92+) agora guarda a cor em
    resolução total (4:4:4, como o Lightroom): ~20% menos erro de cor em
    pele e luzes de palco. Fidelidade conferida: sem edição a foto sai igual
    à original, e luz/contraste não mudam o tom da pele.
- Controles mais leves: ao arrastar uma barra a prévia vem em rascunho
    (~4x mais rápida) e, ao soltar, a prévia completa.
- Detector de desfoque refeito: não é mais enganado pelo ruído de ISO alto
    e pega foto tremida num sentido só (todas as desfocadas/tremidas do
    teste foram pegas, contra 2 de 3 antes). Vale para "Detectar
    desfocadas" e para a Seleção inteligente.
- JPG cortado (cópia do cartão interrompida) agora abre a parte que existe.
- Mensagens de erro em português claro (disco cheio, sem permissão,
    arquivo danificado, foto não encontrada...).
- Painel: "Básico" vem primeiro; nomes dos controles sem cortar.
- Sessões longas: a memória de tarefas antigas é liberada sozinha.

VERSÃO 4.51.1 — AJUSTE
- O botão do Instagram fica escondido enquanto a publicação não está
    liberada para todos.

VERSÃO 4.51.0 — SUA PRÓPRIA IA GRÁTIS (CLOUDFLARE)
- Cada cliente pode ativar a SUA IA grátis numa conta grátis da Cloudflare
    (sem cartão, nunca cobra): umas 40 a 90 edições por dia só suas.
    Passo a passo dentro do Panda: "Editar com IA" → "☁️ Ativar minha IA
    grátis" (e no arquivo COMO ATIVAR A IA GRATIS.txt).
- Ordem automática: Gemini (se houver cota) → sua IA da Cloudflare →
    reserva do Panda Cloud → aviso de que a IA volta amanhã. O Panda sempre
    avisa quando troca de IA.

VERSÃO 4.50.0 — IA GRÁTIS PARA TODOS
- Editar com IA e Restaurar com IA funcionam SEM chave e SEM pagar: usam a
    IA grátis do Panda Cloud (algumas edições por dia por cliente).
- Ordem automática: se houver chave do Gemini, usa primeiro a cota grátis
    dele; quando acabar (ou se não existir), passa para a IA grátis do Panda
    Cloud e AVISA na tela, com quantas edições grátis restam no dia. Quando a
    IA grátis do dia acaba, o Panda avisa que ela volta no dia seguinte.
- Upscale com IA grátis e sem limite, rodando no próprio computador
    (Real-ESRGAN compacto). Com Gemini configurado, ele vai primeiro.
- A chave do Gemini virou opcional (passo a passo no "Configurar o Gemini").
  Créditos: Real-ESRGAN (realesr-general-x4v3) © 2021 Xintao Wang, licença
  BSD-3 (revela/modelos/LICENSE_RealESRGAN.txt).

VERSÃO 4.49.0 — IA DO GOOGLE GUIADA, UPSCALE COM IA E FUNDO DESFOCADO
- IA generativa (Editar com IA, Restaurar com IA, Upscale com IA):
    - na 1ª vez abre um passo a passo para criar a chave no Google AI Studio,
      com botão que abre a página certa e teste da chave antes de salvar;
    - o erro 429 "limit: 0" agora é explicado: a Google não dá cota grátis
      para editar imagens; é preciso ativar o faturamento ("Set up billing")
      e comprar créditos (mín. US$ 10). O Panda mostra exatamente o que fazer;
    - se um modelo não existir para a chave, usa outro automaticamente.
- Upscale com IA (fiel): usa o pedido de fidelidade (mesma pessoa, sem
    filtro de beleza) e ainda trava cores e formas na original. O resultado
    abre no editor junto das fotos da pasta, marcado "não salva"; só vai para
    o PC ao clicar em "💾 Salvar no PC" (ou "Descartar").
- Desfoque do fundo (Básico): pessoas nítidas, fundo desfocado.
- Editar só a pessoa principal (Básico): cor e luz só nela; o fundo fica
    como saiu da câmera.
- Contraste da íris (Pele e rosto): acha a íris e dá brilho, cor e
    definição, sem mexer na pupila, pálpebras e branco do olho.
- Remodelar: nova opção Coxa (detecção automática, afina ou engrossa).
- Borracha agora fica no Retrato profissional.

VERSÃO 4.48.0 — SINCRONIZAR CERTO, RETOQUE MAIS FORTE
- Sincronizar com selecionadas: copia a edição da foto que está ABERTA.
    Shift/Ctrl + clique agora só aumentam a seleção, sem trocar a foto aberta
    (antes a última foto clicada virava a "fonte" e copiava uma edição vazia).
- Pele e rosto bem mais visíveis e naturais:
    - Tratar pele: separação de frequências (tira manchas, vermelhidão e
      pele irregular, mantém poros e o volume do rosto);
    - a área tratada agora pega testa, nariz e em volta da boca, e as
      próprias manchas/espinhas;
    - Espinhas/manchas, Olheiras, Dentes, Branco dos olhos, Brilho e Realçar
      olhos mais fortes; Retoque automático um pouco mais forte.
- Retoque de rosto até 8x mais rápido em fotos grandes: a exportação Turbo
    com pele e rosto ligados ficou muito mais rápida.

VERSÃO 4.47.0 — MAIS RÁPIDO E SEM TRAVAR
- Exportação até 2x mais rápida (Turbo Max e várias versões ao mesmo
    tempo): redução de ruído e nitidez refeitas, com o mesmo resultado.
- Sincronizar edição em 1000+ fotos agora leva menos de 1 segundo, com
    barra de andamento e sem travar a tela.
- Só as miniaturas que estão na tela são atualizadas na hora; as outras
    atualizam quando você rolar até elas (a tela continua leve).
- Auto IA e afinamento em muitas fotos também mostram a barra de andamento.

VERSÃO 4.46.1 — CORREÇÃO
- Seleção inteligente: corrigido o erro "dictionary changed size during
    iteration" que aparecia ao analisar pastas grandes (centenas de fotos).
    O que já foi analisado fica guardado; é só clicar em Selecionar de novo.

VERSÃO 4.46.0 — 🎯 SELEÇÃO INTELIGENTE
- Botão "🎯 Seleção inteligente" (embaixo, ao lado de Detectar
    desfocadas). Escolha quantas fotos quer (50, 100, 200, 300, 25%, 50%,
    um número ou Automático) e o Panda escolhe as melhores.
- Para cada foto ele olha: foco no rosto, olhos abertos ou fechados,
    sorriso e expressão, qualidade do rosto, luz, estouro e ruído.
- Repetidas e parecidas (rajada, mesma pose) viram um grupo e fica a
    melhor de cada grupo; dentro do grupo, a mais tremida ou com a luz
    pior que as irmãs perde pontos. Sensibilidade ajustável.
- Selos nas miniaturas: ✔ escolhida, ★ destaque, ⧉ parecida,
    😑 olhos fechados, 🌫 desfocada. Filtros em "Mostrar".
- Revisão: na foto que tem parecidas aparece a barra "Parecidas"; clique
    em outra e "Escolher esta" para trocar. Tecla P põe/tira a foto.
- Exportar → "Quais fotos" → "🎯 Seleção inteligente".
- A análise fica guardada: mudar a quantidade depois é instantâneo.
    Velocidade: ~1 a 2 minutos para 1000 fotos.
- Óculos escuros/espelhados e rostos muito pequenos não são julgados
    como "olhos fechados".
- Créditos: Reconhecimento de expressão facial (OpenCV Zoo, Apache 2.0)
    e eDifFIQA — qualidade do rosto (Babnik et al., OpenCV Zoo, CC-BY 4.0).
    Baixados uma vez do GitHub oficial do OpenCV (12 MB), com SHA-256.
