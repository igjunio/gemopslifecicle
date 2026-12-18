# Processo de Gestão do Ciclo de Vida de Produtos Digitais — GEMOPS / STI / SECTI

Diagrama **BPMN 2.0 interativo** do Processo de Gestão do Ciclo de Vida de Produtos Digitais conduzido pela **GEMOPS** (*Gerência de Modernização e Governança de Produtos de Software*), no âmbito da **SSI / STI / SECTI — Governo de Goiás**, fundamentado na **IN SECTI 2026** e no ciclo de governança **ADM** (*Avaliar, Direcionar e Monitorar*) da **ISO/IEC 38500 & 38503**.

## Acesso Público (GitHub Pages)

> 🔗 **Link de acesso:** https://igjunio.github.io/gemopslifecicle/

## Principais Funcionalidades

- **Diagrama BPMN 2.0 em SVG de alta definição:** navegação suave com arraste (*pan*), zoom centrado no cursor e *pinch-to-zoom* multitoque em dispositivos móveis.
- **Filtros rápidos por Portão (`G1` a `G6`):** destaque e centralização automática de cada Portão (*Entrada e Triagem*, *Descoberta e Concepção*, *Entrega*, *Implantação e Lançamento*, *Operação e Evolução* e *Descontinuação*) clicando na barra superior ou nos cabeçalhos do diagrama.
- **Fichas SIPOC completas em Drawer Full-Height:** clique em qualquer atividade ou macroprocesso `[+]` para visualizar sua ficha SIPOC oficial (8 campos para atividades comuns e 6 campos para macroprocessos), com links clicáveis, indicador de progresso de leitura e botão de cópia rápida.
- **Glossário de Siglas pesquisável:** consulta rápida e em ordem alfabética às 53 siglas institucionais e técnicas do processo.
- **Modo Claro e Modo Escuro:** alternância completa de tema cobrindo toda a interface HTML e o diagrama SVG, com persistência local.
- **100% estático e responsivo:** funciona diretamente no GitHub Pages com tipografia local **Raleway** (`./fonts/`) e compatibilidade total com desktop, tablet e smartphone.

## Estrutura dos Arquivos Publicados

- `index.html` — aplicação estática completa (HTML + CSS + SVG + JavaScript + fichas SIPOC).
- `gemops.png` — identidade visual oficial e favicon.
- `fonts/` — arquivos locais da família tipográfica **Raleway**.
- `sipoc.txt` — base textual oficial de referência das fichas SIPOC.
- `.nojekyll` — desativa o processamento Jekyll no GitHub Pages para entrega direta dos arquivos estáticos.
