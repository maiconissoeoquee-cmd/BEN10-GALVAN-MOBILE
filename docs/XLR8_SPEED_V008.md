# XLR8 v0.0.8 — resumo de implementação

O XLR8 agora tem controlador de movimento dedicado, separado dos outros aliens.

## Números de gameplay

- Cruzeiro: 27 m/s (~97 km/h na escala do jogo).
- Turbo temporário: 44 m/s (~158 km/h), duração 1,35 s.
- Aceleração: 25 m/s²; boost: 48 m/s².
- Frenagem em contraesterço: 30 m/s²; desaceleração sem input: 7,5 m/s².
- Curva progressivamente mais estável quanto maior a velocidade.

## Ações

- Passivo: supervelocidade sempre ativa durante a forma.
- A — Arrancada Supersônica: boost; energia/cooldown do PowerSystem; VFX segue o tempo real.
- U — Ciclone Kinecelerano: dano de área e knockback no drone de treino.
- K — combo de três golpes cronometrados, total 40 de dano se o alvo estiver no cone e alcance.
- Salto junto de uma fachada lateral: corrida vertical assistida, desde que esteja no ar e com velocidade suficiente.

## Feedback

Velocímetro km/h, barra de velocidade, aviso de turbo/obstáculo/parede, câmera com distância e FOV adaptativos, pose Speedster e duas imagens residuais ciano.

## Não prometer como pronto

Não há ainda corrida sobre água, slow-motion/percepção acelerada, eletricidade estática, garras, vento físico, destruição de edifícios ou múltiplos alvos. A corrida na parede usa raycasts e AABBs: foi testada em cenário sintético, mas precisa revisão visual nos prédios reais.
