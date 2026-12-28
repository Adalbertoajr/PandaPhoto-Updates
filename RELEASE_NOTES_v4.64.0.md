# Panda Photo 4.64.0 — EXPORTAÇÃO RÁPIDA MESMO COM APPS ABERTOS

- Corrigido: a exportação ficava lenta quando havia muitos programas abertos
  (a conta usava a RAM LIVRE, que despenca com apps, e reduzia demais quantas
  fotos processava por vez). Agora a conta usa os NÚCLEOS e a RAM TOTAL
  (valores estáveis), com um piso mínimo — não precisa mais fechar programas.
- Todos os núcleos trabalhando: quando a memória limita o número de fotos em
  paralelo, cada processo passa a usar mais threads do OpenCV, então nenhum
  núcleo fica ocioso.
- Não muda resolução, qualidade JPEG nem amostragem de cor (mesma imagem).
