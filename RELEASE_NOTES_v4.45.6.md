# Panda Photo 4.45.6 — CORPO DETECTADO AUTOMATICAMENTE

- Cintura, Quadril e Braço agora são achados sozinhos: clique na
  ferramenta e o Panda coloca a área no lugar certo, no tamanho e no
  ângulo do corpo. Braço: os dois braços de uma vez.
- Foto com várias pessoas: aparece o contorno verde de cada uma;
  clique em quem quer ajustar.
- Novo controle "Tamanho" da área. Continua dando para arrastar a área
  ou desenhar à mão.
- O efeito na cintura, quadril e braço agora segue a faixa do corpo
  (não fica "redondo").
- Na primeira vez, o Panda baixa o detector de corpo (17 MB, do GitHub
  oficial do OpenCV, conferido por SHA-256). Precisa de internet só
  nessa vez.
- Funciona melhor com a pessoa de frente e em pé. De costas, de lado
  ou em foto pequena, confira a área e arraste se precisar.
- Créditos: modelos MediaPipe Person Detection e Pose (Google), versão
  ONNX do OpenCV Zoo, licença Apache 2.0 (revela/pose_mp/LICENSE).
