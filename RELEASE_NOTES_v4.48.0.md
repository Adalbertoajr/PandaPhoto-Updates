# Panda Photo 4.48.0 — SINCRONIZAR CERTO, RETOQUE MAIS FORTE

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
