# Panda Photo 4.63.0 — MOTOR DE EXPORTAÇÃO MAIS ESPERTO

- Concorrência adaptativa: a exportação mede a RAM livre na hora e ajusta
  quantas fotos processa ao mesmo tempo, evitando travar em lotes grandes
  (rumo à meta de 5.000 fotos). Divide a capacidade de forma justa quando há
  várias exportações ao mesmo tempo.
- Cada processo de trabalho limita as threads internas do OpenCV: acaba a
  sobrecarga de "paralelismo dentro de paralelismo" em computadores com
  muitos núcleos (exportação mais estável e, em geral, mais rápida).
- Contagem de núcleos respeita a afinidade/limites do sistema.
- Não muda resolução, qualidade JPEG nem amostragem de cor.
