# Tema de som Pop (Noctalia)

Subconjunto do tema de som do Pop!_OS com os 5 eventos que a Noctalia toca.

- **Origem**: <https://github.com/pop-os/gtk-theme>, pasta `sounds/`, commit
  `25ea85d97126992024b03bfb4e4c3b0711c749ed`
- **Autoria**: © 2018 Mads Rosendahl
- **Licença**: CC-BY-SA-4.0 (texto em `LICENSE`)

## Alterações em relação ao original

- Pastas `action/` e `notification/` achatadas em `stereo/`: a Noctalia só lê essa.
- `screen-capture.oga` é o `camera-shutter.oga` renomeado (no original, um symlink).
- `index.theme` reescrito, herdando do `freedesktop`.

Os arquivos de som não foram alterados. São altos (pico de −4 a −6 dB), então o volume se
ajusta no `sound_volume` da Noctalia. Os canais estão quase em fase invertida: em saída
mono os sons quase somem.
