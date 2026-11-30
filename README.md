# Áudio Digital para Sistemas Multimídia

> Um laboratório interativo para aprender, na prática, como imagens, áudio e vídeo são representados e tratados digitalmente.

O projeto foi desenvolvido como trabalho acadêmico da Unidade 2 da disciplina de Sistemas Multimídia. A página reúne explicações curtas, demonstrações controláveis e materiais produzidos pelo grupo.

## Conteúdo

- **Conceitos de áudio digital:** visualização interativa de amostragem e quantização.
- **Imagens digitais:** comparação arrastável entre versões originais e editadas, com informações sobre os efeitos aplicados no GIMP; inclui imagem matricial e diagrama vetorial em SVG.
- **Áudio digitalizado:** reprodução e comparação de gravações, canais mono e estéreo, arquivos WAV, MP3 e OGG, além de um equalizador interativo com áudio de referência.
- **MIDI:** reprodução de uma trilha instrumental original em estilo de aventura e fantasia.
- **Vídeo e animação:** materiais de demonstração do processo de produção.
- **Quiz:** perguntas interativas para revisar os conceitos apresentados.
- **Acessibilidade e apresentação:** layout responsivo, navegação por módulos e alternância entre tema claro e escuro.

## Como executar

O projeto é estático e não requer instalação de dependências nem etapa de compilação.

1. Baixe o repositório ou clone-o:

   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd <PASTA_DO_REPOSITORIO>
   ```

2. Inicie um servidor local na pasta do projeto (recomendado para a reprodução de áudio nos navegadores):

   ```bash
   python -m http.server 8000
   ```

3. Abra `http://localhost:8000` no navegador.

Também é possível abrir `index.html` diretamente. Para melhor compatibilidade com os recursos de áudio, use o servidor local.

## Tecnologias

- HTML5, CSS3 e JavaScript, sem framework de interface.
- Canvas e SVG para demonstrações visuais.
- Web Audio API para os exemplos sintetizados no navegador e controles de áudio.
- Elementos nativos de áudio e vídeo para reprodução das mídias locais.

## Estrutura do projeto

```text
.
├── index.html                  # Aplicação e conteúdo do laboratório
├── midias/
│   ├── audio_*.wav              # Gravações e exemplos de amostragem
│   ├── audio_tratado_*.mp3/.ogg # Exemplos de compressão com perdas
│   ├── foto_*.jpg/.jpeg/.png    # Imagens originais, editadas e de processo
│   ├── diagrama_onda.svg        # Exemplo de imagem vetorial
│   ├── trilha.mid               # Trilha MIDI
│   ├── video_producao.mp4       # Vídeo do processo
│   ├── logo-uninassau*.png      # Logo institucional usada no projeto
│   └── LEIA-ME.txt              # Inventário das mídias
├── Apresentacao_Audio_Digital.pptx
└── Relatorio_Tecnico_Audio_Digital.pdf
```

> Mantenha a pasta `midias/` junto de `index.html`: os caminhos dos arquivos são relativos e a página depende desses recursos para exibir as imagens e reproduzir os exemplos.

## Materiais e créditos

As fotografias comparativas foram editadas no **GIMP**. As imagens originais e as versões com efeitos estão incluídas em `midias/`. O site também utiliza gravações, trilha MIDI e vídeo produzidos ou reunidos para a atividade. Os exemplos de mono/estéreo e o sinal de referência do equalizador são gerados localmente pelo navegador.

A logo da Uninassau é usada para identificar o contexto acadêmico do trabalho. Ao redistribuir o projeto, preserve os créditos e observe as orientações de uso da instituição e dos autores dos materiais.

## Equipe

- Crystian da Paz Silva
- Esdras Cavalcante de Albuquerque
- Fernando Antonio Tenorio de Oliveira Neto
- Ítalo Miguel Braz Goiana
- Raphael Guedes Corrêa

## Observações

- O conteúdo e os controles foram preparados para navegadores modernos com suporte a HTML5, Canvas e Web Audio API.
- Áudio e vídeo podem exigir uma ação do usuário para iniciar, conforme as políticas de reprodução automática do navegador.
- Este repositório é um protótipo acadêmico e educativo.
