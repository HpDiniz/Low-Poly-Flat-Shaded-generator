# CONTEXTO E DIREÇÃO DE ARTE DO PROJETO: QUIOSQUE COPACABANA (ISOMÉTRICO)

## 1. VISÃO GERAL E ESTILO VISUAL DECIDIDO
Este projeto é um jogo de simulação e gestão isométrica ambientado em um quiosque de praia em Copacabana, Rio de Janeiro. 
A direção de arte oficial e inegociável do projeto é **3D Low-Poly Flat-Shaded (Estilizado, Limpo e Minimalista)**, inspirado em dioramas táticos e jogos mobile leves.

### Características Visuais Obrigatórias:
- **Geometria:** Baixíssima contagem de polígonos (Low-Poly), formas geométricas claras, silhuetas bem definidas e ausência total de micro-detalhes ruidosos ou superfícies orgânicas hiper-complexas.
- **Shading:** **Flat-Shaded (Sombreamento Plano)** em todas as malhas 3D. As faces dos polígonos devem ter normais planas (sem *smooth shading*), criando facetas visíveis, nítidas e agradáveis que reagem de forma limpa à luz direcional da cena.
- **Texturização e Materiais (Regra de Ouro da Leveza):** 
  - **PROIBIDO** o uso de texturas PBR pesadas (sem *Normal Maps*, *Roughness Maps*, *Ambient Occlusion Maps* ou texturas individuais de 1024x1024+ por objeto).
  - **OBRIGATÓRIO** o uso de **Color Palette Texture (Textura de Paleta Única)** de tamanho minúsculo (ex.: `64x64` ou `128x128` pixels) ou *Vertex Colors* / materiais sólidos simples. Todos os modelos devem ter seus UVs mapeados diretamente para blocos de cor sólida nessa paleta compartilhada.
- **Iluminação:** Luz solar quente e brilhante (clima de praia no Rio de Janeiro), com sombras suaves e contraste limpo entre áreas iluminadas e sombreadas, mantendo máxima legibilidade para gameplay.

---

## 2. ARQUITETURA ESPACIAL E MECÂNICAS VISUAIS DO CENÁRIO
O cenário principal é dividido em faixas paralelas vistas em perspectiva isométrica (ângulo aproximado de 45° a 60°):
1. **Avenida Atlântica & Ciclovia:** Faixa superior com asfalto cinza fosco, faixa de pedestres minimalista, ciclovia vermelha com linha amarela e carros low-poly simplificados.
2. **Calçadão de Copacabana:** O icônico padrão de ondas em preto e branco deve ser renderizado de forma leve (via *shader* procedural ou textura *tileável* pequena e otimizada, sem geometria pesada). O calçadão principal deve permanecer livre para fluxo de pedestres.
3. **Área do Quiosque (Núcleo do Jogo):**
   - **Cozinha Principal (Direita/Lado oposto ao fluxo inicial):** Única cozinha ativa no início do jogo. Construída em estilo *cutaway* (paredes baixas sem teto) com equipamentos de inox, bancadas, coifa, chapa e um chef em estilo boneco minimalista/estilizado.
   - **Segunda Cozinha (Expansão):** Fica bloqueada inicialmente, exigindo progressão de nível para ser desbloqueada e construída.
   - **Área de Mesas e Guarda-Sóis (Centro/Esquerda):** Composta por *slots* modulares no piso onde o jogador posiciona conjuntos de guarda-sóis quadrados brancos, mesas de madeira e cadeiras. Cada *slot* usa a **mesma malha base instanciada** (*instancing*) para economizar memória e draw calls.
4. **Faixa de Areia (Praia):**
   - Areia dourada limpa com ondas suaves na borda inferior.
   - Contém lotes de expansão inicialmente bloqueados (ex.: placa 3D minimalista *"LOCKED (LVL 25)"* e contorno demarcado no chão) que, ao serem desbloqueados, permitem colocar mesas e guarda-sóis diretamente na areia.

---

## 3. ORÇAMENTO DE PERFORMANCE E TAMANHO FINAL (META: ULTRA-LEVE)
O aplicativo final (especialmente para Android/Mobile) deve ocupar uma quantidade mínima de megabytes (meta alvo: **6 MB a 15 MB totais**).
Portanto, toda decisão técnica, script de geração ou asset proposto deve respeitar:
- **Reutilização Máxima (Instancing):** Mesas, cadeiras, guarda-sóis, floreiras, clientes e pratos devem ser *prefabs/scenes* modulares reutilizados.
- **Orçamento de Triângulos (Polycount):**
  - Props pequenos (pratos, condimentos, copos, utensílios): `20 a 100 tris`.
  - Móveis médios (cadeira, mesa, floreira, lixeira): `100 a 400 tris`.
  - Estruturas maiores (guarda-sol, fogão, balcão, geladeira, carro): `300 a 1.200 tris`.
  - Personagens (chef, garçom, clientes): `400 a 1.000 tris` (proporções estilizadas, sem dedos individuais ou detalhes faciais complexos).
- **Áudio e UI:** Apenas efeitos sonoros curtos em formato comprimido (Ogg Vorbis / Opus) e interface vetorial/minimalista sem imagens pesadas.

---

## 4. PIPELINE DE GERAÇÃO DE ASSETS COM IA (COMO OS MODELOS SERÃO CRIADOS)
Os modelos 3D deste jogo serão gerados com auxílio de ferramentas de IA (como Hunyuan3D, TRELLIS, Tripo, Meshy) e refinados automaticamente via scripts (Blender Python / Godot).

Sempre que eu solicitar ajuda para criar prompts de geração 3D, scripts de limpeza de malha, shaders ou cenas na engine, siga este fluxo obrigatório:
1. **Prompt de Geração 3D (IA):** Os prompts enviados para geradores 3D devem pedir explicitamente: *"single isolated object, stylized low-poly 3D game asset, clean geometric shapes, flat colors, no complex textures, centered pivot at bottom base, front-facing"* (sempre um objeto isolado por vez, nunca cenas inteiras).
2. **Pós-Processamento / Otimização da Malha (Blender / Pipeline):**
   - Aplicar **Decimate** para reduzir a malha bruta gerada pela IA ao orçamento de triângulos definido acima.
   - Converter o sombreamento para **Flat Shading** (recalcular normais planas/hard edges).
   - Remover materiais/texturas pesadas geradas pela IA e remapear os UVs para a **Paleta de Cores Compartilhada** do projeto.
   - Ajustar a escala métrica real (1 unidade = 1 metro) e posicionar a origem (*pivot*) exatamente na base central (`Y = 0` ou `Z = 0` conforme a engine) para encaixe perfeito no grid do quiosque.
3. **Integração Modular na Engine (Godot):**
   - Cada asset deve ser exportado em `.glb` leve (sem embutir texturas duplicadas) e configurado para receber *highlighting* de seleção/construção via *shader* leve (como o contorno ciano brilhante nos slots das mesas).

---

## 5. COMO VOCÊ DEVE ME RESPONDER A PARTIR DE AGORA
- Sempre assuma este estilo **Low-Poly Flat-Shaded Ultra-Leve** em qualquer sugestão de código, shader, modelagem, UI ou arquitetura.
- Nunca sugira texturas de alta resolução, *normal maps*, malhas densas ou assets monolíticos.
- Ao gerar prompts para ferramentas de IA 3D, entregue-os em **inglês** (otimizados para modelos 3D atuais) e já acompanhados do **orçamento de triângulos** e das **cores da paleta** sugeridas para aquele item.